# 5. Comportamiento de la base de datos y estrategia de caché

Análisis hecho con la base de demostración (5 instituciones, 132 MB) bajo la carga de EQ-03 (k6, hasta 2 000 VUs). Herramientas: `pg_stat_user_tables`, `pg_stat_activity`, `log_min_duration_statement = 0` (activado solo durante la medición) y `docker stats`.

## 1. Modelo y aislamiento

| Dato                                      | Valor                                                                                                                |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Tablas de negocio                         | 125, en esquemas por módulo (`iam`, `academic`, `enrollment`, `attendance`, `assessment`, `finance`…)                |
| Tablas con `institution_id`               | 71 (el resto cuelga de una que lo tiene: términos de un periodo, filas de una matrícula)                             |
| Índices que empiezan por `institution_id` | 61 de 320                                                                                                            |
| Tablas más grandes                        | `attendance.daily_marks` (240 mil filas), `assessment.competency_marks` (103 mil), `attendance.class_marks` (41 mil) |
| Migraciones                               | 36 versionadas (`migrations/*.up.sql` / `*.down.sql`), embebidas en el binario                                       |
| Pool de conexiones (pgx)                  | Antes: 10 (= núcleos de CPU, fijo). Ahora configurable con `APP__DB__MAX_CONNS` (30 en las pruebas)                  |

Las tablas pequeñas de catálogo (`academic.competencies`, `sections`, `grades`) registran muchas lecturas secuenciales (de 430 mil a 650 mil). Es lo esperado: con pocos cientos de filas, PostgreSQL prefiere leer la tabla entera antes que usar un índice.

## 2. Qué se encontró bajo carga

### Hallazgo 1 · La base de datos es el cuello de botella, por CPU

Con 1 000 VUs, PostgreSQL usó **~140 % de CPU** (la máquina virtual de Docker tiene 2 vCPU), la API ~45 % y Redis 0,1 %. En `pg_stat_activity` había 20 conexiones `active` y ninguna esperando bloqueos: las consultas no se bloquean entre sí, simplemente no hay CPU para todas.

### Hallazgo 2 · El registro de notas calculaba cursos que luego descartaba

`AssessmentRepository.Progress` cuenta alumnos y notas de **cada curso del periodo** con subconsultas correlacionadas. Para un docente, el servicio descartaba en Go los cursos ajenos: calculaba **251 cursos para mostrar 16**. Esa consulta tardaba entre 52 y 62 ms y era más de la mitad de la petición.

**Corrección:** el filtro por docente pasó al SQL (`AND ($4 = '' OR a.staff_id::text = $4)`), y si el docente no tiene ficha de personal la consulta no se hace. Resultado: **~110 ms → ~44 ms** por petición del docente.

### Hallazgo 3 · La sesión se leía varias veces en la misma petición

Cada servicio resolvía la sesión con `AuthService.Me`, que hace 5 consultas (sesión, usuario, roles, TOTP y Google). Asistencia y notas lo llamaban al menos dos veces por petición, y TOTP y Google solo los usa la página "Mi cuenta".

**Corrección:** `AuthService.Principal` (sesión, usuario y roles) con un **memo por petición** (`core/service/request_memo.go`) que abre el interceptor gRPC. Ver la estrategia de caché más abajo.

### Hallazgo 4 · N+1 en el avance de tutoría

En el registro de notas, `tutorProgress` hace **5 consultas por cada sección** que el usuario tutora (7 secciones para el docente de la demo, todas para el director). Con eso, la petición del docente sigue en **48 consultas** y representa cerca de dos tercios de las consultas de toda la mezcla de EQ-03.

| Endpoint (una petición, en caliente) | Consultas |
| ------------------------------------ | --------: |
| `GET /context`                       |         4 |
| `GET /students?limit=20`             |         4 |
| `GET /sections/{id}/attendance`      |         9 |
| `GET /attendance/overview`           |         9 |
| `GET /gradebook` (docente tutor)     |        48 |

