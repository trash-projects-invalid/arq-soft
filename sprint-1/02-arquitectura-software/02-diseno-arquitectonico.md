# Diseño arquitectónico

El diseño aplica dos enfoques: **arquitectura hexagonal** en el backend y **arquitectura por _features_** en el frontend. Ambos siguen el mismo corte por módulo de negocio, así cada módulo tiene un lugar fijo en los dos proyectos.

## 1. Backend: arquitectura hexagonal (puertos y adaptadores)

| Elemento                | Descripción aplicada a `lt-edu-api`                                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Objetivo                | Que el dominio y los casos de uso no conozcan gRPC, HTTP, PostgreSQL, Redis ni ningún proveedor.                                           |
| Problema que resuelve   | Cambiar el proveedor de correo, de video o de archivos no obliga a tocar las reglas de negocio, y el negocio se prueba sin infraestructura. |
| Dominio                 | `internal/core/domain`: entidades y reglas (estudiante, matrícula, nota, periodo, errores de dominio).                                     |
| Puertos                 | `internal/core/port`: interfaces de repositorio y de proveedores (`AttendanceRepository`, `Mailer`, `ObjectStore`…).                       |
| Servicios de aplicación | `internal/core/service`: casos de uso por módulo (`AttendanceService`, `ClosingService`…), con sus pruebas unitarias.                      |
| Adaptadores de entrada  | `internal/adapter/inbound/grpc` (negocio) y `internal/adapter/inbound/http` (autenticación, archivos, salud, WebSocket).                   |
| Adaptadores de salida   | `internal/adapter/outbound/`: `postgres`, `redisclient`, `objectstore`, `mailer`, `pdf`, `google`, `turnstile`, `xlsx`.                    |
| Regla de dependencia    | Los adaptadores dependen del núcleo; el núcleo nunca importa un adaptador.                                                                 |

```mermaid
flowchart LR
    subgraph IN["Adaptadores de entrada"]
        GRPC["gRPC<br/>servidores por módulo"]
        HTTP["HTTP Fiber<br/>auth · archivos · WS"]
    end

    subgraph CORE["Núcleo (internal/core)"]
        direction TB
        SVC["Servicios de aplicación<br/>casos de uso"]
        DOM["Dominio<br/>entidades · reglas"]
        PORT["Puertos<br/>repositorios · proveedores"]
        SVC --> DOM
        SVC --> PORT
    end

    subgraph OUT["Adaptadores de salida"]
        PG["PostgreSQL"]
        RD["Redis"]
        OBJ["MinIO"]
        EXT["SMTP · Google · LiveKit · PDF"]
    end

    GRPC --> SVC
    HTTP --> SVC
    PG -. implementa .-> PORT
    RD -. implementa .-> PORT
    OBJ -. implementa .-> PORT
    EXT -. implementa .-> PORT
```

## 2. Frontend: arquitectura por _features_

| Elemento               | Descripción aplicada a `lt-edu-app`                                                                                                      |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Objetivo               | Que cada módulo tenga todo su código de interfaz en un solo lugar, igual que su servicio en el backend.                                 |
| Problema que resuelve  | Evita carpetas globales donde se mezclan módulos y permite ocultar un módulo completo según la institución.                             |
| Partes                 | `app/`: rutas y _layouts_ delgados. `features/protected/<módulo>/`: `components/`, `hooks/`, `actions/`, `types/index.ts`. `components/ui/` y `lib/`: piezas compartidas. |
| Reglas                 | Una _server action_ por operación; un hook por acción; los componentes solo muestran y llaman hooks; los tipos del módulo en `types/index.ts`. |
| Adaptación por tipo    | El panel carga la sesión (institución, tipo, rol). El menú = módulos activos del tipo ∩ permisos del rol; los nombres de periodo salen del tipo. |

```mermaid
flowchart TB
    PAGE["app/(protected)/dashboard/attendance/students/page.tsx<br/>ruta delgada"] --> COMP["features/protected/attendance/components"]
    COMP --> HOOK["features/protected/attendance/hooks"]
    HOOK --> ACT["features/protected/attendance/actions<br/>server actions"]
    ACT --> CLI["lib/api/grpc<br/>cliente generado de .proto"]
    CLI -->|gRPC + token de sesión| API["lt-edu-api"]
    TYPES["types/index.ts"] -.-> COMP
    TYPES -.-> HOOK
    TYPES -.-> ACT
```

## 3. Componentes arquitectónicos

| Componente        | Tecnología                  | Responsabilidad                                                                            |
| ----------------- | --------------------------- | ------------------------------------------------------------------------------------------ |
| `lt-edu-app`      | Next.js 16 (Node)           | Sitio público, demo y panel; BFF que guarda la sesión en cookie `httpOnly` y llama a la API. |
| `lt-edu-api`      | Go (gRPC + Fiber)           | Reglas de negocio, multi-institución, autenticación, generación de PDF.                    |
| Contratos         | Protobuf (`proto/ltedu`)    | Fuente única de los mensajes y servicios; se genera código Go y TypeScript con `buf`.      |
| PostgreSQL        | PostgreSQL 18               | Datos transaccionales; migraciones versionadas en `migrations/`.                           |
| Redis             | Redis 8                     | Eventos en vivo (Redis Streams) hacia las páginas abiertas.                                |
| Almacenamiento    | MinIO (S3)                  | PDF generados y adjuntos.                                                                  |
| LiveKit           | LiveKit Server              | Salas de video de las clases en vivo; la API emite el token de acceso.                     |

### Módulos de la API

| Módulo                  | Contrato `.proto`                        | Requisitos   |
| ----------------------- | ---------------------------------------- | ------------ |
| Identidad               | REST `/api/v1/auth`                      | RF03, RF04   |
| Institución             | `institution/v1`, `system/v1`            | RF01, RF02   |
| Académico               | `academic/v1`, `teaching/v1`             | RF05         |
| Personas y matrícula    | `people/v1`                              | RF06         |
| Asistencia              | `attendance/v1`                          | RF07         |
| Evaluación y cierre     | `assessment/v1`                          | RF08, RF09   |
| Aula virtual            | `classroom/v1`, `meetings/v1`            | RF10         |
| Documentos              | `documents/v1`                           | RF11         |
| Comunicación            | `announcements/v1`                       | RF12         |
| Finanzas                | `finance/v1`                             | RF13         |

## 4. Reglas entre componentes

| # | Regla                                                                                         | Motivo                                   |
| - | --------------------------------------------------------------------------------------------- | ---------------------------------------- |
| 1 | Solo `lt-edu-app` tiene dominio público; la API vive en la red interna de Docker.            | Un único punto expuesto                  |
| 2 | La institución sale siempre de la sesión: el slug de la URL solo elige entre las del usuario. | Aislamiento entre instituciones (AC01)  |
| 3 | Toda consulta de un repositorio filtra por `institution_id`.                                 | Aislamiento entre instituciones (AC01)  |
| 4 | Un módulo usa a otro solo a través de su servicio, nunca leyendo sus tablas directamente.    | Módulos separables a futuro             |
| 5 | Ningún código pregunta por el nombre de la institución; pregunta por su tipo y módulos activos. | Adaptabilidad (AC02)                   |
| 6 | Toda lista se pagina en la API.                                                               | Rendimiento (AC03)                      |
| 7 | Un proveedor externo que falla devuelve un error de dominio, nunca detiene la API.           | Disponibilidad (AC04)                   |
