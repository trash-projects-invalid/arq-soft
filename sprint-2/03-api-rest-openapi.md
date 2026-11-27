# 4. Endpoints REST documentados con OpenAPI / Swagger

## Cómo verla

| Recurso                  | URL (local)                                   |
| ------------------------ | --------------------------------------------- |
| **Swagger UI**           | <http://localhost:5050/api/docs>              |
| Documento OpenAPI (JSON) | <http://localhost:5050/api/docs/openapi.json> |
| Fuente de las rutas      | `lt-edu-api/rest/http.yaml`                   |

El documento se genera con `make rest` (buf + `protoc-gen-openapiv2`) y queda embebido en el binario. Para probar en Swagger: **Authorize** → `Bearer <token>`. Hay dos formas de obtener el token: `POST /api/v1/auth/sign-in` o, en la demo, `go run ./cmd/demosessions -slug demo-ebr`.

## Convenciones

| Aspecto       | Regla                                                                                                                                                               |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Prefijo       | `/api/v1/institutions/{institution_slug}`                                                                                                                           |
| Autenticación | `Authorization: Bearer <token>`                                                                                                                                     |
| JSON          | Nombres en `snake_case` (los del `.proto`); todos los campos presentes                                                                                              |
| Filtros       | Los campos que no van en la ruta ni en el cuerpo se envían como _query_ (`?limit=20&query=…`)                                                                       |
| Errores       | `{"error": {"code": "…", "message": "…", "fields": {…}}}`                                                                                                           |
| Códigos HTTP  | 400 validación · 401 sin sesión · 403 rol sin permiso o módulo desactivado (`module_disabled`) · 404 no existe o es de otra institución · 409 conflicto de estado (`term_closed`) · 429 límite de peticiones |

## Endpoints (40 operaciones en 33 rutas)

| Módulo                | Método y ruta                                                     | Operación gRPC                                   | RF   |
| --------------------- | ----------------------------------------------------------------- | ------------------------------------------------ | ---- |
| Institución           | `GET /context`                                                    | `AcademicService.GetContext`                     | RF02 |
|                       | `GET /members`                                                    | `InstitutionService.ListMembers`                 | RF04 |
|                       | `GET /audit-events`                                               | `InstitutionService.ListAuditEvents`             | RF04 |
| Módulos               | `GET /management`                                               | `AcademicService.GetManagement` (incluye `disabled_modules`) | RF02 |
|                       | `GET /modules` · `PUT /modules/{key}`                           | `InstitutionService.ListModules` · `SetModule` | RF01 |
| Estructura y periodos | `GET /structure`                                                  | `AcademicService.GetStructure`                   | RF05 |
|                       | `GET /periods` · `POST /periods`                                  | `ListPeriods` · `CreatePeriod`                   | RF05 |
|                       | `GET /periods/{id}` · `DELETE /periods/{id}`                      | `GetPeriod` · `DeletePeriod`                     | RF05 |
|                       | `PATCH /periods/{id}/status`                                      | `SetPeriodStatus`                                | RF05 |
| Estudiantes           | `GET /students` · `POST /students`                                | `ListStudents` · `CreateStudent`                 | RF06 |
|                       | `GET/PUT/DELETE /students/{id}`                                   | `GetStudent` · `UpdateStudent` · `DeleteStudent` | RF06 |
| Matrícula             | `GET /enrollments` · `POST /enrollments`                          | `GetEnrollmentBoard` · `Enroll`                  | RF06 |
|                       | `DELETE /enrollments/{id}`                                      | `DeleteEnrollment` (solo una matrícula registrada por error) | RF06 |
|                       | `POST /enrollments/{id}/end`                                      | `EndEnrollment` (traslado o retiro)              | RF06 |
| Asistencia            | `POST /attendance/card-codes`                                   | `CardCodes` (QR de los carnets)    | RF07 |
|                       | `GET /attendance/overview`                                        | `AttendanceService.GetOverview`                  | RF07 |
|                       | `POST /attendance/scans`                                          | `Scan` (QR del carnet)                           | RF07 |
|                       | `GET/PUT /sections/{section_id}/attendance`                       | `GetRoster` · `MarkStudents`                     | RF07 |
|                       | `POST /sections/{section_id}/attendance/close`                    | `CloseDay`                                       | RF07 |
|                       | `GET /me/attendance`                                              | `MyAttendance`                                   | RF07 |
| Notas                 | `GET /gradebook`                                                  | `AssessmentService.GetGradebook`                 | RF08 |
|                       | `GET /assignments/{assignment_id}/sheet`                          | `GetSheet`                                       | RF08 |
|                       | `PUT /assignments/{assignment_id}/levels`                         | `SaveLevels` (AD, A, B, C)                       | RF08 |
|                       | `PUT /assignments/{assignment_id}/scores`                         | `SaveScores` (vigesimal)                         | RF08 |
|                       | `POST /sections/{section_id}/assignments/{assignment_id}/submit`  | `Submit`                                         | RF08 |
|                       | `GET /students/{student_id}/report-card` · `GET /me/report-cards` | `GetReportCard` · `MyReportCards`                | RF11 |
| Pagos (opcional)      | `GET /finance/summary` · `GET /finance/plans`                   | `FinanceService.GetSummary` · `ListPlans` | RF13 |
| Cierre                | `GET /periods/{period_id}/closing`                                | `ClosingService.GetClosing`                      | RF09 |
|                       | `GET /sections/{section_id}/closing`                              | `GetSectionClosing`                              | RF09 |
|                       | `POST /sections/{section_id}/closing/confirm`                     | `ConfirmSection`                                 | RF09 |

Fuera del prefijo, escritos a mano en Fiber: `POST /api/v1/auth/sign-in` y el resto de `/auth`, `GET /api/v1/health`, adjuntos y `GET /api/v1/live` (WebSocket).

## Ejemplo

```http
PUT /api/v1/institutions/demo-ebr/assignments/01a2…/levels
Authorization: Bearer 3f9c…
Content-Type: application/json

{ "term_id": "01a2…", "marks": [{ "student_id": "01a2…", "competency_id": "01a2…", "level": "A" }] }
```

```http
HTTP/1.1 409 Conflict
Content-Type: application/json

{ "error": { "code": "term_closed", "message": "El periodo de evaluación está cerrado: las notas ya no se cambian." } }
```
