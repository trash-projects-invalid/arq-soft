# 3c. Procedimiento de integración y despliegue

## 1. Flujo completo: del _commit_ a producción

```mermaid
flowchart LR
    DEV["Desarrollador<br/>git push"] --> GH["GitHub<br/>ListerCore/lt-edu-api<br/>ListerCore/lt-edu-app"]
    GH --> CI["GitHub Actions (CI)<br/>gofmt · go vet · go test<br/>Postgres + Redis + 57 Jest"]
    GH -->|webhook rama main| DK["Dokploy<br/>git clone + docker build"]
    DK --> IMG["Imagen nueva"]
    IMG --> MIG["entrypoint.sh<br/>migrate up + seed"]
    MIG --> HC{"¿Healthcheck<br/>en verde?"}
    HC -->|sí| LIVE["Traefik envía el tráfico<br/>al contenedor nuevo"]
    HC -->|no| OLD["Sigue el contenedor anterior;<br/>se revisan los logs en Dokploy"]
```

| Etapa                | Dónde                                    | Qué se verifica / qué pasa                                                                                       |
| -------------------- | ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| 1. Integración       | `lt-edu-api/.github/workflows/ci.yml`    | Código con formato, sin errores de `go vet`, pruebas unitarias y 57 pruebas Jest contra PostgreSQL 18 y Redis 8 reales |
| 2. Construcción      | Dokploy, con el `Dockerfile` de cada repo | Construcción en varias etapas: dependencias con _lockfile_ congelado → compilación → imagen mínima sin usuario root |
| 3. Migración         | `entrypoint.sh` de `lt-edu-api`          | Migraciones pendientes y datos iniciales, ambos idempotentes; si fallan, el contenedor no arranca                  |
| 4. Arranque          | `cmd/server/main.go`                     | Abre gRPC `:9090` y HTTP `:8080`; avisa en el log qué integración opcional falta                                 |
| 5. Publicación       | Traefik                                  | Cuando el contenedor nuevo está sano, el dominio apunta a él                                                     |
| 6. Comprobación      | Manual o `curl`                          | Ver [05 · Verificación](05-verificacion-integracion.md)                                                          |

**Orden entre repositorios.** Los contratos `.proto` son la frontera entre los dos (ADR-004). Un cambio que agrega campos se despliega primero en `lt-edu-api` y después en `lt-edu-app`; Protobuf ignora los campos desconocidos, así que la versión anterior del panel sigue funcionando mientras tanto.

## 2. Configuración en Dokploy (una sola vez)

