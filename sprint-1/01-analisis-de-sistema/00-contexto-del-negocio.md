# Contexto del negocio

## 1. Qué es ListerCore Edu

ListerCore Edu es una plataforma **SaaS multi-institución**: una sola instalación atiende a muchas instituciones educativas y cada una ve únicamente su propia información. La institución es el _tenant_; todos los datos llevan su `institution_id`.

El primer cliente es el **CEBA Privado Virtual "Joseph Lister"**, que atiende a estudiantes jóvenes y adultos en forma presencial, semipresencial y a distancia. Por eso el aula virtual y las clases en vivo son parte del núcleo desde el inicio.

## 2. Tipos de institución

El tipo de institución define la estructura académica, el nombre de los periodos, la escala de calificación y los módulos activos. Nada se programa por cliente.

| Tipo                       | Estructura académica                           | Periodos                  | Calificación                    |
| -------------------------- | ---------------------------------------------- | ------------------------- | ------------------------------- |
| **Colegio (EBR)**          | Nivel → Grado → Sección                        | Bimestres o trimestres    | Literal por competencias (AD, A, B, C) |
| **CEBA (EBA)**             | Ciclo (Inicial, Intermedio, Avanzado) → Grado → Sección | Periodo promocional / semestres | Literal por competencias |
| **CEBE (EBE)**             | Nivel (PRITE, Inicial, Primaria) → Aula        | Bimestres o trimestres    | Informe cualitativo             |
| **CEPRE / Academia**       | Ciclo → Área (A, B, C, D) → Aula               | Ciclos por semanas        | Puntaje de simulacros y ranking |
| **Instituto (IEST/CETPRO)**| Programa → Semestre → Unidad didáctica         | Semestres (I a VI)        | Vigesimal (0 a 20)              |

## 3. Módulos del alcance

Se documentan solo los módulos necesarios para operar un periodo académico completo.

| Módulo                     | Qué cubre                                                         |
| -------------------------- | ----------------------------------------------------------------- |
| Identidad y acceso         | Cuentas, inicio de sesión, verificación en dos pasos, roles      |
| Institución                | Datos, tipo, módulos activos, sedes                               |
| Estructura académica       | Niveles/ciclos, grados, secciones, cursos, periodos               |
| Personas y matrícula       | Estudiantes, apoderados, docentes; matrícula, traslado y retiro   |
| Asistencia                 | Registro manual o con el QR del carnet                            |
| Evaluación y cierre        | Notas según la escala del tipo, cierre de periodo, actas          |
| Aula virtual               | Recursos, tareas, foros y clases en vivo                          |
| Documentos                 | Libretas, constancias y carnets en PDF con QR de verificación    |
| Comunicación               | Comunicados y notificaciones por rol                              |
| Pensiones y pagos          | Cuotas, cobros y deudas                                           |

## 4. Reglas de negocio

1. **Ninguna regla depende del nombre de la institución**; todo depende de su tipo y de sus módulos activos.
2. **Los nombres son configurables**: "Bimestre", "Semestre" o "Ciclo" se muestran según el tipo; internamente siempre es `periodo`.
3. **Cerrar un periodo bloquea sus notas y asistencia**; reabrirlo queda en auditoría.
4. **Nada académico ni financiero se borra**: retiros, traslados y anulaciones son cambios de estado.
5. **Un módulo inactivo desaparece para todos los roles** de esa institución.

## 5. Glosario

| Sigla       | Significado                                                |
| ----------- | ---------------------------------------------------------- |
| EBR / EBA / EBE | Educación Básica Regular / Alternativa / Especial      |
| CEBA        | Centro de Educación Básica Alternativa                     |
| CEPRE       | Centro pre-universitario                                   |
| SaaS        | Software como servicio                                     |
| Tenant      | Institución cliente, con sus datos aislados                |
| gRPC        | Protocolo de llamadas remotas con contratos Protobuf       |
