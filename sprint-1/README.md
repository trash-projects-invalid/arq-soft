# ListerCore Edu · Sprint 1: Análisis y arquitectura de software

Plataforma **SaaS de gestión educativa multi-institución** para colegios (EBR), CEBA (EBA), CEBE (EBE), academias pre-universitarias (CEPRE) e institutos. El primer cliente es el **CEBA Privado Virtual "Joseph Lister"**.

## Principio rector

**Una sola aplicación y una configuración por tipo de institución.** El tipo define qué módulos están activos, cómo se llaman los periodos y cómo se califica. Cada usuario ve solo lo que su rol le permite.

## Stack

| Capa              | Tecnología                                                   |
| ----------------- | ------------------------------------------------------------ |
| Frontend          | Next.js 16 (App Router) · React 19 · Tailwind 4 · _features_ |
| Backend           | Go (Fiber + gRPC) · **monolito modular hexagonal**           |
| Base de datos     | PostgreSQL 18 (`institution_id` en todas las tablas)         |
| Eventos en vivo   | Redis 8 (Redis Streams)                                      |
| Archivos          | Almacenamiento de objetos compatible con S3 (MinIO)          |
| Clases en vivo    | LiveKit (WebRTC)                                             |
| Despliegue        | Docker + Dokploy                                             |

## Plan de sprints

| Sprint       | Objetivo                                                                                              | Estado        |
| ------------ | ----------------------------------------------------------------------------------------------------- | ------------- |
| **Sprint 1** | Análisis del sistema y arquitectura: requisitos, atributos de calidad, estilo, diseño y arquitectura. | **Este sprint** |
| Sprint 2     | Implementación y validación: código según la arquitectura, API documentada, pruebas y escenarios.     | Pendiente     |
| Sprint 3     | Integración y despliegue: URL pública, diagramas C4 y procedimiento de despliegue.                    | Pendiente     |

## Documentación del Sprint 1

| #  | Sección                                                 | Contenido                                                                                                             |
| -- | ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| 01 | [Análisis del sistema](01-analisis-de-sistema/)         | Contexto, actores, historias de usuario, requisitos funcionales, 4 atributos de calidad, restricciones, drivers, decisiones y escenarios |
| 02 | [Arquitectura de software](02-arquitectura-software/)   | [Estilo arquitectónico](02-arquitectura-software/01-estilo-arquitectonico.md), [diseño arquitectónico](02-arquitectura-software/02-diseno-arquitectonico.md) y [arquitectura](02-arquitectura-software/03-arquitectura.md) |

### Orden de lectura

1. [`00-contexto-del-negocio.md`](01-analisis-de-sistema/00-contexto-del-negocio.md)
2. [`01-actores.md`](01-analisis-de-sistema/01-actores.md) → [`08-escenarios-atributos-calidad.md`](01-analisis-de-sistema/08-escenarios-atributos-calidad.md)
3. [`01-estilo-arquitectonico.md`](02-arquitectura-software/01-estilo-arquitectonico.md) → [`02-diseno-arquitectonico.md`](02-arquitectura-software/02-diseno-arquitectonico.md) → [`03-arquitectura.md`](02-arquitectura-software/03-arquitectura.md)

> Los diagramas están en **Mermaid** y se muestran directamente en GitHub.
