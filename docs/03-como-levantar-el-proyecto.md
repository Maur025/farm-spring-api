# 03 — Cómo levantar el proyecto

Guía paso a paso para tener el proyecto corriendo en local. Sigue los apartados en orden.

---

## 1. Prerrequisitos

| Requisito | Versión mínima | Comprobar con | Notas |
|-----------|----------------|---------------|-------|
| JDK | 17 | `java -version` | Usa `.sdkmanrc` con SDKMAN (`sdk env`) para instalar `17.0.8-zulu`. |
| Maven | 3.8.6+ | `mvn -v` | O usar el wrapper incluido: `./mvnw` (descarga 3.9.11 sola). |
| Docker + Docker Compose | cualquier versión reciente | `docker compose version` | Solo para las bases de datos. |
| Acceso a Nexus Kernotec | — | — | **Necesario**: el parent `com.kernotec:core-boot-3` y las libs `core-*` se descargan de `https://registry.kernotec.com`. Pide credenciales al equipo. |
| IDE (opcional) | IntelliJ / VS Code / Eclipse | — | Con plugin **EnvFile** (IntelliJ) para cargar `local.env` automáticamente. |

> **SDKMAN (recomendado):** con `sdkman` instalado y `sdkman_auto_env` activo, entrar a la carpeta
> del proyecto y ejecutar `sdk env` instala Java 17.0.8-zulu y Maven 3.8.6 automáticamente.

### 1.1 Credenciales de Nexus (`settings.xml`)

El archivo `settings.xml` de la raíz redirige **todos** los repositorios (mirror `*`) al Nexus
privado de Kernotec y usa dos variables de entorno para autenticarse:

```bash
export KERNOTEC_USERNAME=tu-usuario
export KERNOTEC_PASSWORD=tu-password
```

Úsalo así en cada comando Maven:

```bash
./mvnw -s settings.xml <comando>
```

…o cópialo a tu `~/.m2/settings.xml` para no repetir `-s settings.xml`.

> ⚠️ Si no tienes acceso a Nexus, Maven no podrá resolver el parent `core-boot-3` y **no compilará**.

---

## 2. Levantar las bases de datos (Docker)

Hay dos proyectos compose independientes, cada uno con su `.env` (ya versionado):

| Proyecto | Carpeta | Contenedor | Puerto host → contenedor | Base de datos creada |
|----------|---------|-----------|--------------------------|----------------------|
| Base operativa | `compose/database` | `farm-db` | `5532 → 5432` | `farm_db` |
| Base de auth | `compose/auth-database` | `farm-auth-db` | `5533 → 5432` | `farm_auth_db` |

Ellos definen la imagen (`POSTGRESQL_IMAGE=debezium/postgres:12`) y la contraseña del superusuario
`postgres` (`POSTGRES_PASSWORD`). Los scripts `init-user-db.sh` crean al arrancar (una sola vez):
el usuario `dbusr`, la base de datos y la extensión **`uuid-ossp`**.

### Pasos

```bash
# 1. Crear la red externa que usan ambos compose (solo la primera vez)
docker network create compose-net

# 2. Base de datos operativa
cd compose/database
docker compose up -d

# 3. Base de datos de autenticación
cd ../auth-database
docker compose up -d

# 4. Verificar que ambas están corriendo
docker ps   # deben aparecer farm-db y farm-auth-db
```

```mermaid
sequenceDiagram
    actor Dev
    participant C1 as compose/database
    participant C2 as compose/auth-database
    participant DB1 as farm-db (:5532)
    participant DB2 as farm-auth-db (:5533)

    Dev->>C1: docker network create compose-net
    Dev->>C1: docker compose up -d
    C1->>DB1: imagen debezium/postgres:12<br/>+ init-user-db.sh
    DB1-->>Dev: usuario dbusr, BD farm_db, ext. uuid-ossp
    Dev->>C2: docker compose up -d
    C2->>DB2: imagen debezium/postgres:12<br/>+ init-user-db.sh
    DB2-->>Dev: usuario dbusr, BD farm_auth_db, ext. uuid-ossp
```

> **Pararlas:** `docker compose down` (en cada carpeta). Los datos persisten en el volumen.
> **Reiniciar desde cero:** `docker compose down -v` (borra los volúmenes).

---

## 3. Crear el archivo `local.env`

En la raíz del proyecto:

```bash
cp local.env.example local.env
```

Edítalo con tus valores reales (contraseñas, IPs, secreto JWT). Las **contraseñas de las apps ya
coinciden** con las que crea `init-user-db.sh` (`W4lFRuS0wosPePhL6Otr`), así que si no cambias nada
del compose funciona tal cual.

Puntos a revisar obligatoriamente:

