# 8. Validación de los escenarios de atributos de calidad

Escenarios del Sprint 1: [08-escenarios-atributos-calidad.md](../sprint-1/01-analisis-de-sistema/08-escenarios-atributos-calidad.md).

| Escenario | Atributo       | Herramienta                       | Meta                                     | Resultado                                         | Estado       |
| --------- | -------------- | --------------------------------- | ---------------------------------------- | ------------------------------------------------- | ------------ |
| EQ-01     | Seguridad      | Jest (`02-aislamiento`)           | 100 % de accesos cruzados rechazados     | 100 % rechazados (también carnets de otra institución); 0 cruces en 500 peticiones concurrentes; el intento queda en el registro con `user_id` | **Cumple** (tras corregir un defecto) |
| EQ-02     | Adaptabilidad  | Jest (`03-adaptabilidad`, `08-modulos`) | 0 cambios de código por tipo de institución | EBR, EBA e instituto con vocabulario, periodos y escala propios; dirección apaga pagos y la API lo rechaza en la petición siguiente | **Cumple** |
| EQ-03     | Rendimiento    | k6, rampa hasta 2 000 VUs         | p95 ≤ 500 ms y < 1 % de errores          | 0 % de errores; p95 ≤ 500 ms hasta **500 VUs** (antes 300); con 2 000 VUs, p95 = 9,7 s (antes 56 s) | **No cumple a 2 000 VUs** en el entorno local |
| EQ-04     | Disponibilidad | k6 + `docker stop` de LiveKit     | 0 errores en módulos críticos            | 0 errores en 8 680 peticiones; la API no se reinició | **Cumple** |

Entorno de todas las pruebas: una laptop (10 núcleos) con la API nativa y PostgreSQL 18 y Redis 8 en Docker Desktop (máquina virtual de **2 vCPU**, 8 GB). k6 corre en Docker (`grafana/k6`) en la misma máquina. Los resultados crudos están en `lt-edu-api/tests/load/results/`.

---

## EQ-01

**Seguridad: aislamiento entre instituciones**

| Prueba                                                    | Resultado esperado            | Resultado |
| --------------------------------------------------------- | ----------------------------- | --------- |
| Director de `demo-ebr` pide un estudiante de `demo-eba` por su id | 404 sin datos de B     | ✅ 404    |
| Secretaría de `demo-ebr` edita un estudiante de `demo-eba` | 404; el estudiante no cambia  | ✅ 404, sin cambios |
| Sesión de `demo-ebr` con el slug `demo-eba` en la URL     | Sigue trabajando sobre EBR    | ✅        |
| 500 peticiones concurrentes mezclando sesiones de EBR y EBA | 0 respuestas de la otra institución | ✅ 0 de 500 |

### Defecto encontrado y corregido

La primera versión de la pasarela REST **fallaba la última prueba**. Con peticiones concurrentes, usuarios de `demo-eba` recibían datos de `demo-ebr`, y al final el servidor cayó con `panic: id (21) <= evictCount (23)`.

- **Causa:** el adaptador de Fiber a `net/http` arma los encabezados como vistas sobre buffers que Fiber reutiliza en la petición siguiente. El cliente gRPC guarda esos valores en su tabla HPACK (compresión de encabezados de HTTP/2). Cuando el buffer se reutilizaba, una llamada podía salir con el `Authorization` de otra.
- **Corrección:** la pasarela copia la petición antes de usarla (`detach` en `inbound/rest/rest.go`).
- **Verificación:**

| Binario                 | Peticiones concurrentes | Respuestas de otra institución |
| ----------------------- | ----------------------: | -----------------------------: |
| Sin la corrección       | 1 000                   | varias, y el servidor se cayó  |
| Con la corrección       | 3 000                   | **0**                          |

El defecto solo existió en el código nuevo del Sprint 2 y nunca llegó a producción. `lt-edu-app` habla gRPC directo y no pasa por ese adaptador. La prueba concurrente quedó en la suite Jest como regresión.

---

## EQ-02

**Adaptabilidad: alta de un tipo de institución o un módulo**

| Prueba                                            | Resultado                                                     |
| ------------------------------------------------- | ------------------------------------------------------------- |
| Contexto de `demo-ebr` y `demo-eba`               | Tipos `ebr` y `eba`, cada uno con su nombre de periodo ("Año lectivo" en EBR) |
| Periodos de EBR                                   | Todos de la clase `school_year` del tipo                      |
| Escala de EBR                                     | `literal` (AD, A, B, C)                                       |
| Docente crea periodo / registra estudiante        | 403 `academic_read_only` / `people_read_only`                 |
| Tesorería abre notas                              | 403 `grades_forbidden`                                        |
| Docente abre notas                                | Solo sus cursos (`own_only`)                                  |
| Instituto                                         | Tipo `institute`, periodos `semester`, escala `vigesimal`     |

**Alta o baja de un módulo sin programar** (el estímulo del escenario del Sprint 1: "desactiva el módulo de pensiones"):

| Paso                                                     | Resultado                                         |
| -------------------------------------------------------- | ------------------------------------------------- |
| Tesorería consulta sus planes de pago                    | 200                                               |
| Dirección apaga **Pensiones y pagos** (`PUT /modules/payments`) | 200                                        |
| Tesorería consulta otra vez (siguiente petición)         | **403 `module_disabled`**; `/management` lo lista |
| Notas en EBR y pagos en el instituto                     | Siguen en 200: solo cambia esa institución         |
| Dirección lo vuelve a encender                           | Tesorería vuelve a 200                            |
| Auditoría                                                | "Desactivó / Activó el módulo Pensiones y pagos"  |
| Docente intenta apagarlo                                 | 403 `modules_read_only`                           |

