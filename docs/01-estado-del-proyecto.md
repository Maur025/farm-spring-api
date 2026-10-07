# 01 — Estado del proyecto

> **Rama activa:** `develop` · **Última actualización de este documento:** octubre 2026
> **Repositorio:** `git@github.com:Maur025/kerno_droid_api.git`

## 1. ¿Qué es este proyecto?

`kerno_droid_api` es un sistema backend (API REST) para **registrar y gestionar las actividades de
dispositivos que pertenecen a "farms"** (granjas de dispositivos). En términos funcionales, el
sistema administra:

- **Inventario:** farms y los dispositivos que las componen (IMEI, chips, asignaciones).
- **Cuentas y personas:** cuentas asociadas a dispositivos, personas, grupos de cuentas, amistades
  y peticiones de amistad.
- **Actividades:** actividades ejecutadas por dispositivos, agrupadas en grupos, conexiones entre
  dispositivos y membresías de grupo.
- **Parámetros (tablas maestras):** tipos de actividad, tipos de reacción, redes sociales, contextos
  y tipos de publicación, regiones, estados, operadores. Incluye **importación masiva de datos** vía
  archivos Excel/CSV.
- **Reportes:** tablero de indicadores y reportes de actividades con exportación a **Excel** y **PDF**.
- **Auditoría:** trazabilidad de cambios sobre entidades y usuarios.
- **Autenticación:** servicio independiente (`farm-auth`) que emite tokens JWT (flujo compatible con
  OpenID Connect) y gestiona usuarios, access tokens y refresh tokens.

## 2. Arquitectura general

El sistema son **dos aplicaciones Spring Boot independientes** (procesos separados, puertos
distintos) que comparten lógica interna y **se comunican mediante JWT firmados con el mismo
secreto**. Cada una tiene su propia base de datos PostgreSQL.

```mermaid
flowchart LR
    subgraph Clientes
        FE["Frontend<br/>(ej. localhost:3000)"]
        SW1["Swagger UI<br/>farm-service"]
        SW2["Swagger UI<br/>farm-auth"]
    end

    subgraph Backend["Backend (2 procesos JVM)"]
        FS["🌱 farm-service<br/>API operativa<br/>:7783"]
        FA["🔐 farm-auth<br/>Autenticación OIDC/JWT<br/>:7784"]
    end

    subgraph Datos["Bases de datos (Docker)"]
        DB1[(" PostgreSQL 12<br/>farm_db :5532")]
        DB2[(" PostgreSQL 12<br/>farm_auth_db :5533")]
    end

    FE -->|"API REST /api/farm/...<br/>Authorization: Bearer JWT"| FS
    FE -->|"Login, refresh, userinfo"| FA
    SW1 --> FS
    SW2 --> FA
    FS --> DB1
    FA --> DB2
    FA -->|"emite JWT (HMAC-SHA256)"| FS
    FS -.->|"valida JWT con el mismo secreto<br/>(no llama a farm-auth en cada request)"| FA

    style FS fill:#d4edda,stroke:#28a745
    style FA fill:#fff3cd,stroke:#ffc107
```

**Punto clave del diseño:** `farm-service` **no llama** a `farm-auth` para autorizar cada petición.
Ambos comparten la variable `OAUTH2_JWT_SECRET`; `farm-auth` firma los tokens y `farm-service` los
valida localmente con `NimbusJwtDecoder` (ver `JwtDecoderConfig`). Es un modelo de **resource server
con secreto compartido (HMAC)**, no de introspección remota.

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente (frontend / Swagger)
    participant A as farm-auth (:7784)
    participant S as farm-service (:7783)
    participant DA as DB farm_auth_db
    participant DS as DB farm_db

    Note over C,A: 1. Login
    C->>A: POST /realms/farm-auth/protocol/openid-connect/token<br/>grant_type=password + usuario/contraseña
    A->>DA: Valida usuario (BCrypt) y busca/crea tokens
    A-->>C: access_token (JWT) + refresh_token (cookie httpOnly)

    Note over C,S: 2. Uso de la API
    C->>S: GET /api/farm/activities (Authorization: Bearer <JWT>)
    S->>S: Valida firma/expiración con OAUTH2_JWT_SECRET
    S->>DS: Consulta datos (Liquibase + JPA/Hibernate)
    S-->>C: 200 OK con datos paginados

    Note over C,A: 3. Renovación
    C->>A: POST .../token grant_type=refresh_token
    A-->>C: Nuevo access_token

    Note over C,A: 4. Logout
    C->>A: POST .../logout
    A->>DA: Elimina tokens
    A-->>C: Limpia cookie refresh_token
