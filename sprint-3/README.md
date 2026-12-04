# ListerCore Edu · Sprint 3: Integración y despliegue

En este sprint la solución construida en el [Sprint 2](../sprint-2/) se integra y se despliega en un entorno público: **<https://demo.listercore.es>**. Se documenta dónde y cómo está desplegada, la arquitectura implementada con diagramas C4, la configuración y el procedimiento para integrar, desplegar y reproducir todo.

## Entregables

| #  | Entregable (PDF del Sprint 3)                 | Documento                                                                                   | Evidencia                                                    |
| -- | --------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| 1  | Proyecto integrado y desplegado (URL pública) | [01 · Proyecto desplegado](01-proyecto-desplegado.md)                                       | <https://demo.listercore.es>                                 |
| 2  | Plataforma de despliegue y componentes        | [01 · Proyecto desplegado](01-proyecto-desplegado.md#2-plataforma-de-despliegue)            | VPS + Dokploy + Cloudflare; 6 componentes                    |
| 3a | Arquitectura implementada, diagramas C4       | [02 · Arquitectura C4](02-arquitectura-c4.md)                                               | Contexto, contenedores, componentes y despliegue             |
| 3b | Configuración                                 | [03 · Configuración](03-configuracion.md)                                                   | Variables, dominios, salud, respaldos                        |
| 3c | Procedimiento de integración y despliegue     | [04 · Integración y despliegue](04-integracion-y-despliegue.md)                             | CI en GitHub Actions → Dokploy                               |
| —  | Verificación de la integración                | [05 · Verificación](05-verificacion-integracion.md)                                         | Flujo de punta a punta, registros, capturas, defecto corregido |
| 4  | Repositorio Git actualizado                   | Esta página, sección [Repositorios](#repositorios)                                          | 3 repositorios + `despliegue/compose.yml`                    |

## Resumen

| Pregunta                       | Respuesta                                                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| ¿Dónde está?                   | <https://demo.listercore.es> (sitio público, inicio de sesión y panel)                                        |
| ¿Qué plataforma?               | VPS Linux (Contabo / Hostinger) con **Dokploy** (Docker + Traefik) y **Cloudflare** delante                    |
| ¿Qué se desplegó?              | `lt-edu-app` (Next.js), `lt-edu-api` (Go), PostgreSQL 18, Redis 8, MinIO, LiveKit                             |
| ¿Cómo se comunican?            | Navegador → HTTPS → `lt-edu-app` → **gRPC** y HTTP por la red interna → `lt-edu-api` → PostgreSQL / Redis / MinIO |
| ¿Cómo se despliega un cambio?  | _Push_ a `main` → CI en GitHub Actions → Dokploy construye la imagen → migraciones → _healthcheck_ → tráfico |
| ¿Cómo se reproduce sin Dokploy?| `cd despliegue && cp .env.example .env && docker compose up -d --build` → <http://localhost:8090>             |

## Repositorios

| Repositorio                                                          | Contenido                                                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| [`ListerCore/lt-edu-api`](https://github.com/ListerCore/lt-edu-api)  | API Go (hexagonal), contratos `.proto`, migraciones, `Dockerfile`, `entrypoint.sh`, `compose.yml` de desarrollo, CI, pruebas Jest y k6, scripts de respaldo |
| [`ListerCore/lt-edu-app`](https://github.com/ListerCore/lt-edu-app)  | Panel y sitio Next.js (BFF), cliente gRPC generado, `Dockerfile`, `.env.example`                    |
| [`trash-projects-invalid/arq-soft`](https://github.com/trash-projects-invalid/arq-soft) | Documentación de los tres sprints, presentaciones y `sprint-3/despliegue/` |

Si un repositorio es privado, se comparte con la docente (`Lizbeth.jaico@unsch.edu.pe`) como colaboradora de lectura antes de la presentación.

### Cambios de código del Sprint 3

| Archivo                                                         | Cambio                                                                                  |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `arq-soft/sprint-3/despliegue/compose.yml`, `.env.example`      | Todo el sistema con un solo comando, con la misma topología que producción              |
| `lt-edu-api/internal/adapter/outbound/postgres/migrator.go`     | El migrador ignora `pool_max_conns`; antes impedía arrancar con `APP__DB__MAX_CONNS` > 0 |
| `lt-edu-api/internal/adapter/outbound/postgres/migrator_dsn_test.go` | Prueba unitaria de la corrección                                                   |

## Presentación (máximo 5 minutos)

Diapositivas: [`presentacion/index.html`](presentacion/index.html) (PDF: `ListerCore Edu · Sprint 3.pdf`).

| Tiempo    | Qué se muestra                                                                                                              |
| --------- | --------------------------------------------------------------------------------------------------------------------------- |
| 0:00–0:45 | **Despliegue:** VPS + Dokploy + Cloudflare; diagrama de despliegue y componentes                                            |
| 0:45–2:45 | **Proyecto en funcionamiento** en <https://demo.listercore.es>: sitio público → `/dashboard` sin sesión redirige al inicio de sesión → entrar con una cuenta de demostración → Asistencia del día → marcar a un estudiante → se actualiza en otra pestaña (WebSocket en vivo) |
| 2:45–3:45 | **Integración:** panel de Dokploy con los contenedores en verde y el registro de `lt-edu-api` mostrando las llamadas gRPC del flujo anterior |
| 3:45–4:30 | **Evidencias:** repositorios en GitHub, último despliegue y CI en verde                                                       |
| 4:30–5:00 | Cierre: defecto encontrado al integrar y cómo se reproduce todo con `docker compose`                                         |