**Medida: 0 cambios de código y 0 despliegues**; el cambio rige desde la petición siguiente y el panel quita el módulo del menú de todos los roles. Lo mismo vale para el aula virtual, los simulacros, el cumplimiento DRE y APAFA.

---

## EQ-03

**Rendimiento: rampa progresiva hasta 2 000 usuarios virtuales** (`tests/load/eq03-rendimiento.js`)

Mezcla por usuario virtual, con 1 a 3 s de pausa entre acciones:

| Acción                                   | Peso |
| ---------------------------------------- | ---: |
| Contexto del panel (CEBA)                | 35 % |
| Lista de asistencia de la sección (+ 30 % marca asistencia) | 20 % |
| Registro de notas del docente            | 20 % |
| Resumen de asistencia de dirección       | 15 % |
| Búsqueda de estudiantes                  | 10 % |

Rampa: 200 → 500 → 1 000 → 2 000 VUs y 2 min sostenidos en 2 000 (7,5 min en total).

### Resultados

| Corrida                                     | Pico VUs | Peticiones | req/s | Errores | p95 total | Umbrales |
| ------------------------------------------- | -------: | ---------: | ----: | ------: | --------: | -------- |
| 1 · Primera versión                         | 2 000    | 38 091     | 83    | 1,75 %  | 56,2 s    | ❌        |
| 2 · Filtro por docente en SQL + pool de 30  | 2 000    | 72 799     | 161   | **0 %** | 25,5 s    | ❌ p95    |
| 3 · + memo de sesión por petición           | 2 000    | 74 409     | 165   | **0 %** | 27,3 s    | ❌ p95    |
| 4 · + consulta agregada de tutoría (final)  | 2 000    | 100 321    | **222** | **0 %** | **9,7 s** | ❌ p95    |
| Capacidad con el código final               | **500**  | 33 595     | 148   | 0 %     | **268 ms** | ✅       |
| Capacidad                                   | **300**  | 20 560     | 91    | 0 %     | **112 ms** | ✅       |
| Capacidad                                   | 500      | 29 004     | 128   | 0 %     | 2,1 s     | ❌ p95    |

```mermaid
xychart-beta
    title "p95 (ms) según el pico de usuarios virtuales"
    x-axis ["300 (inicial)", "500 (inicial)", "500 (final)", "2000 (final)"]
    y-axis "p95 (ms)" 0 --> 28000
    bar [112, 2082, 268, 9666]
```

### Lectura

- **Errores:** las correcciones los bajaron de 1,75 % a **0 %** incluso con 2 000 VUs. El sistema se vuelve lento, pero no falla.
- **Rendimiento:** pasó de 83 a 222 req/s (×2,7) y el p95 a 2 000 VUs bajó de 56,2 s a 9,7 s.
- **Capacidad en este entorno:** con el código final cumple la meta con **500 VUs** (p95 268 ms, 0 % de errores). Antes de las correcciones se saturaba entre 300 y 500 VUs.
- **Cuello de botella:** CPU de PostgreSQL. La máquina virtual de Docker tiene 2 vCPU; PostgreSQL usó ~140 %, la API ~45 % y Redis 0,1 %. La mayor parte de las consultas viene del N+1 del avance de tutoría ([04 · hallazgo 4](04-base-de-datos-y-cache.md#hallazgo-4--n1-en-el-avance-de-tutoría-pendiente)).
- **Conclusión:** con la infraestructura de prueba actual, **EQ-03 no se cumple con 2 000 VUs**. Para cumplirlo:
  1. ~~Reemplazar el N+1 de tutoría por una consulta agregada~~ (hecho: registro de notas de 48 a 14 consultas).
  2. Repetir la prueba con PostgreSQL en un servidor dedicado (4 vCPU o más), no en la máquina virtual de Docker de una laptop. Con 2 vCPU el techo medido es ~220 req/s, y 2 000 VUs piden ~1 000 req/s.
  3. Para el despliegue (Sprint 3), medir con la API en 2 réplicas detrás del proxy de Dokploy.

---

## EQ-04

**Disponibilidad: falla de un componente no crítico** (`tests/load/eq04-disponibilidad.sh`)

1. Se levanta LiveKit (`docker compose up -d livekit`).
2. 100 VUs constantes durante 90 s sobre contexto, asistencia, notas y estudiantes.
3. A los 30 s se detiene LiveKit (`docker stop lt-edu-livekit`).
4. Al final se verifica el PID de la API y `GET /api/v1/health?db=true&redis=true`.

| Medida                                   | Meta     | Resultado                  |
| ---------------------------------------- | -------- | -------------------------- |
| Errores en módulos críticos              | 0        | **0 de 8 680**             |
| p95 de módulos críticos                  | ≤ 500 ms | 119,8 ms                   |
| La API se reinició                       | No       | No (mismo PID)             |
| Salud al terminar                        | ok       | `status: ok`, db y redis ok |

Los módulos críticos no dependen de LiveKit. La API solo firma el token de la sala y el video va directo del navegador a LiveKit. Si LiveKit cae, solo se cortan las clases en vivo. Por la misma razón, la API arranca aunque falten el correo (`mailer`), Google o el almacenamiento (`store.Ready()`), y apaga solo la función afectada.
