# Restricciones

## Restricciones técnicas

| ID   | Restricción              | Descripción                                                                                     |
| ---- | ------------------------ | ----------------------------------------------------------------------------------------------- |
| RC01 | **Aplicación web**       | Se usa desde el navegador, en computadora y celular.                                            |
| RC02 | **Frontend en Next.js**  | Next.js (App Router) con TypeScript, organizado por _features_, sin carpeta `src/`.            |
| RC03 | **Backend en Go**        | La lógica de negocio se implementa en Go con arquitectura hexagonal.                            |
| RC04 | **Contratos Protobuf**   | Las operaciones de negocio se exponen por gRPC con contratos `.proto` (paquetes `ltedu.*`).     |
| RC05 | **PostgreSQL y Redis**   | PostgreSQL para los datos transaccionales y Redis para sesiones, caché y límites de peticiones. |
| RC06 | **Contenedores**         | Todo se empaqueta en imágenes Docker y se despliega con Dokploy.                                |
| RC07 | **Control de versiones** | El código se gestiona con Git.                                                                  |

## Restricciones de negocio y normativas

| ID   | Restricción                        | Descripción                                                                  |
| ---- | ---------------------------------- | ---------------------------------------------------------------------------- |
| RC08 | **Multi-institución**              | Una sola plataforma atiende a todas las instituciones; cada una ve sus datos. |
| RC09 | **Protección de datos personales** | El tratamiento de datos, en especial de menores, cumple la Ley 29733.        |
| RC10 | **Normativa MINEDU**               | Escalas de calificación y estructura académica según la modalidad (EBR, EBA, EBE). |
| RC11 | **Localización**                   | Español (es-PE), zona horaria America/Lima y moneda PEN.                     |
| RC12 | **Equipo reducido**                | Un equipo pequeño desarrolla y opera la plataforma; la operación debe ser simple. |
