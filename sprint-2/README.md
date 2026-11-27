# ListerCore Edu · Sprint 2: Implementación y validación de la arquitectura

En este sprint la arquitectura del [Sprint 1](../sprint-1/) se lleva a código y se valida con pruebas: API REST documentada, pruebas automatizadas con CI y pruebas de los cuatro escenarios de calidad.

## Actividades del entregable

| #  | Actividad (PDF del Sprint 2)                              | Documento                                                                 | Evidencia en el código                                    |
| -- | --------------------------------------------------------- | ------------------------------------------------------------------------- | --------------------------------------------------------- |
| 1  | Implementar el estilo arquitectónico                      | [01 · Implementación de la arquitectura](01-implementacion-arquitectura.md) | `lt-edu-api/cmd/server/main.go`                           |
| 2  | Aplicar el enfoque arquitectónico (hexagonal)             | [01 · Implementación de la arquitectura](01-implementacion-arquitectura.md#2-enfoque-arquitectura-hexagonal) | `internal/core`, `internal/adapter`  |
| 3  | Especificaciones SDD con criterios de aceptación y tareas | [02 · Especificaciones SDD](02-especificaciones-sdd.md)                   | 9 especificaciones, 49 criterios                          |
| 4  | Endpoints REST con OpenAPI/Swagger                        | [03 · API REST y OpenAPI](03-api-rest-openapi.md)                         | `rest/http.yaml`, `/api/docs`                             |
| 5  | Base de datos y estrategia de caché                       | [04 · Base de datos y caché](04-base-de-datos-y-cache.md)                 | `migrations/`, `adapter/outbound/postgres`                |
| 6  | SOLID y patrones de diseño                                | [05 · SOLID y patrones](05-solid-y-patrones.md)                           | `core/port`, `academic_profiles.go`, interceptores        |
| 7  | Pruebas con Jest, cobertura y GitHub Actions              | [06 · Pruebas automatizadas](06-pruebas-automatizadas.md)                 | `tests/api/`, `.github/workflows/ci.yml`                  |
| 8  | Pruebas de los escenarios de calidad (k6 hasta 2 000 VUs) | [07 · Validación de atributos de calidad](07-validacion-atributos-calidad.md) | `tests/load/`                                         |

## Entregables

| Entregable                                    | Dónde                                                                                  |
| --------------------------------------------- | -------------------------------------------------------------------------------------- |
| Código organizado según la arquitectura       | `lt-edu-api` (hexagonal) y `lt-edu-app` (_features_)                                    |
| Primera versión funcional                     | `make up && make dev` → API en `:5050`; panel en `lt-edu-app`                          |
| Documentación de la API (OpenAPI/Swagger)     | `http://localhost:5050/api/docs`                                                       |
| Pruebas Jest y reporte de cobertura           | `tests/api` → `coverage/go/index.html`, `coverage/jest/`                               |
| Evidencias de los atributos de calidad        | [07 · Validación](07-validacion-atributos-calidad.md) y `tests/load/results/`          |

## Cómo reproducir todo

```sh
cd lt-edu-api
make up && make dev                                # base, datos de demostración y API
cd tests/api && pnpm install && ./run-with-coverage.sh   # 57 pruebas Jest + cobertura
cd ../load && ./run.sh eq03-rendimiento.js         # EQ-03: rampa hasta 2 000 VUs (k6 en Docker)
./eq04-disponibilidad.sh                           # EQ-04: se detiene LiveKit con carga
```
