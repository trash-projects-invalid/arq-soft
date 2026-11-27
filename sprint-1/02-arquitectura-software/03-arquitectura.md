# Arquitectura del sistema

## 1. Diagrama de arquitectura

```mermaid
flowchart TD

subgraph ACTORES["ACTORES"]
    Gestion["Superadmin · Director<br/>Coordinador · Secretaría · Tesorería"]
    Docente["Docente · Tutor"]
    Portal["Estudiante · Apoderado"]
    Verificador["Verificador externo"]
end

subgraph PRESENTACION["PRESENTACIÓN · BFF"]
    Web["lt-edu-app<br/>Next.js 16<br/>features · server actions"]
end

subgraph NEGOCIO["NEGOCIO · lt-edu-api (Go, hexagonal)"]
    Entrada["Adaptadores de entrada<br/>gRPC · REST · WebSocket"]
    Nucleo["Núcleo<br/>servicios · dominio · puertos"]
    Salida["Adaptadores de salida<br/>postgres · redis · objectstore<br/>mailer · pdf · google"]
    Entrada --> Nucleo --> Salida
end

subgraph DATOS["DATOS"]
    BD["PostgreSQL<br/>institution_id"]
    Redis["Redis<br/>eventos en vivo"]
    Objetos["MinIO<br/>PDF · adjuntos"]
end

subgraph EXTERNOS["SERVICIOS EXTERNOS"]
    LiveKit["LiveKit<br/>video"]
    SMTP["Correo SMTP"]
    Google["Google OAuth"]
    Turnstile["Turnstile"]
end

ACTORES -->|HTTPS| Web
Web -->|gRPC| Entrada
Web -->|REST| Entrada
Salida --> BD
Salida --> Redis
Salida --> Objetos
Salida --> SMTP
Salida --> Google
Salida --> Turnstile
Nucleo -. token de sala .-> LiveKit
Docente -. WebRTC .-> LiveKit
Portal -. WebRTC .-> LiveKit

style ACTORES fill:#222,stroke:#fff,stroke-width:2px,color:#fff
style PRESENTACION fill:#222,stroke:#fff,stroke-width:2px,color:#fff
style NEGOCIO fill:#222,stroke:#fff,stroke-width:2px,color:#fff
style DATOS fill:#222,stroke:#fff,stroke-width:2px,color:#fff
style EXTERNOS fill:#222,stroke:#fff,stroke-width:2px,color:#fff
```

## 2. Descripción

- **Presentación (BFF):** `lt-edu-app` sirve el sitio público, la demo y el panel. El navegador nunca llama a la API: las _server actions_ de Next.js leen el token de la cookie `httpOnly` y llaman a `lt-edu-api` por gRPC (o REST para autenticación y archivos).
- **Negocio:** `lt-edu-api` es un solo binario Go con arquitectura hexagonal. Los adaptadores de entrada validan el token, resuelven la institución de la sesión y aplican límites de peticiones; el núcleo ejecuta las reglas del módulo; los adaptadores de salida hablan con la infraestructura.
- **Datos:** PostgreSQL con `institution_id` en todas las tablas de negocio; las sesiones viven en PostgreSQL (`iam.sessions`, con el token guardado como hash); Redis transporta los eventos en vivo (Redis Streams) hacia las páginas abiertas; MinIO para los PDF y adjuntos.
- **Servicios externos:** LiveKit para el video de las clases en vivo (el navegador se conecta directo por WebRTC con un token que emite la API), SMTP para códigos y avisos, Google para el inicio de sesión y Turnstile para los formularios públicos.

## 3. Flujo principal: registrar asistencia con el QR del carnet

```mermaid
sequenceDiagram
    autonumber
    participant D as Docente (navegador)
    participant W as lt-edu-app (BFF)
    participant A as lt-edu-api
    participant P as PostgreSQL

    D->>W: Escanea el QR del carnet
    W->>A: gRPC AttendanceService.Scan + token
    A->>P: Validar sesión (hash del token)
    P-->>A: usuario, rol, institution_id
    A->>A: ¿Módulo activo? ¿Rol con permiso? ¿Periodo abierto?
    A->>P: INSERT asistencia (institution_id de la sesión)
    P-->>A: OK
    A-->>W: Registro de asistencia
    W-->>D: "Presente" en la lista de la sección
```

## 4. Cómo responde la arquitectura a los atributos de calidad

| Atributo                | Decisiones que lo cubren                                                                                         | Escenario |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------- | --------- |
| AC01 – Seguridad        | API sin dominio público (BFF), cookie `httpOnly`, `institution_id` desde la sesión, filtro en cada repositorio, límites de peticiones. | EQ-01 |
| AC02 – Adaptabilidad    | Configuración por tipo de institución; menú = módulos activos ∩ permisos; nombres de periodo y escala por tipo. | EQ-02     |
| AC03 – Rendimiento      | gRPC binario, pool de conexiones a PostgreSQL, paginación en la API, índices por `institution_id`.              | EQ-03     |
| AC04 – Disponibilidad   | Proveedores detrás de adaptadores que devuelven errores de dominio; contenedores con reinicio automático y _healthchecks_. | EQ-04 |

## 5. Despliegue

```mermaid
flowchart LR
    I["Internet"] -->|HTTPS<br/>demo.listercore.es| T["Proxy de Dokploy"]
    T --> APP["contenedor<br/>lt-edu-app"]
    subgraph NET["Red interna Docker · lt-edu-net"]
        APP --> API["contenedor<br/>lt-edu-api"]
        API --> DB[("postgres")]
        API --> RD[("redis")]
        API --> MO[("minio")]
        API --> LK["livekit"]
    end
```

Solo `lt-edu-app` tiene dominio; `lt-edu-api` y los servicios de datos se alcanzan únicamente por la red interna. El despliegue y su procedimiento se detallan en el Sprint 3.
