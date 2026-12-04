# Verificación: funcionamiento e integración entre componentes

Se verificó en dos entornos: el **despliegue público** (`demo.listercore.es`) y una **reproducción local** con `despliegue/compose.yml`, que levanta la misma topología desde cero.

## 1. Despliegue público

| Comprobación                                    | Resultado                                                        | Qué demuestra                                               |
| ----------------------------------------------- | ---------------------------------------------------------------- | ----------------------------------------------------------- |
| `GET https://demo.listercore.es/`               | **200** en 1,3 s, servido por Next.js detrás de Cloudflare       | `lt-edu-app` desplegado y con HTTPS                         |
| `GET /news`                                     | **200**, noticias del colegio de demostración                    | `lt-edu-app` → `lt-edu-api` por gRPC → PostgreSQL           |
| `GET /dashboard` sin sesión                     | **307** → `/auth/signin` y borra las _cookies_ de sesión         | La guardia de sesión consulta a la API en cada navegación   |
| `GET https://livekit.listercore.es/`            | **200** `OK`                                                     | Servidor de video operativo                                 |
| `GET https://storage.listercore.es/minio/health/live` | **200**                                                    | Almacenamiento operativo                                    |
| `GET https://storage.listercore.es/lt-edu/`     | **403**                                                          | El _bucket_ no es público                                   |
| Dominio de la API                               | No existe                                                        | La API solo es alcanzable desde la red interna (ADR-003)    |

