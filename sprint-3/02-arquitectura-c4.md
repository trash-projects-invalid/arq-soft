# 3a. Arquitectura implementada: diagramas C4

El modelo C4 describe el sistema en cuatro niveles de zoom. Los tres primeros salen del código desplegado; el cuarto (código) es la estructura hexagonal ya documentada en el [Sprint 2](../sprint-2/01-implementacion-arquitectura.md#2-enfoque-arquitectura-hexagonal). Se agrega un diagrama de **despliegue**, que es la vista que cambia en este sprint.

Notación: **persona** = actor humano · **sistema** = caja negra · **contenedor** = algo que se ejecuta por separado (una aplicación o un almacén de datos) · **componente** = agrupación de código dentro de un contenedor.

---

## Nivel 1 · Contexto del sistema

```mermaid
flowchart TB
    subgraph PERSONAS["Personas"]
        G["<b>Dirección y administración</b><br/>[Persona]<br/>Director, coordinador,<br/>secretaría, tesorería"]
        D["<b>Docente / tutor</b><br/>[Persona]<br/>Asistencia, notas, aula"]
        F["<b>Estudiante / apoderado</b><br/>[Persona]<br/>Notas, asistencia, pagos"]
        V["<b>Verificador externo</b><br/>[Persona]<br/>Valida constancias"]
    end

    S["<b>ListerCore Edu</b><br/>[Sistema de software]<br/>Gestión académica multi-institución:<br/>matrícula, asistencia, notas, cierre, aula virtual"]

    subgraph EXT["Sistemas externos"]
        GO["<b>Google</b><br/>[Sistema externo]<br/>OAuth y SMTP de Gmail"]
        CT["<b>Cloudflare Turnstile</b><br/>[Sistema externo]<br/>Anti-bots en formularios"]
        LKX["<b>LiveKit</b><br/>[Sistema]<br/>Video de clases en vivo"]
    end

    G -->|"Configura la institución,<br/>matricula, cierra periodos<br/>[HTTPS]"| S
    D -->|"Registra asistencia y notas<br/>[HTTPS]"| S
    F -->|"Consulta boletas y asistencia<br/>[HTTPS]"| S
    V -->|"Verifica un código<br/>[HTTPS]"| S
    S -->|"Envía códigos y avisos<br/>[SMTP]"| GO
    S -->|"Inicia sesión con Google<br/>[OAuth 2.0]"| GO
    S -->|"Valida el desafío<br/>[HTTPS]"| CT
    S -->|"Emite tokens de sala<br/>[JWT]"| LKX
    D -. "Video [WebRTC]" .-> LKX
    F -. "Video [WebRTC]" .-> LKX
```

## Nivel 2 · Contenedores

```mermaid
flowchart TB
    U["<b>Usuarios</b><br/>[Persona]<br/>Navegador web"]

    subgraph SYS["ListerCore Edu · VPS con Dokploy"]
        APP["<b>lt-edu-app</b><br/>[Contenedor: Next.js 16, Node 24]<br/>Sitio público, panel y BFF.<br/>Guarda el token en cookie httpOnly"]
        API["<b>lt-edu-api</b><br/>[Contenedor: Go 1.26, monolito modular]<br/>Reglas de negocio de 20+ módulos.<br/>gRPC :9090 · REST/WebSocket :8080"]
        DB[("<b>PostgreSQL 18</b><br/>[Contenedor: base de datos]<br/>125 tablas, institution_id,<br/>sesiones con hash")]
        RD[("<b>Redis 8</b><br/>[Contenedor: almacén clave-valor]<br/>Redis Streams: eventos en vivo")]
        MO[("<b>MinIO AIStor</b><br/>[Contenedor: almacenamiento S3]<br/>Adjuntos y PDF")]
        LK["<b>LiveKit</b><br/>[Contenedor: servidor SFU]<br/>Salas de video"]
    end

    GO["<b>Google</b><br/>[Sistema externo]"]
    CT["<b>Turnstile</b><br/>[Sistema externo]"]

    U -->|"Páginas y server actions<br/>[HTTPS vía Cloudflare + Traefik]"| APP
    U -. "Video [WebRTC/UDP]" .-> LK
    APP -->|"Casos de uso<br/>[gRPC/Protobuf, red interna]"| API
    APP -->|"Sesión, archivos, WebSocket en vivo<br/>[HTTP/JSON, red interna]"| API
    API -->|"Lee y escribe<br/>[pgx, SQL]"| DB
    API -->|"Publica y lee eventos<br/>[RESP]"| RD
    API -->|"Guarda y lee archivos<br/>[S3 API]"| MO
    API -->|"Tokens de sala<br/>[HTTPS + JWT]"| LK
    API -->|"SMTP · OAuth"| GO
    API -->|"siteverify [HTTPS]"| CT
```

| Contenedor   | Responsabilidad                                                                                          | Tecnología                         | Expuesto a internet |
| ------------ | -------------------------------------------------------------------------------------------------------- | ---------------------------------- | :-----------------: |
| `lt-edu-app` | Renderiza el sitio y el panel; sus _server actions_ llaman a la API con el token de la cookie             | Next.js 16, React 19, `@grpc/grpc-js` | **Sí** (único con HTML) |
| `lt-edu-api` | Autentica, resuelve la institución desde la sesión y ejecuta las reglas de cada módulo                    | Go, gRPC, Fiber, grpc-gateway      | No                  |
| PostgreSQL   | Datos transaccionales y sesiones                                                                         | PostgreSQL 18                      | No                  |
| Redis        | Bus de eventos en vivo hacia las páginas abiertas                                                        | Redis 8 (Streams)                  | No                  |
| MinIO        | Archivos de avisos, aula virtual y documentos                                                            | S3                                 | Sí (_buckets_ privados) |
| LiveKit      | Video de las clases en vivo                                                                               | LiveKit (WebRTC)                   | Sí (requiere UDP)   |

## Nivel 3 · Componentes de `lt-edu-api`

```mermaid
flowchart TB
    APP["<b>lt-edu-app</b><br/>[Contenedor]"]

    subgraph API["lt-edu-api · [Contenedor: Go]"]
        subgraph IN["Adaptadores de entrada"]
            GS["<b>Servidores gRPC</b><br/>[27 servidores]<br/>academic, attendance, assessment,<br/>closing, people, finance…"]
            IC["<b>Interceptores</b><br/>[gRPC]<br/>pánicos, IP, registro,<br/>límite de peticiones, módulos"]
            HT["<b>Router HTTP</b><br/>[Fiber]<br/>auth, archivos, salud, WebSocket"]
            RS["<b>Pasarela REST</b><br/>[grpc-gateway]<br/>40 operaciones + OpenAPI"]
        end
        subgraph CORE["Núcleo"]
            SV["<b>Servicios de casos de uso</b><br/>[core/service, 67 archivos]<br/>AttendanceService, AssessmentService…"]
            SC["<b>Resolución de institución</b><br/>[core/service/scope.go]<br/>institution_id desde la sesión"]
            DM["<b>Dominio</b><br/>[core/domain]<br/>entidades y errores"]
            PT["<b>Puertos</b><br/>[core/port, 38 interfaces]"]
        end
        subgraph OUT["Adaptadores de salida"]
            PG["<b>postgres</b><br/>[pgx]"]
            RC["<b>redisclient</b>"]
            OS["<b>objectstore</b><br/>[minio-go]"]
            MA["<b>mailer · google · turnstile</b>"]
            PDF["<b>pdf · xlsx</b>"]
        end
    end

    DB[("PostgreSQL")]
    RD[("Redis")]
    MO[("MinIO")]

    APP -->|gRPC| IC --> GS
    APP -->|HTTP| HT
    HT --> RS -->|gRPC loopback| IC
    GS --> SV
    HT --> SV
    SV --> SC
    SV --> DM
    SV --> PT
    PG -. implementa .-> PT
    RC -. implementa .-> PT
    OS -. implementa .-> PT
    MA -. implementa .-> PT
    PDF -. implementa .-> PT
    PG --> DB
    RC --> RD
    OS --> MO
```

### Componentes de `lt-edu-app`

| Componente                    | Carpeta                           | Responsabilidad                                                                     |
| ----------------------------- | --------------------------------- | ----------------------------------------------------------------------------------- |
| Páginas públicas              | `app/(public)`, `features/public` | Inicio, noticias, contacto, Libro de Reclamaciones, seguimiento                     |
| Autenticación                 | `app/auth`, `features/auth`       | Inicio de sesión, registro, 2FA, recuperación de cuenta                             |
| Panel por rol                 | `app/(protected)`, `features/protected/*` (27 _features_) | Asistencia, notas, cierre, matrícula, aula, pagos…               |
| Cliente gRPC                  | `lib/api/grpc` (generado con buf) | Llama a `lt-edu-api` con el token de la cookie; nunca desde el navegador            |
| Guardia de sesión             | `proxy.ts`                        | Consulta `/api/v1/auth/me` en cada navegación del panel; reenvía el WebSocket en vivo |

## Diagrama de despliegue

```mermaid
flowchart LR
    subgraph INTERNET["Internet"]
        B["Navegador"]
    end
    subgraph CF["Cloudflare"]
        DNS["DNS listercore.es<br/>proxy HTTPS · HTTP/3"]
    end
    subgraph VPS["VPS Linux · Docker · Dokploy"]
        TR["Traefik<br/>:443 · certificados"]
        subgraph NET["Red Docker interna"]
            APP["lt-edu-app<br/>:3000"]
            API["lt-edu-api<br/>:8080 · :9090"]
            DB[("postgres:18<br/>volumen")]
            RD[("redis:8<br/>volumen")]
            MO[("minio<br/>volumen")]
            LK["livekit"]
        end
        DK["Dokploy<br/>construye y reinicia"]
    end
    subgraph GH["GitHub"]
        R1["ListerCore/lt-edu-api"]
        R2["ListerCore/lt-edu-app"]
        CI["GitHub Actions (CI)"]
    end

    B --> DNS --> TR
    TR -->|demo.listercore.es| APP
    TR -->|livekit.listercore.es| LK
    TR -->|storage.listercore.es| MO
    APP --> API
    API --> DB
    API --> RD
    API --> MO
    B -. UDP .-> LK
    R1 --> CI
    R1 -->|push a main| DK
    R2 -->|push a main| DK
    DK -->|docker build + run| APP
    DK -->|docker build + run| API
```

## Cambios respecto del Sprint 1

| Sprint 1 (diseño)                                    | Sprint 3 (implementado)                                                                                   |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| "Solo `lt-edu-app` tiene dominio"                    | Se mantiene para la API y la base. LiveKit y MinIO también tienen dominio: el video va directo del navegador a LiveKit por WebRTC, y MinIO responde `403` sin credenciales (los archivos se descargan a través de la API). |
| Proxy de Dokploy delante                             | Cloudflare delante de Traefik: el servidor no expone su IP y recibe HTTP/3.                               |
| Despliegue manual                                    | Imágenes construidas por Dokploy desde GitHub; migraciones automáticas al arrancar (`entrypoint.sh`).      |
| REST no estaba previsto (ADR-009 en Sprint 2)        | La pasarela REST corre en el mismo binario, pero **no** se publica: solo la usan Jest, k6 y Swagger en local. |
