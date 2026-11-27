# Estilo arquitectónico

Se utiliza el estilo **monolito modular**, en una organización **cliente-servidor por capas** con un **BFF** (_Backend for Frontend_).

| Elemento                    | Descripción aplicada a ListerCore Edu                                                                                                                                |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Estilo principal            | **Monolito modular**: un solo backend Go (`lt-edu-api`) que se despliega como un binario, dividido en módulos de negocio (académico, matrícula, asistencia, evaluación, aula virtual, documentos, finanzas…). |
| Estilo complementario       | **Cliente-servidor en capas**: navegador → BFF Next.js (`lt-edu-app`) → API → datos. Cada capa solo habla con la siguiente.                                         |
| Punto de entrada            | **BFF Next.js**: el único componente con dominio público. Sus _server actions_ llaman a la API por gRPC; la API vive en la red interna de Docker.                    |
| Separación de módulos       | Por carpeta y por puerto (interfaz), no por red: cada módulo tiene su servicio, su puerto de repositorio y su contrato `.proto`.                                    |
| ¿Por qué no microservicios? | Hay un solo cliente en producción y un equipo pequeño. Los microservicios agregarían red, mensajería, consistencia eventual y despliegues múltiples sin un beneficio real hoy. |
| Costo asumido               | Todo escala junto y una falla grave del binario afecta a todos los módulos. Se mitiga con réplicas del contenedor, límites de peticiones y adaptadores aislados.     |
| Evolución prevista          | Como los módulos ya están separados por puertos, uno con carga propia (por ejemplo, generación de PDF o clases en vivo) puede extraerse a un servicio sin reescribir el negocio. |

## Vista general

```mermaid
flowchart LR
    U["Usuarios<br/>(navegador)"] -->|HTTPS| WEB["lt-edu-app<br/>Next.js · BFF"]
    WEB -->|gRPC| API
    WEB -->|REST: auth · archivos| API

    subgraph API["lt-edu-api · monolito modular Go"]
        direction TB
        M1["Identidad"]
        M2["Institución"]
        M3["Académico"]
        M4["Personas y matrícula"]
        M5["Asistencia"]
        M6["Evaluación y cierre"]
        M7["Aula virtual"]
        M8["Documentos"]
        M9["Comunicación"]
        M10["Finanzas"]
    end

    API --> DB[("PostgreSQL")]
    API --> R[("Redis")]
    API --> OS[("MinIO<br/>archivos")]
    U -.->|WebRTC| LK["LiveKit"]
    API --> LK
```

## Tipos de comunicación

| Comunicación               | Mecanismo                     | Cuándo se usa                                       |
| -------------------------- | ----------------------------- | --------------------------------------------------- |
| Navegador → `lt-edu-app`   | HTTPS                         | Siempre                                             |
| `lt-edu-app` → `lt-edu-api` | **gRPC** (Protobuf)          | Toda operación de negocio                           |
| `lt-edu-app` → `lt-edu-api` | REST / JSON                  | Autenticación, subida y descarga de archivos, salud |
| Navegador → `lt-edu-api`   | WebSocket (por el proxy de Next.js) | Eventos en vivo del aula                     |
| Navegador → LiveKit        | WebRTC                        | Video de las clases en vivo                         |
| Módulo → módulo            | Llamada a función (en proceso) | Siempre: no hay red entre módulos                  |