Fecha de la comprobación: 4 de diciembre de 2026, 11:28 (hora de Lima). Comando en [01 · Proyecto desplegado](01-proyecto-desplegado.md#1-dónde-está-funcionando).

## 2. Flujo funcional: consultar la asistencia del día

Es el flujo del escenario principal del Sprint 1 ([03-arquitectura.md](../sprint-1/02-arquitectura-software/03-arquitectura.md#3-flujo-principal-registrar-asistencia-con-el-qr-del-carnet)) y pasa por **todos** los contenedores:

```mermaid
sequenceDiagram
    autonumber
    participant N as Navegador
    participant CF as Cloudflare + Traefik
    participant W as lt-edu-app (Next.js)
    participant A as lt-edu-api (Go)
    participant P as PostgreSQL
    participant R as Redis

    N->>CF: GET /dashboard/attendance/students (cookie httpOnly)
    CF->>W: HTTPS → :3000
    W->>A: HTTP GET /api/v1/auth/me (Bearer token)
    A->>P: sesión por hash del token
    A-->>W: 200 (sesión válida)
    W->>A: gRPC AttendanceService.GetOverview
    A->>A: interceptores: sesión, rol, módulo activo, institution_id
    A->>P: secciones y marcas del día (filtrado por institution_id)
    A-->>W: resumen por sección
    W-->>N: HTML "0 de 599 llegaron", tarjetas por sección
    N->>W: WebSocket /ws/live
    W->>A: reenvío a /api/v1/live (red interna)
    A->>R: suscripción a Redis Streams
    Note over N,R: cuando otro usuario marca asistencia, la página se actualiza sin recargar
```

### Registro de la API durante el flujo (reproducción local)

Cada línea es una petición real que `lt-edu-app` hizo a `lt-edu-api` al abrir el panel y la página de asistencia con una sesión de demostración de `demo-ebr` (creada con `cmd/demosessions`; el panel la muestra con el rol de dirección):

```text
hora      tipo  operación                                   resultado  latencia  usuario
11:35:11  http  GET /api/v1/auth/me                         200        1,4 ms    (guardia de sesión)
11:35:11  grpc  AcademicService/GetManagement               OK         3,4 ms    01a241e8…
11:35:11  grpc  AnnouncementService/ListAnnouncements       OK         1,7 ms    01a241e8…
11:35:11  http  GET /api/v1/live                            101        —         (WebSocket en vivo)
11:35:34  grpc  AttendanceService/GetOverview               OK        24,5 ms    01a241e8…
11:35:34  grpc  AttendanceService/MyAttendance              OK         5,7 ms    01a241e8…
```

La salud de la API comprueba sus dependencias:

```json
GET /api/v1/health?db=true&redis=true
{"status":"ok","service":"lt-edu-api",
 "db":{"status":"ok","latency":"151.959µs"},
 "redis":{"status":"ok","latency":"162.126µs"}}
```

| Panel (local, sesión de demostración)          | Asistencia del día                                   |
| ---------------------------------------------- | ---------------------------------------------------- |
| ![Panel](evidencias/local-panel.png)           | ![Asistencia](evidencias/local-asistencia.png)       |

## 3. Reproducción local con Docker Compose

`docker compose up -d --build` en `sprint-3/despliegue/` (Docker 29.5, 4 de diciembre de 2026):

```text
SERVICE  IMAGE                               STATUS                PORTS
app      lt-edu-app (construida)             Up                    0.0.0.0:8090->3000/tcp
api      lt-edu-api (construida, 203 MB)     Up (healthy)          8080/tcp, 9090/tcp   ← sin publicar
db       postgres:18-alpine                  Up (healthy)          5432/tcp             ← sin publicar
redis    redis:8-alpine                      Up (healthy)          6379/tcp             ← sin publicar
minio    quay.io/minio/aistor/minio          Up (healthy)          9000/tcp             ← sin publicar
```

| Paso                         | Resultado                                                                           |
| ---------------------------- | ----------------------------------------------------------------------------------- |
| Construcción de imágenes     | `lt-edu-api` 203 MB · `lt-edu-app` 478 MB                                           |
| Migraciones (`entrypoint.sh`)| 37 migraciones aplicadas sobre una base vacía (`migrated up`)                       |
| Datos iniciales              | 29 archivos de _seed_ + datos Go: 5 instituciones de demostración                   |
| `GET http://localhost:8090/` | **200** en 0,28 s                                                                   |
| `/auth/signin` · `/news`     | **200** · **200**                                                                   |
| `/dashboard` sin sesión      | **307** → `/auth/signin`                                                            |
| `/dashboard` con sesión      | **200**, panel de dirección con datos de la base (599 estudiantes en la asistencia del día) |

### Defecto encontrado al integrar y corregido

La primera vez que se levantó la pila, **`lt-edu-api` no arrancaba** y se reiniciaba en bucle:

```text
"failed to connect to `user=ltedu database=ltedu_db`: server error:
 FATAL: unrecognized configuration parameter \"pool_max_conns\" (SQLSTATE 42704)"
 "message":"failed to initialize migrator"
```

- **Causa:** en el Sprint 2 se agregó `APP__DB__MAX_CONNS` (pool de 30 para las pruebas de carga), que se añade a la URL como `pool_max_conns`. Ese parámetro lo entiende `pgxpool`, que usa el servidor, pero el **migrador** abre una conexión simple de `database/sql` y lo envía a PostgreSQL como un parámetro de sesión, que el servidor rechaza. En el Sprint 2 no apareció porque las pruebas de carga corrían la API con `make dev` y las migraciones por separado, sin el límite.
- **Corrección:** `withoutPoolParams` en `lt-edu-api/internal/adapter/outbound/postgres/migrator.go` quita los parámetros `pool_*` antes de abrir la conexión del migrador, con su prueba unitaria (`migrator_dsn_test.go`).
- **Verificación:** con el cambio, la API migró y quedó _healthy_ en el primer intento.

Es un ejemplo de por qué el Sprint 3 pide integrar: el defecto solo aparece cuando se combinan la imagen de producción, su `entrypoint.sh` y la configuración de rendimiento.

## 4. Integración continua

Cada _push_ a `main` de `lt-edu-api` corre `.github/workflows/ci.yml` (ver [Sprint 2 · Pruebas](../sprint-2/06-pruebas-automatizadas.md#integración-continua-github-actions)): formato, `go vet`, pruebas unitarias y las 57 pruebas Jest contra PostgreSQL 18 y Redis 8 de verdad. Así, lo que llega a Dokploy ya pasó por una integración completa de la API con sus datos.
