# 1–2. Implementación del estilo y del enfoque arquitectónico

## 1. Estilo: monolito modular

El estilo documentado en el Sprint 1 ([estilo arquitectónico](../sprint-1/02-arquitectura-software/01-estilo-arquitectonico.md)) está implementado en `lt-edu-api`: **un solo binario Go** (`cmd/server`) que arranca todos los módulos, con una sola base PostgreSQL y un solo despliegue.

| Decisión (Sprint 1)              | Dónde se ve en el código                                                                                           |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| ADR-001 Monolito modular         | `cmd/server/main.go` construye todos los servicios y los expone en dos puertos (HTTP 5050 y gRPC 5051).            |
| ADR-003 Next.js como BFF         | `lt-edu-app/features/*/actions` llaman a la API desde el servidor; el navegador nunca ve el token.                 |
| ADR-004 gRPC con Protobuf        | `proto/ltedu/<módulo>/v1/*.proto` → `internal/adapter/inbound/grpc/gen` (Go) y `lt-edu-app/lib/api/grpc/gen` (TS). |
| ADR-005 `institution_id` en todo | 71 de 125 tablas de negocio tienen `institution_id`; 61 índices empiezan por esa columna.                          |
| ADR-006 Configuración por tipo   | `internal/core/service/academic_profiles.go`: un perfil por tipo (vocabulario, periodos, escala).                  |
| **ADR-009 (nuevo) API REST**     | `rest/http.yaml` + `internal/adapter/inbound/rest`: pasarela REST generada desde los contratos gRPC.               |

### ADR-009 · API REST generada desde los contratos gRPC

| Campo         | Contenido                                                                                                                                                         |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Contexto      | El Sprint 2 exige endpoints REST documentados con OpenAPI. El negocio ya está expuesto por gRPC y no se quiere duplicar lógica.                                   |
| Decisión      | Mapear cada RPC a un verbo y una ruta HTTP en `rest/http.yaml` y generar con **grpc-gateway** la pasarela REST y el documento **OpenAPI**.                        |
| Cómo funciona | Cada petición REST se convierte en una llamada gRPC a la propia API por el _loopback_, así REST y gRPC pasan por los mismos interceptores y servicios del núcleo. |
| Consecuencias | Cero lógica duplicada; los contratos `.proto` siguen siendo la fuente única. Costo: un salto local extra por petición (medido en EQ-03).                          |

## 2. Enfoque: arquitectura hexagonal

Cada capa del enfoque hexagonal corresponde a una carpeta. El REST nuevo es **un adaptador de entrada más**: no tocó el núcleo.

```
lt-edu-api/
├── cmd/server/main.go                 ← raíz de composición: crea adaptadores y los inyecta en los servicios
├── internal/core/                     ← NÚCLEO (no importa ningún adaptador)
│   ├── domain/                        ← entidades, reglas y errores de dominio (ErrNotFound, ErrTermClosed…)
│   ├── port/                          ← 38 interfaces: repositorios y proveedores (Mailer, ObjectStore…)
│   └── service/                       ← casos de uso por módulo (AttendanceService, AssessmentService…)
├── internal/adapter/inbound/          ← ADAPTADORES DE ENTRADA
│   ├── grpc/                          ← servidores gRPC por módulo + interceptores
│   ├── http/                          ← Fiber: autenticación, archivos, WebSocket, salud
│   └── rest/                          ← NUEVO: pasarela REST (grpc-gateway) + OpenAPI + Swagger UI
└── internal/adapter/outbound/         ← ADAPTADORES DE SALIDA
    ├── postgres/  redisclient/  objectstore/  mailer/  pdf/  google/  turnstile/  xlsx/ …
```

```mermaid
flowchart LR
    C["Cliente REST<br/>(Swagger, Jest, k6)"] -->|HTTP JSON| R["inbound/rest<br/>grpc-gateway"]
    B["lt-edu-app"] -->|gRPC| G["inbound/grpc<br/>interceptores"]
    R -->|gRPC loopback| G
    G --> S["core/service"]
    S --> P["core/port"]
    PG["outbound/postgres"] -. implementa .-> P
    RD["outbound/redisclient"] -. implementa .-> P
```

### Flujo de una petición REST

1. `PUT /api/v1/institutions/demo-ebr/sections/{id}/attendance` llega a Fiber (`inbound/http/router.go`).
2. Fiber la entrega a la pasarela (`inbound/rest/rest.go`), que **copia la petición** (ver [EQ-01](07-validacion-atributos-calidad.md#eq-01)) y la traduce a `AttendanceService.MarkStudents`.
3. El servidor gRPC aplica los interceptores: recuperación de pánicos, IP del cliente, registro y límite de peticiones.
4. `AttendanceService` valida la sesión, resuelve la institución **desde la sesión** (`core/service/scope.go`) y aplica las reglas.
5. `postgres.AttendanceRepository` guarda filtrando por `institution_id`.
6. Un error de dominio (`domain.Error`) se traduce a código gRPC y luego a HTTP con el cuerpo `{"error": {code, message, fields}}`.

### Cambios de código del Sprint 2

| Archivo                                                 | Cambio                                                                 |
| ------------------------------------------------------- | ---------------------------------------------------------------------- |
| `rest/http.yaml`, `rest/openapi.yaml`                   | Reglas REST de 33 operaciones y opciones del documento OpenAPI         |
| `buf.gen.rest.yaml`, `Makefile` (`make rest`)           | Generación de la pasarela y del OpenAPI                                |
| `internal/adapter/inbound/rest/`                        | Adaptador REST, manejador de errores, Swagger UI                       |
| `internal/adapter/inbound/http/router.go`               | Monta `/api/v1/institutions/*`, `/api/docs` y `/api/docs/openapi.json` |
| `cmd/server/main.go`                                    | Crea la pasarela y agrega **apagado ordenado** con SIGTERM             |
| `tests/api/`, `tests/load/`, `.github/workflows/ci.yml` | Pruebas Jest, pruebas k6 y CI                                          |
