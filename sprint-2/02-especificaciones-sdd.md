# 3. Especificaciones SDD de las funcionalidades implementadas

Cada especificación sigue el mismo formato: historia y requisitos de origen (Sprint 1), endpoints, reglas de negocio, **criterios de aceptación** (Dado / Cuando / Entonces) y **tareas técnicas**. Cada criterio apunta a la prueba Jest que lo verifica (`lt-edu-api/tests/api/specs/`).

---

## SDD-01 · Acceso y aislamiento entre instituciones

| Campo     | Contenido                                                                                                                         |
| --------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Origen    | HU02 · RF03, RF04 · AC01 / EQ-01                                                                                                  |
| Endpoints | Todos los de `/api/v1/institutions/{institution_slug}/…`                                                                          |
| Regla     | La institución de trabajo sale de la **sesión**; el slug de la URL solo elige entre las instituciones donde el usuario tiene rol. |

**Criterios de aceptación**

| #   | Dado                                    | Cuando                            | Entonces                                              | Prueba                          |
| --- | --------------------------------------- | --------------------------------- | ----------------------------------------------------- | ------------------------------- |
| CA1 | una petición sin token                  | pide cualquier recurso            | responde **401** `unauthenticated`                    | `01-acceso` · sin token         |
| CA2 | un token inventado                      | pide cualquier recurso            | responde **401**                                      | `01-acceso` · token inventado   |
| CA3 | un director de la institución A         | pide un estudiante de B por su id | responde **404** y no aparece ningún dato de B        | `02-aislamiento`                |
| CA4 | una secretaria de A                     | intenta editar un estudiante de B | responde **404** y el estudiante de B no cambia       | `02-aislamiento`                |
| CA5 | una sesión de A                         | usa el slug de B en la URL        | sigue trabajando sobre A                              | `02-aislamiento`                |
| CA6 | 500 peticiones concurrentes de A y de B | llegan mezcladas                  | cada respuesta pertenece a la institución de su token | `02-aislamiento` · concurrentes |

**Tareas técnicas**

- [x] Resolver la institución en `core/service/scope.go` (`resolveInstitution`) a partir de la sesión.
- [x] Filtrar cada consulta de repositorio por `institution_id`.
- [x] Traducir errores de dominio a `{"error": {code, message, fields}}` con el estado HTTP correcto (`inbound/rest/rest.go`).
- [x] Copiar cada petición antes de pasarla a la pasarela (`detach`), corrección hallada por CA6.

---

## SDD-02 · Configuración por tipo de institución y permisos por rol

| Campo     | Contenido                                                                                                                     |
| --------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Origen    | HU01 · RF01, RF02, RF04 · AC02 / EQ-02                                                                                        |
| Endpoints | `GET /context` · `GET /periods` · `GET /gradebook`                                                                            |
| Regla     | El tipo de institución define vocabulario, clase de periodo y escala; el rol define qué operaciones puede hacer cada usuario. |

| #   | Dado                             | Cuando                          | Entonces                                              | Prueba             |
| --- | -------------------------------- | ------------------------------- | ----------------------------------------------------- | ------------------ |
| CA1 | un colegio (EBR) y un CEBA (EBA) | piden su contexto               | cada uno recibe su tipo y su propio nombre de periodo | `03-adaptabilidad` |
| CA2 | un colegio EBR                   | lista sus periodos              | todos son de la clase del tipo (`school_year`)        | `03-adaptabilidad` |
| CA3 | un colegio EBR                   | abre el registro de notas       | la escala es **literal** (AD, A, B, C)                | `03-adaptabilidad` |
| CA4 | un docente                       | intenta crear un periodo        | **403** `academic_read_only`                          | `03-adaptabilidad` |
| CA5 | un docente                       | intenta registrar un estudiante | **403** `people_read_only`                            | `03-adaptabilidad` |
| CA6 | tesorería                        | abre el registro de notas       | **403** `grades_forbidden`                            | `03-adaptabilidad` |
| CA7 | un docente                       | abre el registro de notas       | solo ve sus propios cursos (`own_only`)               | `03-adaptabilidad` |

**Tareas técnicas:** [x] perfil por tipo en `academic_profiles.go` · [x] contexto con vocabulario en `GET /context` · [x] verificación de rol en cada caso de uso.

---

## SDD-03 · Periodos académicos

| Campo     | Contenido                                                                       |
| --------- | ------------------------------------------------------------------------------- |
| Origen    | HU03 · RF05                                                                     |
| Endpoints | `GET/POST /periods` · `GET/DELETE /periods/{id}` · `PATCH /periods/{id}/status` |

| #   | Dado                     | Cuando                                                | Entonces                                                        | Prueba        |
| --- | ------------------------ | ----------------------------------------------------- | --------------------------------------------------------------- | ------------- |
| CA1 | un director              | crea un periodo sin nombre y con fin antes del inicio | **400** `validation` con `fields.name` y `fields.endsOn`        | `04-periodos` |
| CA2 | un director              | crea "Año lectivo 2041"                               | el periodo queda en `planning`, bimestral y con **4 bimestres** | `04-periodos` |
| CA3 | un periodo creado        | se pide por id y en la lista                          | aparece en ambos                                                | `04-periodos` |
| CA4 | un periodo sin secciones | se elimina                                            | **200** y luego **404** al pedirlo                              | `04-periodos` |

