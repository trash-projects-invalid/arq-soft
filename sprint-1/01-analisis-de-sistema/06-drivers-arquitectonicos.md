# Drivers arquitectónicos

| ID   | Driver arquitectónico                                                         | Origen                          | ¿Por qué influye en la arquitectura?                                                                                |
| ---- | ----------------------------------------------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| DA01 | Los datos de cada institución deben estar aislados en la misma base de datos. | AC01 – Seguridad; RC08          | Define cómo se identifica la institución en cada petición y cómo se filtra cada consulta por `institution_id`.     |
| DA02 | Los módulos deben adaptarse al tipo de institución sin programar.             | AC02 – Adaptabilidad            | Obliga a separar el motor genérico de la configuración por tipo (módulos, nombres, escala) y a que el frontend la lea. |
| DA03 | Las operaciones frecuentes deben responder rápido en picos de uso.            | AC03 – Rendimiento              | Lleva a llamadas internas eficientes (gRPC), índices por institución y paginación en todas las listas.                      |
| DA04 | La falla de un componente no crítico no debe detener los módulos críticos.    | AC04 – Disponibilidad           | Lleva a aislar las integraciones (video, correo, archivos) detrás de adaptadores que fallan sin tumbar la API.    |
| DA05 | El equipo es pequeño y la operación debe ser simple.                          | RC12 – Equipo reducido; RC06    | Favorece un solo backend desplegable frente a muchos servicios distribuidos.                                        |
| DA06 | El stack está definido: Next.js, Go, gRPC, PostgreSQL y Redis.                | RC02 – RC05                     | Limita las alternativas tecnológicas de cada contenedor.                                                            |
