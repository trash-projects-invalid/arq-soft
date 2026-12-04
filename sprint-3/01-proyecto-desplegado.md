# 1–2. Proyecto desplegado y plataforma de despliegue

## 1. Dónde está funcionando

| Recurso                         | URL                                         | Qué responde                                                             |
| ------------------------------- | ------------------------------------------- | ------------------------------------------------------------------------ |
| **Plataforma (lt-edu-app)**     | <https://demo.listercore.es>                | Sitio público del colegio de demostración, inicio de sesión y panel      |
| Inicio de sesión                | <https://demo.listercore.es/auth/signin>    | Formulario de acceso (contraseña, Google, 2FA)                           |
| Panel                           | <https://demo.listercore.es/dashboard>      | Sin sesión redirige a `/auth/signin` (307); con sesión, el panel por rol |
| Video de clases en vivo         | <https://livekit.listercore.es>             | Servidor LiveKit (`OK`)                                                  |
| Almacenamiento de archivos      | <https://storage.listercore.es>             | MinIO: salud `200`; los _buckets_ son privados (`403` sin credenciales) |
| Panel de despliegue             | <https://dokploy.listercore.es>             | Dokploy (con usuario; solo el equipo)                                    |

La API (`lt-edu-api`), PostgreSQL y Redis **no tienen dominio**: solo se alcanzan desde la red interna de Docker, como se decidió en el Sprint 1 (ADR-003, BFF). Las credenciales de los usuarios de demostración se entregan a la docente por separado y no se publican en el repositorio.

Verificación del 4 de diciembre de 2026, 11:28 (hora de Lima):

```text
$ curl -s -o /dev/null -w "%{http_code} %{time_total}s %{redirect_url}\n" <url>
200  1.34s                                        https://demo.listercore.es/
200  0.64s                                        https://demo.listercore.es/auth/signin
200  0.78s                                        https://demo.listercore.es/news
307  0.63s  → https://demo.listercore.es/auth/signin   https://demo.listercore.es/dashboard
200  0.61s                                        https://livekit.listercore.es/
200  0.61s                                        https://storage.listercore.es/minio/health/live
403  0.60s                                        https://storage.listercore.es/lt-edu/
```

## 2. Plataforma de despliegue

| Capa                     | Proveedor / servicio                         | Para qué                                                                                       |
| ------------------------ | -------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Servidor                 | **VPS Linux en Contabo / Hostinger**         | Una sola máquina con Docker, coherente con el monolito modular (ADR-001)                       |
| Orquestación             | **Dokploy** (autoalojado en el VPS)          | Construye las imágenes desde GitHub, gestiona variables, dominios, certificados y reinicios    |
| Proxy de entrada         | **Traefik** (incluido en Dokploy)            | Enruta cada dominio a su contenedor y termina TLS                                              |
| DNS, CDN y protección    | **Cloudflare**                               | DNS de `listercore.es`, proxy HTTPS (HTTP/2 y HTTP/3), oculta la IP del servidor               |
| Código fuente            | **GitHub** (organización `ListerCore`)       | Repositorios `lt-edu-api` y `lt-edu-app`                                                       |
| Integración continua     | **GitHub Actions**                           | Formato, análisis, pruebas unitarias y 57 pruebas Jest en cada _push_ y _pull request_         |
| Formularios públicos     | Cloudflare Turnstile                         | Anti-bots en contacto y Libro de Reclamaciones                                                 |
| Correo e inicio de sesión| Gmail SMTP · Google OAuth                    | Códigos de verificación, avisos e inicio de sesión con Google                                  |

**Por qué un VPS con Dokploy y no un PaaS** (Vercel, Render, Railway):

| Criterio              | VPS + Dokploy                                                                  | PaaS por servicio                                                         |
| --------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------- |
| gRPC interno (ADR-004)| Red Docker privada entre `lt-edu-app` y `lt-edu-api`, sin exponer la API       | La mayoría solo enruta HTTP público; la API tendría que tener dominio     |
| Datos (ADR-005)       | PostgreSQL 18 y Redis 8 en la misma red, sin salir a internet                  | Base gestionada aparte, con latencia y costo por servicio                 |
| LiveKit (UDP)         | Puertos UDP propios en el servidor                                             | No admiten UDP                                                            |
| Costo                 | Un solo servidor de precio fijo para todo                                      | Un cobro por servicio (app, API, base, Redis, almacenamiento)             |
| Restricción RC06      | "Todo se empaqueta en imágenes Docker y se despliega con Dokploy" (Sprint 1)   | No la cumple                                                              |

## 3. Componentes desplegados

| Componente      | Imagen                                    | Dominio / puerto                | Réplicas | Persistencia            | Salud                                  |
| --------------- | ----------------------------------------- | ------------------------------- | :------: | ----------------------- | -------------------------------------- |
| `lt-edu-app`    | `lt-edu-app/Dockerfile` (Node 24, Next.js 16 _standalone_) | `demo.listercore.es` → `:3000`  | 1        | —                       | Traefik + reinicio automático          |
| `lt-edu-api`    | `lt-edu-api/Dockerfile` (Go 1.26, Alpine) | interno: HTTP `:8080`, gRPC `:9090` | 1    | —                       | `HEALTHCHECK` a `/api/v1/health`       |
| PostgreSQL      | `postgres:18-alpine`                      | interno `:5432`                 | 1        | volumen `db_data`       | `pg_isready`                           |
| Redis           | `redis:8-alpine`                          | interno `:6379`                 | 1        | volumen `redis_data`    | `redis-cli ping`                       |
| MinIO AIStor    | `quay.io/minio/aistor/minio`              | `storage.listercore.es`         | 1        | volumen de datos        | `/minio/health/live`                   |
| LiveKit         | `livekit/livekit-server`                  | `livekit.listercore.es` + UDP   | 1        | —                       | `GET /` → `OK`                         |

Cada contenedor tiene `restart: unless-stopped`. Al arrancar, `lt-edu-api` aplica las migraciones pendientes y los datos iniciales (`entrypoint.sh`) antes de abrir sus puertos, así que un despliegue nuevo nunca encuentra la base en una versión anterior.

```mermaid
flowchart LR
    U["Navegador"] -->|HTTPS| CF["Cloudflare<br/>DNS + proxy"]
    CF -->|HTTPS| T["Traefik<br/>(Dokploy)"]
    T -->|demo.listercore.es| APP["lt-edu-app<br/>:3000"]
    T -->|livekit.listercore.es| LK["LiveKit"]
    T -->|storage.listercore.es| MO["MinIO"]
    APP -->|gRPC :9090 · HTTP :8080<br/>red interna| API["lt-edu-api"]
    API --> DB[("PostgreSQL")]
    API --> RD[("Redis")]
    API --> MO
    API -. token de sala .-> LK
    U -. WebRTC UDP .-> LK
```

Detalle de cada nivel en los [diagramas C4](02-arquitectura-c4.md).