**Tareas técnicas:** [x] reglas REST de periodos · [x] validación en `AcademicService.CreatePeriod` · [x] cortes generados según el esquema del tipo.

---

## SDD-04 · Registro de estudiantes

| Campo     | Contenido                                              |
| --------- | ------------------------------------------------------ |
| Origen    | HU04 · RF06                                            |
| Endpoints | `GET/POST /students` · `GET/PUT/DELETE /students/{id}` |

| #   | Dado                        | Cuando                                      | Entonces                                                  | Prueba           |
| --- | --------------------------- | ------------------------------------------- | --------------------------------------------------------- | ---------------- |
| CA1 | secretaría                  | registra con DNI de 2 dígitos y sin nombres | **400** con `fields.documentNumber` y `fields.givenNames` | `05-estudiantes` |
| CA2 | secretaría                  | registra un estudiante válido               | **200**, estado `active` y código `AAAA-NNNN`             | `05-estudiantes` |
| CA3 | un estudiante ya registrado | se registra otro con el mismo DNI           | **400** "Ya hay un estudiante con ese documento"          | `05-estudiantes` |
| CA4 | un estudiante               | se editan sus nombres                       | la respuesta trae los datos nuevos                        | `05-estudiantes` |
| CA5 | un estudiante               | se busca por documento con `limit=5`        | aparece y la lista no pasa de 5                           | `05-estudiantes` |
| CA6 | un estudiante sin matrícula | se elimina                                  | **200** y luego **404**                                   | `05-estudiantes` |

**Tareas técnicas:** [x] reglas REST de estudiantes · [x] validación de DNI y unicidad por institución · [x] paginación (`limit`, `offset`).

---

## SDD-05 · Asistencia de estudiantes

| Campo     | Contenido                                                                                           |
| --------- | --------------------------------------------------------------------------------------------------- |
| Origen    | HU05 · RF07                                                                                         |
| Endpoints | `GET/PUT /sections/{section_id}/attendance` · `POST /attendance/scans` · `GET /attendance/overview` |

| #   | Dado                      | Cuando                         | Entonces                                              | Prueba          |
| --- | ------------------------- | ------------------------------ | ----------------------------------------------------- | --------------- |
| CA1 | el docente de una sección | abre la lista del día          | trae una fila por estudiante matriculado              | `06-asistencia` |
| CA2 | el docente                | marca un estado que no existe  | **400** con `fields.marks`                            | `06-asistencia` |
| CA3 | el docente                | marca tardanza a un estudiante | la fila queda en `late` y el conteo de tardanzas sube | `06-asistencia` |
| CA4 | dirección                 | lee un carnet desconocido      | **404** `card_unknown`, no se registra nada           | `06-asistencia` |

**Tareas técnicas:** [x] reglas REST de asistencia · [x] validación de estados (`present`, `late`, `absent`, `justified`) · [x] conteo por sección.

---

## SDD-06 · Notas por competencias y cierre de bimestre

| Campo     | Contenido                                                                                       |
| --------- | ----------------------------------------------------------------------------------------------- |
| Origen    | HU06, HU07 · RF08, RF09                                                                         |
| Endpoints | `GET /gradebook` · `GET /assignments/{id}/sheet` · `PUT /assignments/{id}/levels` · `…/closing` |
| Regla     | **Cerrar un periodo de evaluación bloquea sus notas** (regla de negocio 3 del Sprint 1).        |

| #   | Dado                     | Cuando                           | Entonces                                            | Prueba     |
| --- | ------------------------ | -------------------------------- | --------------------------------------------------- | ---------- |
| CA1 | un bimestre abierto      | el docente abre su hoja          | `locked: false`, `can_edit: true`, escala `literal` | `07-notas` |
| CA2 | un bimestre abierto      | el docente guarda el nivel "Z"   | **400** "El nivel de logro es AD, A, B o C."        | `07-notas` |
| CA3 | un bimestre abierto      | el docente guarda "AD"           | **200** y la hoja devuelve "AD" en esa competencia  | `07-notas` |
| CA4 | un bimestre **cerrado**  | el docente intenta guardar "A"   | **409** `term_closed`, la nota no cambia            | `07-notas` |
| CA5 | el curso de otro docente | el docente intenta abrir su hoja | **403** o **404**                                   | `07-notas` |

**Tareas técnicas:** [x] reglas REST de notas y cierre · [x] `ErrTermClosed` en `AssessmentService` · [x] restaurar la nota original al terminar la prueba.

---

## SDD-07 · Módulos opcionales por institución

