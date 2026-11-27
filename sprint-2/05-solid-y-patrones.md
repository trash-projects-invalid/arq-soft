# 6. Principios SOLID y patrones de diseño

## Principios SOLID

| Principio                         | Cómo se aplica en `lt-edu-api`                                                                                                                        | Ejemplo                                                                           |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **S** · Responsabilidad única     | Cada servicio atiende un módulo y cada adaptador una tecnología. La pasarela REST solo traduce HTTP ↔ gRPC: no valida ni decide nada.                 | `AttendanceService` (asistencia) · `inbound/rest/rest.go` (traducción)            |
| **O** · Abierto/cerrado           | La API REST se agregó **sin modificar el núcleo**: es un adaptador nuevo. Un tipo nuevo de institución es un perfil más, no un `if` en cada servicio. | `rest/http.yaml` · `academic_profiles.go`                                         |
| **L** · Sustitución de Liskov     | Cualquier implementación de un puerto sirve al servicio: el repositorio de PostgreSQL o uno en memoria en las pruebas unitarias.                      | `fakeRepo` (en memoria) implementa `port.AuthRepository` en `google_auth_test.go` |
| **I** · Segregación de interfaces | Puertos pequeños y específicos: `Mailer`, `PasswordHasher`, `CaptchaVerifier`, `SecretBox` en vez de un "servicio de infraestructura" general.        | `internal/core/port/auth.go`                                                      |
| **D** · Inversión de dependencias | El núcleo depende de interfaces (`core/port`, 38 interfaces); `cmd/server/main.go` crea las implementaciones concretas y las inyecta.                 | `service.NewAttendanceService(postgres.NewAttendanceRepository(db), …)`           |

**Observación:** algunos servicios dependen de otros servicios concretos, por ejemplo `AssessmentService` usa `*AttendanceService` y `*AcademicService`. Dentro de un monolito modular es aceptable. Si un módulo se extrae a un servicio aparte, esa dependencia debe pasar a un puerto.

## Patrones de diseño

| Patrón                                         | Dónde                                                                        | Para qué                                                                                                    |
| ---------------------------------------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Puertos y adaptadores**                      | `core/port` + `adapter/*`                                                    | Aislar el negocio de la tecnología (enfoque hexagonal).                                                     |
| **Repository**                                 | `adapter/outbound/postgres/*_repository.go`                                  | Encapsular el SQL; cada método recibe `institution_id`.                                                     |
| **Adapter**                                    | `adapter/outbound/mailer`, `objectstore`, `google`, `turnstile`              | Adaptar SMTP, S3, OAuth y Turnstile a los puertos del núcleo.                                               |
| **Gateway / Proxy**                            | `adapter/inbound/rest`                                                       | Exponer REST delegando todo en el servidor gRPC existente.                                                  |
| **Strategy**                                   | `academic_profiles.go` (`profileFor(kind)`), `closing_policy.go` (`ruleFor`) | Cambiar vocabulario, escala y regla de promoción según el tipo de institución, sin condicionales dispersos. |
| **Chain of Responsibility**                    | `gogrpc.ChainUnaryInterceptor(recover, cliente, log, límite)`                | Cada interceptor resuelve una preocupación transversal y pasa al siguiente.                                 |
| **Dependency Injection** (raíz de composición) | `cmd/server/main.go`                                                         | Un solo lugar arma el grafo de objetos; los servicios reciben sus dependencias.                             |
| **Publish/Subscribe**                          | `LiveService.Notify` → Redis Streams → WebSocket                             | Avisar a las páginas abiertas que algo cambió, sin consultas periódicas.                                    |
| **Generación desde contrato**                  | `buf` + `.proto` → Go, TypeScript, REST y OpenAPI                            | Un contrato, cuatro artefactos consistentes.                                                                |
| **Null Object / opcional**                     | `store.Ready()`, `googleOAuth.Configured()`                                  | La API arranca aunque falte un proveedor; la función afectada queda apagada (AC04).                         |
