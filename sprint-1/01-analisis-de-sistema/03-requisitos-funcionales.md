# Requisitos funcionales

Se listan solo los requisitos necesarios para operar un periodo académico completo.

| ID   | Requisito funcional                                                                                                              |
| ---- | -------------------------------------------------------------------------------------------------------------------------------- |
| RF01 | El sistema debe permitir registrar instituciones con su tipo (EBR, EBA, EBE, CEPRE, Instituto) y activar o desactivar módulos.   |
| RF02 | El sistema debe mostrar solo los módulos activos de la institución y permitidos al rol, con los nombres de periodo de su tipo.  |
| RF03 | El sistema debe permitir iniciar y cerrar sesión (correo o Google), con verificación en dos pasos opcional, y cambiar de rol.    |
| RF04 | El sistema debe gestionar permisos por rol y por módulo, y registrar en auditoría los cambios sobre datos académicos y financieros. |
| RF05 | El sistema debe permitir configurar la estructura académica (niveles o ciclos, grados, secciones, cursos) y los periodos.        |
| RF06 | El sistema debe permitir registrar estudiantes, apoderados y docentes, y matricular, trasladar o retirar estudiantes.           |
| RF07 | El sistema debe permitir registrar la asistencia de estudiantes de forma manual o leyendo el QR del carnet.                      |
| RF08 | El sistema debe permitir registrar notas con la escala del tipo de institución y calcular promedios.                             |
| RF09 | El sistema debe permitir cerrar un periodo, bloqueando sus notas y asistencia, y generar las actas.                              |
| RF10 | El sistema debe ofrecer un aula virtual con recursos, tareas, foros y clases en vivo por video.                                  |
| RF11 | El sistema debe generar libretas, constancias y carnets en PDF con un QR de verificación pública.                                |
| RF12 | El sistema debe permitir publicar comunicados por institución, sección o rol, y notificar a cada usuario.                       |
| RF13 | El sistema debe permitir registrar cuotas, cobros y deudas de los estudiantes.                                                    |

---

## Relación entre historias de usuario y requisitos funcionales

| Historia de usuario                        | Requisitos funcionales |
| ------------------------------------------ | ---------------------- |
| HU01 Registrar institución por tipo        | RF01, RF02             |
| HU02 Sesión única y cambio de rol          | RF03, RF04             |
| HU03 Configurar estructura y periodos      | RF05                   |
| HU04 Matricular                            | RF06                   |
| HU05 Registrar asistencia                  | RF07                   |
| HU06 Registrar notas                       | RF08                   |
| HU07 Cerrar periodo                        | RF09, RF04             |
| HU08 Aula virtual y clases en vivo         | RF10                   |
| HU09 Documentos y carnets                  | RF11                   |
| HU10 Portal de estudiante y apoderado      | RF12, RF13             |