| Campo     | Contenido                                                                                                        |
| --------- | ---------------------------------------------------------------------------------------------------------------- |
| Origen    | HU01 · RF01, RF02, RF04 · AC02 / EQ-02                                                                           |
| Endpoints | `GET /modules` · `PUT /modules/{key}` · `GET /management` · bloqueo en los servicios de cada módulo opcional    |
| Regla     | Un módulo apagado desaparece del menú de todos los roles y la API rechaza sus llamadas desde la petición siguiente, sin desplegar. |

| #   | Dado                         | Cuando                                   | Entonces                                                        | Prueba       |
| --- | ---------------------------- | ---------------------------------------- | --------------------------------------------------------------- | ------------ |
| CA1 | cualquier rol                | lista los módulos                        | ve pagos, aula virtual, simulacros, cumplimiento y APAFA; `can_manage` solo para dirección | `08-modulos` |
| CA2 | un docente                   | intenta apagar un módulo                 | **403** `modules_read_only`                                     | `08-modulos` |
| CA3 | dirección                    | apaga un módulo que no existe            | **400** `module_unknown`                                        | `08-modulos` |
| CA4 | dirección apagó pagos        | tesorería consulta sus planes            | **403** `module_disabled` y `/management` lo lista              | `08-modulos` |
| CA5 | pagos apagado en `demo-ebr`  | se usan notas en EBR y pagos en el instituto | ambos siguen respondiendo **200**                           | `08-modulos` |
| CA6 | dirección vuelve a encenderlo | tesorería consulta                      | **200** de nuevo                                                | `08-modulos` |
| CA7 | cada cambio                  | se consulta la auditoría                 | aparece "Desactivó/Activó el módulo Pensiones y pagos"          | `08-modulos` |

**Tareas técnicas**

- [x] Migración `0037_institution_modules` (`iam.disabled_modules`).
- [x] `InstitutionService.Modules`, `SetModule` y `ModuleAllowed` (`core/service/institution_modules.go`).
- [x] Interceptor gRPC `moduleInterceptor`, que mapea cada servicio a su módulo.
- [x] `GetManagement` devuelve `disabled_modules`; el panel los quita del menú (`canAccess`) y muestra los interruptores en Configuración › Institución.
- [x] Solo los módulos cuyo servicio no usa otro módulo son opcionales. Clases en vivo, tutoría virtual y permanencia comparten servicio con tutoría, psicología y aula, así que no se pueden apagar solos.

---

## SDD-08 · Matrícula y retiro

| Campo     | Contenido                                                                                   |
| --------- | ------------------------------------------------------------------------------------------- |
| Origen    | HU04 · RF06 · regla de negocio 4 ("nada académico se borra")                                |
| Endpoints | `GET/POST /enrollments` · `POST /enrollments/{id}/end` · `DELETE /enrollments/{id}`         |

| #   | Dado                              | Cuando                               | Entonces                                     | Prueba          |
| --- | --------------------------------- | ------------------------------------ | -------------------------------------------- | --------------- |
| CA1 | un estudiante y una sección con vacantes | secretaría lo matricula        | **200**, matrícula `active` en esa sección   | `09-matricula`  |
| CA2 | un estudiante ya matriculado      | se le matricula otra vez en el periodo | **409** `already_enrolled`                 | `09-matricula`  |
| CA3 | un estudiante con matrícula       | se intenta eliminarlo                | **409** `student_enrolled`                   | `09-matricula`  |
| CA4 | una matrícula activa              | se registra el retiro                | queda `withdrawn`                            | `09-matricula`  |
| CA5 | una matrícula retirada            | se reactiva                          | vuelve a `active`                            | `09-matricula`  |
| CA6 | un docente                        | intenta matricular                   | **403**                                      | `09-matricula`  |

---

## SDD-09 · Estados del periodo y cierre de sección

| Campo     | Contenido                                                                               |
| --------- | --------------------------------------------------------------------------------------- |
| Origen    | HU07 · RF05, RF09                                                                       |
| Endpoints | `PATCH /periods/{id}/status` · `GET /periods/{id}/closing` · `POST /sections/{id}/closing/confirm` |

| #   | Dado                                  | Cuando                                   | Entonces                               | Prueba      |
| --- | ------------------------------------- | ---------------------------------------- | -------------------------------------- | ----------- |
| CA1 | ya hay un periodo en curso            | se activa otro                           | **409** `active_period_taken`          | `10-cierre` |
| CA2 | un periodo                            | se pide un estado que no existe          | **400** `invalid_status`               | `10-cierre` |
| CA3 | el periodo en curso                   | dirección abre el resumen de cierre      | lista sus secciones y `last_term_closed: false` | `10-cierre` |
| CA4 | el último bimestre sigue abierto      | dirección confirma la situación final    | **409** `last_term_open`               | `10-cierre` |

**Criterios agregados a especificaciones anteriores:** SDD-01 · el carnet de otra institución no registra asistencia (404 `card_unknown`), y el intento queda en el registro con `user_id`. SDD-02 · el instituto usa semestres y escala vigesimal. SDD-05 · el QR de un carnet válido registra la asistencia.