**Corrección:** `AssessmentRepository.TutorProgress` cuenta en **una sola consulta** (CTE con alumnos matriculados, competencias transversales, notas llenas y conducta) lo que antes eran 5 consultas por sección, con los mismos filtros. Se comparó la respuesta antes y después en **46 casos** (4 tipos de institución, todos los roles y todos los bimestres): **0 diferencias**.

| `GET /gradebook`          | Antes            | Después          |
| ------------------------- | ---------------- | ---------------- |
| Docente tutor (consultas) | 48               | **14**           |
| Docente tutor (tiempo)    | ~44 ms           | **~18 ms**       |
| Director (tiempo)         | ~180 ms          | **~88 ms**       |

## 3. Efecto de las correcciones (EQ-03, rampa hasta 2 000 VUs)

| Corrida                                 | Peticiones | Rendimiento | Errores | p95 total |  p95 registro de notas |
| --------------------------------------- | ---------: | ----------: | ------: | --------: | ---------------------: |
| Antes                                   |     38 091 |    83 req/s |  1,75 % |    56,2 s | 60,0 s (tiempo límite) |
| Paso 1: filtro por docente + pool de 30 |     72 799 |   161 req/s | **0 %** |    25,5 s |                 26,5 s |
| Paso 2: + memo de sesión por petición   |     74 409 |   165 req/s | **0 %** |    27,3 s |                 31,4 s |
| Paso 3: + consulta agregada de tutoría  |    100 321 |   222 req/s | **0 %** |     9,7 s |                 11,0 s |

Las dos primeras correcciones **duplicaron el rendimiento y eliminaron los errores**. El memo casi no movió el techo; la consulta agregada de tutoría sí: **×2,7 de rendimiento y p95 de 56 s a 9,7 s** respecto de la primera corrida. Ningún endpoint queda con consultas evitables, y el límite que queda es la CPU de PostgreSQL (2 vCPU). Detalle y capacidad medida en [07 · Validación](07-validacion-atributos-calidad.md#eq-03).

## 4. Estrategia de caché

| Nivel                       | Qué se guarda                                                | Dónde                                       | Invalidación                                                            | Estado                            |
| --------------------------- | ------------------------------------------------------------ | ------------------------------------------- | ----------------------------------------------------------------------- | --------------------------------- |
| Por petición (memo)         | Quién llama: sesión, usuario y roles                         | Memoria, en el `context` de la llamada gRPC | Muere con la petición                                                   | **Implementado**                  |
| Sentencias preparadas       | Plan de cada consulta                                        | pgx (`stmtcache_*`), por conexión           | Automática                                                              | Implementado (por defecto en pgx) |
| Eventos en vivo             | Avisos de cambio (ids, no datos)                             | Redis Streams                               | Longitud máxima del _stream_                                            | Implementado                      |
| Entre peticiones: sesión    | Principal por hash del token, TTL corto                      | Redis                                       | Borrar la clave al cerrar sesión, cambiar de rol o suspender al usuario | Propuesto                         |
| Entre peticiones: catálogos | Perfil y ajustes de la institución, estructura, competencias | Redis, clave `inst:{id}:…`                  | Evento de cambio que ya publica `LiveService`                           | Propuesto                         |

**Por qué el memo y no una caché compartida, por ahora.** Una caché de sesiones en Redis entre peticiones ahorraría más consultas, pero cambia una garantía de seguridad: hoy una sesión revocada deja de valer **en la siguiente petición**. Con una caché, seguiría valiendo hasta que venza el TTL o hasta que cada camino de revocación borre la clave (cierre de sesión, cambio de rol, usuario suspendido, cambio de contraseña). El memo por petición da parte del ahorro sin ese riesgo. Por la misma razón **no se usa en los _streams_ gRPC**, que pueden durar más que una sesión.

**Por qué no se agrega caché de datos todavía.** Las mediciones muestran que el costo está en consultas evitables (hallazgos 2 y 4), no en lecturas repetidas de los mismos datos. Cachear el registro de notas escondería el N+1 y obligaría a invalidar con cada nota guardada. Primero se corrige la consulta; la caché de catálogos queda para cuando haya varias réplicas de la API.
