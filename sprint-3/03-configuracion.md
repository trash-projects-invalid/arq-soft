# 3b. Configuración

Toda la configuración entra por **variables de entorno** con el prefijo `APP__` (doble guion bajo separa niveles). Ningún secreto está en las imágenes ni en Git: `.dockerignore` excluye `.env*`, y en producción las variables se cargan en la pestaña _Environment_ de cada aplicación en Dokploy. Las plantillas completas están en `lt-edu-api/.env.example` y `lt-edu-app/.env.example`.

## 1. `lt-edu-api`

| Grupo            | Variables                                                                     | Producción                                                 |
| ---------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------- |
| Proceso          | `APP__ENV`, `APP__LOG__LEVEL`                                                 | `production`, `info`                                       |
| Puertos          | `APP__HOST__PORT` (HTTP), `APP__GRPC__PORT`                                   | `8080`, `9090` (solo red interna)                          |
| Proxy            | `APP__HTTP__TRUSTED_PROXIES`                                                  | Rango de la red de Traefik, para leer la IP real del cliente |
| WebSocket        | `APP__WS__ORIGINS`                                                            | `https://demo.listercore.es`                               |
| PostgreSQL       | `APP__DB__HOST/PORT/USER/PASSWORD/NAME/SSLMODE`, `APP__DB__MAX_CONNS`         | Host = nombre del servicio en la red; pool de 20–30        |
| Migraciones      | `APP__DB__AUTO_MIGRATE`                                                       | `true`: `entrypoint.sh` corre `migrate up` y `seed`        |
| Redis            | `APP__REDIS__HOST/PORT/PASSWORD/DB`                                           | Con contraseña                                             |
| Almacenamiento   | `APP__STORAGE__ENDPOINT/ACCESS_KEY/SECRET_KEY/USE_SSL/REGION/BUCKET`          | MinIO en la red interna, _bucket_ `lt-edu` (se crea solo)  |
| Sesión           | `APP__SESSION__TTL`                                                           | `168h`                                                     |
| Secretos en reposo | `APP__SECRETS__KEY`                                                         | 32 bytes en base64 (`openssl rand -base64 32`) para cifrar TOTP |
| Superadmin       | `APP__ADMIN__EMAIL`, `APP__ADMIN__PASSWORD`                                   | Se crea en el primer arranque; después se ignora           |
| Enlaces          | `APP__SITE__URL`                                                              | `https://demo.listercore.es` (enlaces en correos)          |
| Google           | `APP__GOOGLE__OAUTH__*`, `APP__GOOGLE__SMTP__*`                               | Cliente OAuth con _redirect_ al dominio público; contraseña de aplicación de Gmail |
| Turnstile        | `APP__TURNSTILE__SECRET_KEY`                                                  | Clave secreta del sitio                                    |
| LiveKit          | `APP__LIVEKIT__URL/API_KEY/API_SECRET`                                        | `wss://livekit.listercore.es` y claves propias             |
| Disponibilidad   | `APP__UPTIME__INTERVAL`                                                       | `15m` (registro de disponibilidad del reporte DRE)         |

**Degradación controlada (AC04).** Si falta una integración opcional, la API **no se cae**: lo avisa en el log y apaga solo esa función.

| Falta                    | Efecto                                                  |
| ------------------------ | ------------------------------------------------------- |
| `APP__SECRETS__KEY`      | No se puede activar 2FA con aplicación                  |
| `APP__GOOGLE__OAUTH__*`  | Se oculta "Iniciar sesión con Google"                   |
| `APP__GOOGLE__SMTP__HOST`| Los códigos se escriben en el log en lugar de enviarse  |
| `APP__STORAGE__*`        | Los avisos no pueden llevar adjuntos                    |
| `APP__LIVEKIT__URL`      | Las clases en vivo usan solo Google Meet (EQ-04)        |

Solo detienen el arranque una base inaccesible, una clave de secretos mal formada o un puerto ocupado.

