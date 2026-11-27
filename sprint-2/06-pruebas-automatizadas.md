# 7. Pruebas automatizadas con Jest y CI/CD

## Organización

| Nivel                          | Herramienta                    | Dónde                                                | Qué valida                                                           |
| ------------------------------ | ------------------------------ | ---------------------------------------------------- | -------------------------------------------------------------------- |
| Unitarias del núcleo           | `go test`                      | `lt-edu-api/internal/**/*_test.go` (41 archivos)     | Reglas puras: promoción, cierre, calificación, PDF                   |
| **Funcionales de la API REST** | **Jest 30** (Node 22, `fetch`) | `lt-edu-api/tests/api/specs/` (7 suites, 36 pruebas) | Endpoints, reglas de negocio, permisos y aislamiento                 |
| Carga y disponibilidad         | k6                             | `lt-edu-api/tests/load/`                             | EQ-03 y EQ-04 (ver [validación](07-validacion-atributos-calidad.md)) |

Las suites Jest no usan datos fijos. Un _global setup_ abre una sesión por rol en dos instituciones de demostración (`demo-ebr` y `demo-eba`) con `cmd/demosessions`, y cada suite busca sus datos por la API (`lib/fixtures.js`). Las pruebas que escriben dejan los datos como estaban: borran el periodo o el estudiante creado y restauran la nota y la asistencia.

| Suite              | Requisito / escenario | Pruebas |
| ------------------ | --------------------- | :-----: |
| `01-acceso`        | RF03, RF04            |    5    |
| `02-aislamiento`   | EQ-01 · AC01          |    4    |
| `03-adaptabilidad` | EQ-02 · AC02 · RF04   |    8    |
| `04-periodos`      | RF05                  |    4    |
| `05-estudiantes`   | RF06                  |    6    |
| `06-asistencia`    | RF07                  |    4    |
| `07-notas`         | RF08, RF09            |    5    |
| **Total**          |                       | **36**  |

## Cómo ejecutarlas

```sh
cd lt-edu-api
make up                       # Postgres + Redis, migraciones y datos de demostración
make dev                      # API en :5050
cd tests/api && pnpm install
pnpm test                     # Jest contra http://localhost:5050
./run-with-coverage.sh        # Jest + cobertura del backend (API compilada con go build -cover)
```

## Resultado

```
PASS specs/01-acceso.test.js
PASS specs/02-aislamiento.test.js
PASS specs/03-adaptabilidad.test.js
PASS specs/04-periodos.test.js
PASS specs/05-estudiantes.test.js
PASS specs/06-asistencia.test.js
PASS specs/07-notas.test.js
Tests:       36 passed, 36 total
```

## Reporte de cobertura

La suite Jest prueba una API escrita en Go, así que la cobertura de Jest sobre JavaScript solo mide el cliente de pruebas. Para medir el backend, `run-with-coverage.sh` compila la API con **`go build -cover`**, ejecuta Jest contra ella, la detiene con SIGTERM (para eso se agregó el apagado ordenado) y convierte los contadores con `go tool covdata`. El reporte excluye el código generado (`/gen/`).

| Reporte                                                                                          | Archivo                                |  Resultado |
| ------------------------------------------------------------------------------------------------ | -------------------------------------- | ---------: |
| Cliente de pruebas (Jest, líneas)                                                                | `tests/api/coverage/jest/lcov-report/` |     95,2 % |
| **Módulos con endpoints REST** (servicios, servidores gRPC, repositorios y pasarela del alcance) | `tests/api/coverage/go/scope.txt`      | **22,1 %** |
| Pasarela REST (`inbound/rest`)                                                                   | `tests/api/coverage/go/index.html`     |     86,8 % |
| Traducción de errores (`inbound/grpc/errors.go`)                                                 |                                        |     87,5 % |
| Resolución de institución (`core/service/scope.go`)                                              |                                        |     57,1 % |
| Todo el backend escrito a mano                                                                   | `tests/api/coverage/go/summary.txt`    |      6,0 % |
| Unitarias `go test` del núcleo (`core/service`)                                                  | `unit.out` (CI)                        |      8,8 % |

Lectura honesta de los números: la API tiene más de 20 módulos y Jest cubre los 6 del Sprint 1. Dentro de esos 6, cada servicio tiene muchas ramas de tipos de institución que no son EBR (CEBA, CEPRE, instituto), y por eso la cobertura de los servicios queda entre 13 % y 28 %. Lo que más importa para los atributos de calidad sí está bien cubierto: pasarela, errores y resolución de institución. **Siguiente paso:** repetir las suites con `demo-eba` y `demo-institute` para cubrir las otras escalas.

## Integración continua (GitHub Actions)

`lt-edu-api/.github/workflows/ci.yml` corre en cada _push_ a `main` y en cada _pull request_:

```mermaid
flowchart LR
    P["push / PR"] --> G["Job go<br/>gofmt · go vet · go test -cover"]
    G --> A["Job api<br/>servicios postgres:18 + redis:8"]
    A --> M["migrate up + seed"]
    M --> J["run-with-coverage.sh<br/>API -cover + Jest"]
    J --> R["Artefactos: cobertura HTML,<br/>junit.xml, resumen en el job"]
```

| Paso                    | Qué hace                                                                   |
| ----------------------- | -------------------------------------------------------------------------- |
| `gofmt` / `go vet`      | Falla si hay código sin formato o errores de análisis estático             |
| `go test -coverprofile` | Pruebas unitarias del núcleo y su cobertura                                |
| Servicios               | PostgreSQL 18 y Redis 8 como contenedores del job                          |
| `migrate up` + `seed`   | Base limpia con las instituciones de demostración                          |
| `run-with-coverage.sh`  | API con cobertura + 36 pruebas Jest                                        |
| Artefactos              | `index.html` de cobertura, `scope.txt`, `junit.xml` y reporte lcov de Jest |