| Variable | Qué poner |
|----------|-----------|
| `OAUTH2_JWT_SECRET` | Generar uno seguro: `openssl rand -base64 32` (mínimo 32 caracteres). **Debe ser idéntica en ambos servicios.** |
| `APP_SERVER_URL` / `APP_SERVER_URL_AUTH` | IP/puerto reales a los que llegará el cliente (afecta al `servers` de Swagger). |
| `APP_CORS_ALLOWED_ORIGINS` | Origen exacto de tu frontend (ej. `http://localhost:3000`). |
| `SERVER_SSL_*` | Solo si quieres simular HTTPS con keystore PKCS12. Opcional. |

El listado completo con el propósito de **cada** variable está en
[04 — Variables de entorno](04-variables-de-entorno.md).

### Cómo se carga `local.env`

Spring Boot **no** lee `.env` por sí solo. Opciones:

- **IntelliJ IDEA:** instalar el plugin [EnvFile](https://plugins.jetbrains.com/plugin/7522-envfile),
  marcar la run configuration → *EnvFile* → seleccionar `local.env`.
- **VS Code (Extension Pack for Java):** en `launch.json`, `"envFile": "${workspaceFolder}/local.env"`.
- **Terminal (cualquier IDE):**

  ```bash
  set -a; source local.env; set +a
  ```

---

## 4. Compilar

```bash
# Compila farm-service (el único módulo del build raíz)
./mvnw -s settings.xml clean install

# Compilar farm-auth (NO está en el build raíz → se compila desde su carpeta)
cd farm-auth
../mvnw -s settings.xml clean install
```

> ⚠️ **`farm-auth` no forma parte del `<modules>` del POM raíz.** Un `mvn clean install` en la
> raíz **no** lo construye. Hazlo siempre desde dentro de `farm-auth/`.

### Ejecutar los tests

```bash
# Todos los tests del módulo activo
./mvnw -s settings.xml test

# Solo tests unitarios (requiere los tags de core-boot-3)
./mvnw -s settings.xml test -Punit_tests

# Solo tests de integración
./mvnw -s settings.xml test -Pintegration_tests
```

---

## 5. Ejecutar las aplicaciones

### 5.1 `farm-service` — API operativa (puerto 7783)

```bash
# Opción A: desde la raíz
set -a; source local.env; set +a
./mvnw -s settings.xml -pl farm-service spring-boot:run

# Opción B: desde la carpeta del módulo
cd farm-service
set -a; source ../local.env; set +a
../mvnw -s settings.xml spring-boot:run   # o mvn si tienes Maven instalado
```

Clase principal: `com.kernotec.farm.FarmApplication` (ejecutable directamente desde el IDE).

### 5.2 `farm-auth` — autenticación (puerto 7784)

```bash
cd farm-auth
set -a; source ../local.env; set +a
../mvnw -s settings.xml spring-boot:run
```

Clase principal: `com.kernotec.farmauth.FarmAuthApplication`.

### Orden recomendado

```mermaid
flowchart LR
    A[1. Docker:<br/>bases de datos] --> B[2. local.env<br/>configurado]
    B --> C[3. Levantar<br/>farm-auth :7784]
    C --> D[4. Levantar<br/>farm-service :7783]
    D --> E[5. Verificar<br/>Swagger + health]

    style A fill:#e7f1ff,stroke:#0d6efd
    style E fill:#d4edda,stroke:#28a745
```

> `farm-service` no llama a `farm-auth` al arrancar (solo comparte el secreto JWT), así que el
> orden no es crítico, pero tener `farm-auth` arriba permite probar login de inmediato.

### Perfiles Spring (`dev` / `prod`)

La forma fiable de activar el perfil es la **variable de entorno** (ya presente en `local.env`):

```bash
SPRING_PROFILES_ACTIVE=dev   # o prod, en local.env / export
```

> **Nota técnica (particularidad conocida):** en los `application.yml` el valor es
> `spring.profiles.active: '@spring.profiles.active@'`, un placeholder Maven (la property
> `spring.profiles.active` sí está definida en los perfiles Maven `dev`/`prod` de los POM).
> Sin embargo **los POM no habilitan resource filtering**, así que el token no se sustituye y,
> si `SPRING_PROFILES_ACTIVE` no está definida, Spring queda con el literal `@spring.profiles.active@`.
> Por eso `local.env` siempre define `SPRING_PROFILES_ACTIVE=dev`.
> Los flags `-Pdev` / `-Pprod` de Maven solo cambian la property; sin filtrado no afectan al runtime.

No existen `application-dev.yml`/`application-prod.yml`: toda la diferencia entre entornos está en
las variables de entorno.

---

## 6. Verificar que todo funciona

| Comprobación | URL / comando | Esperado |
|--------------|---------------|----------|
| API operativa | `http://localhost:7783` | Responde (401/404 según endpoint) |
| Swagger UI (service) | <http://localhost:7783/farm-service/swagger-ui.html> | UI de Swagger con tags ACCOUNT, ACTIVITY, DEVICE... |
| OpenAPI JSON (service) | `http://localhost:7783/farm-service/v3/api-docs` | Documentación OpenAPI 3 |
| Actuator health (service) | `http://localhost:7783/actuator/health` | `{"status":"UP"}` |
| Swagger UI (auth) | <http://localhost:7784/farm-auth/swagger-ui.html> | UI de Swagger de auth |
| OIDC discovery | `http://localhost:7784/.well-known/openid-configuration` | Configuración JSON |
| Login (auth) | `POST http://localhost:7784/realms/farm-auth/protocol/openid-connect/token` | `access_token` JWT |
| BD operativa | `docker exec -it farm-db psql -U dbusr -d farm_db` | Prompt de psql |
| BD auth | `docker exec -it farm-auth-db psql -U dbusr -d farm_auth_db` | Prompt de psql |

**Flujo mínimo de prueba (auth → API):**

```bash
# 1. Login (necesita un usuario creado en farm_auth_db)
curl -X POST "http://localhost:7784/realms/farm-auth/protocol/openid-connect/token" \
  -d "grant_type=password" -d "username=admin" -d "password=tu-password"

# 2. Usar el token contra farm-service
curl -H "Authorization: Bearer <access_token>" \
  "http://localhost:7783/api/farm/activities?page=0&size=10"
```

---

## 7. Troubleshooting

| Síntoma | Causa probable | Solución |
|---------|----------------|----------|
| `Non-resolvable parent POM ... core-boot-3` | Sin acceso a Nexus o sin `KERNOTEC_USERNAME`/`KERNOTEC_PASSWORD` | Exportar las credenciales y usar `-s settings.xml`; verificar VPN/acceso a `registry.kernotec.com`. |
| `Connection refused localhost:5532/5533` | Bases de datos no levantadas | `docker compose up -d` en cada carpeta y `docker ps`. |
| `relation ... does not exist` o `extension uuid-ossp does not exist` | Liquibase no corrió / BD recién creada sin el init script | Verificar `init-user-db.sh` se ejecutó (primera puesta en marcha); recrear con `docker compose down -v && docker compose up -d`. |
| `password authentication failed for user "dbusr"` | Contraseña de `local.env` distinta a la del init script | Usar la de `init-user-db.sh` o recrear el contenedor con la contraseña nueva. |
| Puerto `7783`/`7784` ocupido | Otra instancia corriendo | `lsof -i :7783` y matar el proceso, o cambiar `SERVER_PORT_FARM`/`AUTH_SERVER_PORT`. |
| `HikariCP-... - Connection is not available` | BD caída o pool saturado | Levantar Docker, revisar `spring.datasource.hikari` en `application.yml`. |
| `JWT ... invalid signature` entre servicios | `OAUTH2_JWT_SECRET` distinta en cada proceso | Asegurar que **ambos** procesos cargan el mismo `local.env` con el mismo secreto. |
| 401 desde el frontend | CORS / token ausente | Revisar `APP_CORS_ALLOWED_ORIGINS` (debe coincidir exactamente con el origen del navegador) y el header `Authorization: Bearer`. |
| El login devuelve cookie pero el navegador no la guarda | `OAUTH2_JWT_REFRESH_TOKEN_SECURE=prod` en local | Usar `dev` en local (permite cookie insegura en HTTP). |
| `farm-auth` no compila desde la raíz | No está en `<modules>` | Compilar desde dentro de `farm-auth/`. |
| Aparece `@spring.profiles.active@` como perfil activo en los logs | El placeholder Maven del yml no se filtra (los POM no habilitan resource filtering) | Definir `SPRING_PROFILES_ACTIVE=dev` (ya viene en `local.env`) |

---

## 8. Comandos rápidos (cheat sheet)

```bash
# --- Primera vez ---
docker network create compose-net
(cd compose/database && docker compose up -d)
(cd compose/auth-database && docker compose up -d)
cp local.env.example local.env
export KERNOTEC_USERNAME=... KERNOTEC_PASSWORD=...

# --- Cada día ---
set -a; source local.env; set +a
./mvnw -s settings.xml -pl farm-service spring-boot:run        # terminal 1
(cd farm-auth && ../mvnw -s settings.xml spring-boot:run)      # terminal 2

# --- Tests / build ---
./mvnw -s settings.xml clean install
./mvnw -s settings.xml test -Punit_tests

# --- Script de build versionado ---
./build.sh 1.2.3
```