```

## 3. Estructura del repositorio (módulos Maven)

Proyecto **multi-módulo Maven** con un BOM interno. Jerarquía de POMs:

```mermaid
flowchart TD
    ROOT["<b>pom.xml</b> (raíz)<br/>com.kernotec:farm:0.0.1-SNAPSHOT<br/>packaging: pom<br/>parent: com.kernotec:core-boot-3"]
    BOM["<b>farm-bom</b><br/>BOM interno (dependencyManagement)"]
    SVC["<b>farm-service</b><br/>API operativa · :7783<br/>527 fuentes · 14 tests"]
    AUTH["<b>farm-auth</b><br/>Autenticación · :7784<br/>42 fuentes · 1 test"]

    ROOT --> BOM
    BOM --> SVC
    BOM --> AUTH
    ROOT -. "<modules> solo incluye farm-service" .-> SVC

    style AUTH fill:#fff3cd,stroke:#ffc107
```

| Módulo | Rol | ¿Se compila con `mvn` en la raíz? |
|--------|-----|-----------------------------------|
| `pom.xml` (raíz) | Agregador + propiedades (Java 17) + `distributionManagement` hacia Nexus | — |
| `farm-bom` | POM padre de ambos servicios (`dependencyManagement`) | No (solo se resuelve como parent) |
| `farm-service` | API operativa | **Sí** (único módulo en `<modules>`) — 527 archivos fuente, 14 tests |
| `farm-auth` | Servicio de autenticación | **No** — hay que construirlo desde su carpeta (`cd farm-auth`) — 42 archivos fuente, 1 test |

> ⚠️ **Dato importante para quien construya el proyecto:** `farm-auth` **no** está en la lista
> `<modules>` del POM raíz. Un `mvn clean install` en la raíz **solo compila `farm-service`**.

### Dependencias internas (Biblioteca `com.kernotec:*`)

Ambos servicios consumen una librería privada de Kernotec publicada en su Nexus
(`registry.kernotec.com`), gestionada por el parent `com.kernotec:core-boot-3`:

| Artefacto | Propósito en este proyecto |
|-----------|----------------------------|
| `core-boot-3` / `core-bom` | Parent que fija versiones de Spring Boot, Lombok, MapStruct, plugins y perfiles de tests. |
| `core-jpa` | Utilidades JPA compartidas (paginación `PageableUtil`, entidades base con auditoría). |
| `core-rest` | DTOs de respuesta estandarizados (`PageResponse`, `SingleResponse`, `MessageResponse`). |
| `core-command` | Base del patrón **Command** que usa todo el código de negocio (`*Cmd`). |
| `core-security` | `WebSecurityConfig` con `oauth2ResourceServer().jwt()`, CORS y handlers de error 401/403. |
| `core-postgresql` | Dialecto/convenciones PostgreSQL para Hibernate. |
| `core-swagger` | Configuración base de OpenAPI (usado por `farm-auth`). |
| `core-test` | Base de tests (agrupaciones JUnit `UnitTests` / `IntegrationTests`). |

## 4. Código fuente: dominio y organización interna

`farm-service` sigue una organización **por capa dentro de cada paquete de dominio**
(`controller` → `command` → `mapper` → `dto` → `jpa/service` → `jpa/repository`):

```mermaid
flowchart LR
    subgraph "com.kernotec.farm"
        direction TB
        P1["<b>inventory</b><br/>Farm, Device, DeviceImei,<br/>Chip, AssignedChip"]
        P2["<b>account</b><br/>Account, Person, Friend,<br/>AccountGroup, Observation"]
        P3["<b>activity</b><br/>Activity, Group, Connection,<br/>GroupMembership, Follow..."]
        P4["<b>parametric</b><br/>ActivityType, ReactionType,<br/>SocialNetwork, Publishing*,<br/>Region, Operator + import Excel/CSV"]
        P5["<b>report</b><br/>ReportDashboard / Activity /<br/>Summary (Excel y PDF)"]
        P6["<b>audit</b><br/>Trazabilidad de usuarios"]
        P7["<b>config / swagger / util / common</b><br/>JWT decoder, OpenAPI, utilidades"]
    end

    P1 --> P2 --> P3
    P4 --> P3
    P5 -.lee datos de.- P1 & P2 & P3 & P4
    P6 -.audita.- P2