1. **Proyecto** `lt-edu` en el panel `dokploy.listercore.es`.
2. **Bases de datos** del proyecto: PostgreSQL 18 y Redis 8 (servicios de base de datos de Dokploy, con volumen y sin puerto externo). MinIO y LiveKit como servicios Docker con su volumen y dominio.
3. **Aplicación `lt-edu-api`**
   - Proveedor: GitHub → `ListerCore/lt-edu-api`, rama `main`.
   - Tipo de construcción: **Dockerfile** (`./Dockerfile`).
   - _Environment_: las variables de [03 · Configuración](03-configuracion.md#1-lt-edu-api); host de la base y de Redis = nombre interno que muestra Dokploy.
   - Sin dominio.
4. **Aplicación `lt-edu-app`**
   - Proveedor: GitHub → `ListerCore/lt-edu-app`, rama `main`, **Dockerfile**.
   - _Build args_: `APP__SITE_URL`, `NEXT_PUBLIC_TURNSTILE_SITE_KEY`.
   - _Environment_: `APP__API__URL=http://<api>:8080`, `APP__API__GRPC_ADDR=<api>:9090`, `APP__SITE_URL`, `APP__SITE__INSTITUTION`.
   - Dominio `demo.listercore.es` → puerto `3000`, HTTPS activado.
5. **Despliegue automático** activado en las dos aplicaciones: cada _push_ a `main` dispara una construcción.
6. **Cloudflare**: registro `A` de `demo`, `livekit`, `storage` y `dokploy` hacia la IP del VPS, con proxy (nube naranja) y modo SSL _Full (strict)_.

## 3. Desplegar un cambio (día a día)

```sh
# 1. Trabajar en una rama y abrir un pull request: corre la CI
git switch -c feat/mi-cambio
git push -u origin feat/mi-cambio

# 2. Con la CI en verde, integrar a main: Dokploy construye y despliega solo
gh pr merge --squash

# 3. Comprobar
curl -s -o /dev/null -w "%{http_code}\n" https://demo.listercore.es/
```

**Revertir.** En Dokploy, pestaña _Deployments_ → _Rollback_ sobre el despliegue anterior; o `git revert` y _push_ a `main`. Las migraciones tienen su `*.down.sql`, pero solo se aplican a mano (`./migrate down 1`), nunca de forma automática.

## 4. Reproducir la solución completa en cualquier máquina

Para quien no tenga acceso a Dokploy (por ejemplo, la docente), `arq-soft/sprint-3/despliegue/compose.yml` levanta **la misma topología** con un solo comando: construye las dos imágenes desde los repositorios, crea la red interna y publica solo `lt-edu-app`.

**Requisitos:** Docker 24+ con Compose v2, ~4 GB de RAM libres, los tres repositorios en la misma carpeta:

```
carpeta/
├── arq-soft/      ← este repositorio (documentación)
├── lt-edu-api/    ← git clone https://github.com/ListerCore/lt-edu-api
└── lt-edu-app/    ← git clone https://github.com/ListerCore/lt-edu-app
```

```sh
cd arq-soft/sprint-3/despliegue
cp .env.example .env              # cambiar las contraseñas
docker compose up -d --build      # ~5 min la primera vez
docker compose ps                 # todos "healthy" / "running"
open http://localhost:8090        # sitio del colegio de demostración
```

| Servicio | Imagen                            | Puerto en el equipo |
| -------- | --------------------------------- | ------------------- |
| `app`    | construida de `lt-edu-app`        | **8090**            |
| `api`    | construida de `lt-edu-api`        | ninguno             |
| `db`     | `postgres:18-alpine`              | ninguno             |
| `redis`  | `redis:8-alpine`                  | ninguno             |
| `minio`  | `quay.io/minio/aistor/minio`      | ninguno             |

Al primer arranque la API migra la base, carga las cinco instituciones de demostración y crea el superadmin de `ADMIN_EMAIL` / `ADMIN_PASSWORD`, con el que se entra al panel.

```sh
docker compose logs -f api                # ver migraciones, conexiones y peticiones
docker compose down                       # detener (agregar -v para borrar los datos)
```

Resultado de esta prueba de reproducción: ver [05 · Verificación](05-verificacion-integracion.md#3-reproducción-local-con-docker-compose).

## 5. Puntos de integración que exigió el despliegue

| Síntoma sin la solución                                                  | Causa                                                                                         | Solución                                                                 |
| ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Los enlaces de Google y de los correos usarían el host interno del contenedor | Detrás de Traefik, `request.url` de Next.js trae el host interno del contenedor               | `APP__SITE_URL` manda sobre la petición (`lib/auth/public-origin.ts`)    |
| Todos los usuarios tendrían la IP de Traefik (un solo límite de peticiones para todos) | La API no confiaba en `X-Forwarded-For`                                               | `APP__HTTP__TRUSTED_PROXIES` con la red del proxy                        |
| El WebSocket en vivo no podría conectar                                        | La API no es pública y el navegador no puede abrirle un socket                                | `proxy.ts` de `lt-edu-app` reenvía `/ws/live` por la red interna; la API valida el `Origin` con `APP__WS__ORIGINS` |
| `@grpc/grpc-js` fallaría en la imagen _standalone_                        | Next.js empaquetaba un módulo con código HTTP/2 nativo                                        | `serverExternalPackages: ['@grpc/grpc-js']` en `next.config.ts`          |
| Variables `NEXT_PUBLIC_*` vacías en producción                           | Next.js las incrusta al **construir**, no al ejecutar                                         | Pasarlas como _build args_ en Dokploy                                    |
