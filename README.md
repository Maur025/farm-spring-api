# kerno_droid_api

API REST para registrar y gestionar las actividades de dispositivos que pertenecen a **farms**
(granjas de dispositivos): inventario (farms, dispositivos, chips), cuentas y personas, actividades
y grupos, parámetros/tablas maestras con importación Excel-CSV, reportes exportables a Excel/PDF y
autenticación basada en JWT.

## 📚 Documentación

La documentación completa está en la carpeta **[`docs/`](docs/README.md)**:

| Documento | Contenido |
|-----------|-----------|
| [docs/01 — Estado del proyecto](docs/01-estado-del-proyecto.md) | Arquitectura, módulos, dominio, flujos (con diagramas Mermaid) y estado actual. |
| [docs/02 — Tecnologías](docs/02-tecnologias.md) | Versiones exactas, propósito de cada tecnología en el proyecto y enlaces a documentación oficial. |
| [docs/03 — Cómo levantar el proyecto](docs/03-como-levantar-el-proyecto.md) | Prerrequisitos, bases de datos Docker, ejecución, verificación y troubleshooting. |
| [docs/04 — Variables de entorno](docs/04-variables-de-entorno.md) | Todas las variables: propósito, módulo y valores por defecto. |

## Arquitectura

Dos aplicaciones Spring Boot independientes que comparten secreto JWT:

- **`farm-service`** (puerto `7783`) — API operativa bajo `/api/farm/**`.
- **`farm-auth`** (puerto `7784`) — Autenticación OIDC/JWT (`/realms/farm-auth/**`).
- **`farm-bom`** — BOM/parent interno de ambos.
- Cada servicio usa su propia **PostgreSQL 12** (Docker en `compose/`); las migraciones las aplica
  **Liquibase** al arrancar.

```mermaid
flowchart LR
    FE["Frontend"] -->|"REST + Bearer JWT"| FS["farm-service :7783"]
    FE -->|"login / refresh"| FA["farm-auth :7784"]
    FS --> DB1[("farm_db :5532")]
    FA --> DB2[("farm_auth_db :5533")]
    FA -.->|"firma JWT"| FS
```

## Requisitos

- **Java 17** (en desarrollo: `17.0.8-zulu` — usar `.sdkmanrc` con SDKMAN)
- **Maven 3.8.6+** (o el wrapper incluido `./mvnw`, que usa 3.9.11)
- **Docker + Docker Compose** (solo para las bases de datos)
- **Acceso a Nexus Kernotec** (`registry.kernotec.com`) con `KERNOTEC_USERNAME`/`KERNOTEC_PASSWORD`
  vía [`settings.xml`](settings.xml) — sin él no se resuelven las dependencias internas.

## Puesta en marcha rápida

```bash
# 1. Bases de datos (una sola vez: red + volúmenes)
docker network create compose-net
(cd compose/database && docker compose up -d)
(cd compose/auth-database && docker compose up -d)

# 2. Configuración
cp local.env.example local.env   # revisar secretos/puertos (ver docs/04)

# 3. Cargar variables y ejecutar
set -a; source local.env; set +a
./mvnw -s settings.xml -pl farm-service spring-boot:run          # API operativa :7783
(cd farm-auth && ../mvnw -s settings.xml spring-boot:run)        # Auth :7784
```

> ⚠️ `farm-auth` **no** está en el `<modules>` del POM raíz: hay que construirlo/ejecutarlo desde
> su carpeta.

**Verificación:**

- Swagger farm-service: <http://localhost:7783/farm-service/swagger-ui.html>
- Swagger farm-auth: <http://localhost:7784/farm-auth/swagger-ui.html>
- Health: `http://localhost:7783/actuator/health`

Detalle paso a paso (incluye IDE, perfiles y troubleshooting): **[docs/03](docs/03-como-levantar-el-proyecto.md)**.

## Tests

```bash
./mvnw -s settings.xml test -Punit_tests          # unitarios
./mvnw -s settings.xml test -Pintegration_tests   # integración
```

## Build versionado

```bash
./build.sh 1.2.3   # mvn versions:set + clean install + versions:revert
```

## Estructura del repositorio

```
├── pom.xml                 # Agregador raíz (módulo: farm-service)
├── farm-bom/               # BOM/parent interno
├── farm-service/           # API operativa  (:7783)
├── farm-auth/              # Autenticación  (:7784)  ← fuera del build raíz
├── compose/                # Docker Compose de las 2 bases de datos
├── docs/                   # 📚 Documentación completa
├── local.env.example       # Plantilla de variables de entorno
├── settings.xml            # Mirror Maven → Nexus Kernotec
└── build.sh                # Build con versionado
```