## 2. `lt-edu-app`

| Variable                          | Momento           | Producción                                 | Para qué                                          |
| --------------------------------- | ----------------- | ------------------------------------------ | ------------------------------------------------- |
| `APP__NODE_ENV`, `APP__HOST`, `APP__PORT` | ejecución  | `production`, `0.0.0.0`, `3000`            | Se mapean a `NODE_ENV`, `HOSTNAME`, `PORT` de Next |
| `APP__SITE_URL`                   | **build** y ejecución | `https://demo.listercore.es`           | Origen público (Google, metadatos, `robots.txt`). Detrás de Traefik `request.url` trae el host interno, por eso manda esta variable (`lib/auth/public-origin.ts`) |
| `APP__SITE__INSTITUTION`          | ejecución         | `demo-ebr`                                 | Institución cuyo sitio público se sirve           |
| `APP__API__URL`                   | ejecución         | `http://<servicio-api>:8080`               | Sesión, archivos, WebSocket en vivo               |
| `APP__API__GRPC_ADDR`             | ejecución         | `<servicio-api>:9090`                      | Casos de uso por gRPC                             |
| `APP__API__GRPC_TLS`              | ejecución         | `false` (red interna)                      |                                                   |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY`  | **build**         | Clave pública del sitio                    | Se incrusta en el JavaScript del navegador        |

Las variables marcadas **build** se pasan como _build arguments_ en Dokploy; cambiarlas obliga a reconstruir la imagen.

## 3. Red, dominios y puertos

| Dominio                   | Servicio en Dokploy | Puerto del contenedor | TLS                                         |
| ------------------------- | ------------------- | --------------------- | ------------------------------------------- |
| `demo.listercore.es`      | `lt-edu-app`        | 3000                  | Cloudflare (borde) + Traefik (origen)       |
| `livekit.listercore.es`   | LiveKit             | 7880 (+ UDP para WebRTC) | Igual                                    |
| `storage.listercore.es`   | MinIO               | 9000                  | Igual                                       |
| `dokploy.listercore.es`   | Panel Dokploy       | 3000                  | Igual                                       |
| — (sin dominio)           | `lt-edu-api`        | 8080, 9090            | Tráfico interno en la red Docker            |
| — (sin dominio)           | PostgreSQL, Redis   | 5432, 6379            | Tráfico interno                             |

Hacia internet solo hacen falta 80/443 (Traefik), el SSH de administración y los puertos UDP de LiveKit; la API, PostgreSQL y Redis no publican puertos en el servidor.

## 4. Salud y reinicio

| Componente  | Comprobación                                                                  | Acción                               |
| ----------- | ----------------------------------------------------------------------------- | ------------------------------------ |
| `lt-edu-api`| `HEALTHCHECK` del Dockerfile: `GET /api/v1/health` cada 30 s. Con `?db=true&redis=true` también verifica PostgreSQL y Redis | Docker lo marca _unhealthy_; Dokploy (Docker Swarm) reemplaza el contenedor |
| PostgreSQL  | `pg_isready`                                                                  | `restart: unless-stopped`            |
| Redis       | `redis-cli ping`                                                              | `restart: unless-stopped`            |
| Apagado     | SIGTERM → la API deja de aceptar peticiones y termina las que están en curso (Sprint 2) | Despliegues sin cortar peticiones a la mitad |

## 5. Respaldos

`lt-edu-api/scripts/backup.sh` hace un `pg_dump` en formato _custom_ con fecha, borra los de más de 30 días y, opcionalmente, copia el archivo fuera del servidor (`BACKUP_COPY_CMD`). `scripts/restore-check.sh` restaura el último respaldo en una base temporal para comprobar que sirve.

```sh
# cron del VPS: todos los días a las 03:15
15 3 * * *  cd /srv/lt-edu-api && DB_CONTAINER=<contenedor-postgres> BACKUP_DIR=/srv/backups ./scripts/backup.sh
```
