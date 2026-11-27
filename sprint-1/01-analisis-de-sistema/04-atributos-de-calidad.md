# Atributos de calidad

Se priorizan **4 atributos**, los que más condicionan la arquitectura de una plataforma SaaS educativa multi-institución.

| ID   | Atributo de calidad                         | Escenario de calidad                                                                                                                                                  |
| ---- | ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AC01 | **Seguridad y aislamiento multi-institución** | Ninguna institución puede ver ni modificar datos de otra, aunque compartan la misma aplicación y base de datos. Los datos de menores se protegen según la Ley 29733. |
| AC02 | **Adaptabilidad (configurabilidad)**         | Atender un tipo nuevo de institución o activar/desactivar un módulo se hace por configuración, sin cambiar código ni volver a desplegar.                             |
| AC03 | **Rendimiento**                              | Las operaciones frecuentes (ver notas, registrar asistencia y notas) responden rápido aun con muchos usuarios simultáneos, como en la matrícula o el cierre de periodo. |
| AC04 | **Disponibilidad**                           | La plataforma sigue atendiendo los módulos críticos (acceso, asistencia, notas) aunque falle un componente no crítico, como las clases en vivo o el correo.         |

> Se descartan para este alcance la escalabilidad horizontal por servicio y la interoperabilidad con sistemas estatales: con un solo cliente en producción no justifican el costo de una arquitectura distribuida (ver [estilo arquitectónico](../02-arquitectura-software/01-estilo-arquitectonico.md)).