```

Patrones de código transversales:

- **Command (`*Cmd`):** toda la lógica de negocio vive en clases `...Cmd` invocadas desde los
  controllers (patrón impuesto por `core-command`). Ej.: `ProcessActivityCreateRequestCmd`.
- **Mappers MapStruct:** conversión entidad ↔ DTO, anotados con `@Mapper(componentModel = "spring")`.
- **Paginación:** `PageableUtil.of(page, size, sortBy, descending)` + `PageResponse<T>`.
- **Auditoría JPA:** entidades base `BaseAuditEntity` / `DataBaseAuditEntity` con `AuditorAware`.
- **i18n de errores:** mensajes en `messages.properties` (inglés) y `messages_es.properties` (español).

### Capas de una petición típica (farm-service)

```mermaid
flowchart LR
    CTRL["Controller<br/>(REST, @Tag/@Operation)"] --> CMD["Command *Cmd<br/>(lógica de negocio)"]
    CMD --> SVC["jpa/service"]
    SVC --> REPO["jpa/repository<br/>(Spring Data)"]
    REPO --> DB[("PostgreSQL")]
    SVC --> MAP["Mapper MapStruct"]
    MAP --> DTO["DTO de respuesta"]
    CTRL --> DTO
```

### Endpoints de `farm-service`

Todos los recursos cuelgan de **`/api/farm`** (`ApiSpecMain.ROOT_PATH`). Grupos visibles en
Swagger con tags:

| Tag Swagger | Recurso base |
|-------------|--------------|
| `ACCOUNT` | `/api/farm/accounts` |
| `PERSON` | `/api/farm/persons` |
| `FRIEND` | `/api/farm/friends` |
| `ACCOUNT GROUP` | `/api/farm/account-groups` |
| `ACTIVITY` | `/api/farm/activities` |
| `GROUP` | `/api/farm/groups` |
| `CONNECTION` | `/api/farm/connections` |
| `GROUP MEMBERSHIP` | `/api/farm/group-memberships` |
| `DEVICE` | `/api/farm/devices` |
| `FARM` | `/api/farm/farms` |
| `SOCIAL NETWORK` | `/api/farm/social-networks` |
| `PUBLISHING CONTEXT` | `/api/farm/publishing-contexts` |
| `PUBLISHING TYPE` | `/api/farm/publishing-types` |
| `ACTIVITY TYPE` | `/api/farm/activity-types` |
| `REACTION TYPE` | `/api/farm/reaction-types` |
| `REGION` | `/api/farm/regions` |
| `DATA IMPORT` | `/api/farm/data-imports` (import Excel/CSV multipart) |
| `REPORT` | `/api/farm/reports` (dashboard, actividades, resumen, export Excel/PDF) |

Operaciones CRUD estándar por recurso: `GET` (paginado y con filtros), `GET /{id}`, `POST`, `PUT`,
`DELETE`. ~117 mappings HTTP en total.

### Endpoints de `farm-auth`

| Recurso | Ruta | Descripción |
|---------|------|-------------|
| OIDC Discovery | `/.well-known/openid-configuration` | Configuración estándar del proveedor. |
| Token | `POST /realms/farm-auth/protocol/openid-connect/token` | `grant_type=password` (login) o `grant_type=refresh_token`. Devuelve `access_token` y setea `refresh_token` como **cookie httpOnly**. |
| UserInfo | `GET /realms/farm-auth/protocol/openid-connect/userinfo` | Datos del usuario del token. |
| Logout | `POST /realms/farm-auth/protocol/openid-connect/logout` | Elimina tokens y limpia la cookie. |
| Users | `GET|POST /realms/farm-auth/users` | Alta y consulta de usuarios. |

Entidades de `farm-auth`: `users`, `tokens`, `auth_keys` (3 tablas, 4 changelogs Liquibase).

## 5. Persistencia y migraciones

- **PostgreSQL 12** (imagen Docker `debezium/postgres:12`).
- **Liquibase** arranca con la aplicación (`spring.liquibase.enabled: true`) y aplica automáticamente
  los changelogs: esquema `public`, extensión **`uuid-ossp`** requerida (la crea el script
  `init-user-db.sh` del contenedor).
- `spring.jpa.hibernate.ddl-auto: validate` → **Hibernate solo valida**, nunca crea tablas. Si
  Liquibase no corre, la app falla al iniciar.
- Historial de migraciones:
  - `farm-service`: **35 changelogs** (101–135, desde 2025/08 hasta 2026/02), ~74 tablas.
  - `farm-auth`: **4 changelogs** (100–103), 3 tablas (`users`, `tokens`, `auth_keys`).

## 6. Seguridad

```mermaid
flowchart TD
    subgraph farm-auth["farm-auth (emisor)"]
        LOGIN["POST .../token<br/>grant_type=password"] --> BC["Valida contraseña<br/>BCryptPasswordEncoder"]
        BC --> SIGN["Firma JWT con<br/>OAUTH2_JWT_SECRET<br/>(HmacSHA256)"]
        SIGN --> COOKIE["access_token → respuesta<br/>refresh_token → cookie httpOnly<br/>secure/SameSite según<br/>OAUTH2_JWT_REFRESH_TOKEN_SECURE"]
    end

    subgraph farm-service["farm-service (receptor)"]
        REQ["Request con<br/>Authorization: Bearer"] --> DEC["NimbusJwtDecoder<br/>(mismo secreto)"]
        DEC -->|"válido"| BIZ["Lógica de negocio"]
        DEC -->|"inválido/expirado"| E401["401 / 403"]
    end

    SIGN -.->|"OAUTH2_JWT_SECRET idéntico<br/>en ambos servicios"| DEC

    style SIGN fill:#d4edda,stroke:#28a745
    style DEC fill:#d4edda,stroke:#28a745
