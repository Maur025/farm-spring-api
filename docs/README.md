# Documentación — kerno_droid_api

Documentación completa del proyecto. Está pensada para que cualquier persona pueda entender
el proyecto y levantarlo sin necesidad de explicaciones previas.

## Índice

| Documento | Contenido |
|-----------|-----------|
| [01 — Estado del proyecto](01-estado-del-proyecto.md) | Qué es el proyecto, arquitectura, módulos, dominio, estado actual y flujos principales. |
| [02 — Tecnologías](02-tecnologias.md) | Tecnologías y versiones exactas, el propósito de cada una **en este proyecto** y enlace a la documentación oficial. |
| [03 — Cómo levantar el proyecto](03-como-levantar-el-proyecto.md) | Prerrequisitos, base de datos con Docker, ejecución paso a paso, verificación y solución de problemas. |
| [04 — Variables de entorno](04-variables-de-entorno.md) | Todas las variables de entorno: propósito, módulo al que afectan, valores por defecto y valores válidos. |

## Resumen en 30 segundos

- **Qué es:** API REST para registrar y gestionar la actividad de dispositivos pertenecientes a
  "farms" (granjas de dispositivos), con gestión de cuentas, personas, actividades, reportes y
  autenticación.
- **Stack principal:** Java 17 + Spring Boot 3.1.2 + PostgreSQL 12 + Maven multi-módulo.
- **Módulos:**
  - `farm-service` → API operativa principal (puerto `7783`).
  - `farm-auth` → Servicio de autenticación OIDC/JWT (puerto `7784`).
  - `farm-bom` → BOM compartido (padre de ambos).
- **Arranque rápido:** ver [03 — Cómo levantar el proyecto](03-como-levantar-el-proyecto.md).
