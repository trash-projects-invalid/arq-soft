# Escenarios de atributos de calidad

## EQ-01. Seguridad: aislamiento entre instituciones

| Elemento                | Descripción                                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Atributo de calidad** | AC01 – Seguridad y aislamiento multi-institución                                                                    |
| **Fuente**              | Usuario autenticado de la institución A                                                                             |
| **Estímulo**            | Intenta leer o modificar un estudiante, una nota o un documento de la institución B cambiando el identificador en la petición. |
| **Artefacto**           | API (`lt-edu-api`): servicios de Personas, Evaluación y Documentos                                                  |
| **Entorno**             | Operación normal                                                                                                    |
| **Respuesta**           | La API responde "no encontrado" sin datos de B y el intento queda en el registro de la API.                                    |
| **Medida**              | 100 % de los intentos de acceso cruzado rechazados; 0 registros de B en las respuestas.                            |
| **Verificación**        | Pruebas automatizadas de acceso cruzado con dos instituciones de prueba.                                           |

## EQ-02. Adaptabilidad: alta de un tipo de institución o un módulo

| Elemento                | Descripción                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| **Atributo de calidad** | AC02 – Adaptabilidad                                                                              |
| **Fuente**              | Superadmin                                                                                        |
| **Estímulo**            | Registra una academia (CEPRE) o desactiva el módulo de pensiones en un CEBA.                     |
| **Artefacto**           | Configuración de la institución y menú del panel                                                  |
| **Entorno**             | Módulos ya desplegados                                                                            |
| **Respuesta**           | El menú, los nombres de periodo y la escala cambian; las rutas del módulo desactivado se bloquean. |
| **Medida**              | 0 cambios de código y 0 despliegues; el cambio se ve en el siguiente ingreso del usuario.        |
| **Verificación**        | Cambiar el tipo o los módulos de una institución de prueba y revisar menú, textos y rutas.       |

## EQ-03. Rendimiento: consultas y registro en hora punta

| Elemento                | Descripción                                                                                                 |
| ----------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Atributo de calidad** | AC03 – Rendimiento                                                                                          |
| **Fuente**              | Estudiantes, apoderados y docentes                                                                          |
| **Estímulo**            | Consultan notas y asistencia o registran asistencia de una sección al mismo tiempo.                        |
| **Artefacto**           | `lt-edu-app` → `lt-edu-api` → PostgreSQL / Redis                                                            |
| **Entorno**             | Carga creciente hasta **2 000 usuarios concurrentes**                                                       |
| **Respuesta**           | Las peticiones se atienden sin errores ni bloqueos.                                                         |
| **Medida**              | p95 ≤ 500 ms y menos de 1 % de errores.                                                                     |
| **Verificación**        | Prueba de carga progresiva con k6 (y el comando `cmd/loadtest` de la API) registrando percentiles y errores. |

## EQ-04. Disponibilidad: falla de un componente no crítico

| Elemento                | Descripción                                                                                    |
| ----------------------- | ---------------------------------------------------------------------------------------------- |
| **Atributo de calidad** | AC04 – Disponibilidad                                                                          |
| **Fuente**              | Falla interna                                                                                  |
| **Estímulo**            | El servidor de video (LiveKit) o el de correo deja de responder.                               |
| **Artefacto**           | Adaptadores de salida de la API                                                                |
| **Entorno**             | Producción                                                                                     |
| **Respuesta**           | Inicio de sesión, asistencia y notas siguen funcionando; la función afectada muestra un aviso. |
| **Medida**              | 0 errores en los módulos críticos durante la falla; la API no se reinicia.                     |
| **Verificación**        | Detener el contenedor de LiveKit o el SMTP y ejecutar las pruebas de los módulos críticos.    |

## Resumen

| Código | Atributo       | Qué se comprueba                                                     |
| ------ | -------------- | -------------------------------------------------------------------- |
| EQ-01  | Seguridad      | Que ninguna institución acceda a datos de otra.                      |
| EQ-02  | Adaptabilidad  | Que los módulos se adapten al tipo de institución sin programar.     |
| EQ-03  | Rendimiento    | Que las operaciones frecuentes respondan a tiempo con 2 000 usuarios. |
| EQ-04  | Disponibilidad | Que los módulos críticos sigan operando si falla el video o el correo. |