```

- `farm-service` usa **resource server** (`oauth2ResourceServer().jwt()`) configurado en
  `WebSecurityConfig` (librería `core-security`): rutas públicas → `/swagger-ui/**`,
  `/v3/api-docs/**`, `/actuator/**`; el resto requiere JWT válido.
- `farm-auth` tiene `permitAll()` en todo (la autenticación la hace él mismo dentro de sus
  endpoints) y configura **CORS** con `APP_CORS_ALLOWED_ORIGINS` (GET/POST/PUT/DELETE/OPTIONS,
  `allowCredentials: true`).
- Reclamaciones del JWT: `exp`, `iat`, `iss` (URL pública), `aud` (`OAUTH2_JWT_AUDIENCE`), `name`,
  `realmAccess`.

## 7. Estado actual del proyecto

| Aspecto | Estado |
|---------|--------|
| Rama | `develop` (activa; flujo de trabajo con PRs a GitHub, ej. `fix-csv-import`, `update-replace-account`). |
| Build | ✅ Compila (parent `core-boot-3:develop` disponible en Nexus/local `.m2`). |
| Tests | ⚠️ **Cobertura baja**: 14 tests en `farm-service` (mappers, algunos comandos, `LinkUtil`) y 1 (`FarmAuthApplicationTests`) en `farm-auth`. Sin tests de integración significativos. |
| Perfiles Spring | `dev` y `prod`. No hay `application-dev/prod.yml`; toda la configuración es por variables de entorno. El perfil efectivo se fija con `SPRING_PROFILES_ACTIVE` (ver [03](03-como-levantar-el-proyecto.md#perfiles-spring-dev--prod)). |
| Documentación API | ✅ OpenAPI/springdoc 2.2.0 con `@Operation`/`@Tag` en los controllers; Swagger UI habilitado en ambos servicios. |
| Observabilidad | ✅ Spring Boot Actuator con **todos** los endpoints expuestos (`management.endpoints.web.exposure.include: "*"`) + dependencia `logstash-logback-encoder` presente para logs JSON (sin `logback-spring.xml` propio: requiere declarar el encoder para activarlo). |
| i18n | ✅ Mensajes de error en `messages.properties` / `messages_es.properties`. |
| Despliegue | `build.sh` (versiona con `mvn versions:set`, `clean install`, `revert`) y `distributionManagement` hacia Nexus (`maven-snapshots` / `maven-releases`). **No hay Dockerfile, ni CI/CD configurado en el repo** (no existe carpeta `.github/`). |
| Inconsistencias detectadas | El `README.md` histórico tenía versiones/puertos desactualizados (corregido en la [nueva versión](../README.md)); `local.env.example` usa puertos `5532/5533` (los reales del compose) mientras los `application.yml` documentan `54323` como default. Ver [04 — Variables de entorno](04-variables-de-entorno.md). |

## 8. Roadmap / trabajo pendiente evidente

- Incrementar cobertura de tests (especialmente `farm-auth` y flujos de importación CSV/Excel).
- `farm-auth` no participa del build raíz: evaluar añadirlo a `<modules>` o documentar CI.
- Exponer actuator restringido en producción (hoy `include: "*"` es genérico).
- No hay pipeline CI/CD ni contenedores de aplicación (solo compose de bases de datos).
