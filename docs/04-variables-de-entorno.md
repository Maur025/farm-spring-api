# 04 — Variables de entorno

Todas las variables que consume el proyecto, con su propósito, el módulo al que afectan, el valor
por defecto **real** (tal como está en los `application.yml`) y valores válidos.

**Referencias de código:**
`farm-service/src/main/resources/application.yml`,
`farm-auth/src/main/resources/application.yml`,
`local.env.example`, `settings.xml`, `compose/*/.env`.

> 📖 Para cómo cargarlas ver [03 — Cómo levantar el proyecto](03-como-levantar-el-proyecto.md#3-crear-el-archivo-localenv).
> **Convención:** todas mayúsculas con guiones bajos; Spring Boot las mapea por *relaxed binding*.

---

## 1. Resumen por grupo

```mermaid
flowchart LR
    subgraph G1["☕ Runtime / app"]
        A1["SERVER_PORT_FARM, AUTH_SERVER_PORT<br/>SPRING_PROFILES_ACTIVE, LOGGING_LEVEL<br/>APP_TITLE/DESCRIPTION/VERSION/SERVER_*"]
    end
    subgraph G2["🗄️ Base de datos (service)"]
        B1["DB_HOST, DB_PORT, DB_NAME<br/>DB_USERNAME, DB_PASSWORD, DB_SCHEMA"]
    end
    subgraph G3["🗄️ Base de datos (auth)"]
        C1["DB_HOST_AUTH, DB_PORT_AUTH, DB_NAME_AUTH<br/>DB_USERNAME_AUTH, DB_PASSWORD_AUTH"]
    end
    subgraph G4["🔐 Seguridad / JWT"]
        D1["OAUTH2_JWT_* (7 vars)<br/>APP_CORS_ALLOWED_ORIGINS<br/>APP_OAUTH2_REALM, APP_SERVER_URL_AUTH"]
    end
    subgraph G5["🔧 Infraestructura"]
        E1["KERNOTEC_USERNAME/PASSWORD (Nexus)<br/>POSTGRESQL_IMAGE, POSTGRES_PASSWORD (Docker)<br/>SERVER_SSL_* (HTTPS local)"]
    end

    G1 --> G2 --> G3 --> G4 --> G5
```

---

## 2. Servidor y aplicación general

| Variable | Módulo | Propósito | Defecto | Válidos |
|----------|--------|-----------|---------|---------|
| `SERVER_PORT_FARM` | farm-service | Puerto HTTP donde escucha la API operativa. | `7783` | Cualquier puerto libre |
| `AUTH_SERVER_PORT` | farm-auth | Puerto HTTP del servicio de autenticación. | `7784` | Cualquier puerto libre |
| `SPRING_PROFILES_ACTIVE` | ambos | Perfil Spring activo. Es **la forma correcta** de fijar el perfil (el placeholder `@spring.profiles.active@` del yml no llega a filtrarse; ver nota en [docs/03](03-como-levantar-el-proyecto.md#perfiles-spring-dev--prod)). | `dev` (definida en `local.env.example`) | `dev`, `prod` |
| `LOGGING_LEVEL` | ambos | Nivel del logger raíz (`logging.level.root`). | `INFO` (yml) / `info` (ejemplo) | `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR` |
| `APP_TITLE` | ambos | Título que aparece en la info OpenAPI/Swagger. | `FARM API` (service) · `FARM AUTH API` (auth) | Texto libre |
| `APP_DESCRIPTION` | ambos | Descripción de la API en OpenAPI/Swagger. | `Farm operational API` · `Farm authentication API` | Texto libre |
| `APP_VERSION` | ambos | Versión mostrada en Swagger. | `local` | Texto libre (ej. número de build) |
| `APP_SERVER_URL` | farm-service | URL base pública del servidor que declara Swagger (qué URL usan los clientes). | `http://localhost:7783` | URL absoluta |
| `APP_SERVER_URL_AUTH` | ambos | **En farm-auth:** URL pública propia (Swagger / claim `iss`). **En farm-service:** se mapea a `oauth2-config.host`, propiedad **hoy no consumida por código Java** (solo se lee `secretKey`). | `http://localhost:7784` | URL absoluta |
| `APP_SERVER_DESCRIPTION` | ambos | Descripción del servidor en el bloque `servers` de OpenAPI. | `API of Farm application` · `API of Farm Auth application` | Texto libre |

---

## 3. Base de datos de `farm-service` (`farm_db`)

| Variable | Propósito | Defecto (yml) | Ejemplo real (`local.env.example` / compose) |
|----------|-----------|---------------|----------------------------------------------|
| `DB_HOST` | Host del PostgreSQL operativo. | `localhost` | `localhost` |
| `DB_PORT` | Puerto del PostgreSQL operativo. | `54323` | `5532` (puerto expuesto por `compose/database`) |
| `DB_NAME` | Nombre de la base de datos. | `farm_db` | `farm_db` |
| `DB_USERNAME` | Usuario de la BD. | `dbusr` | `dbusr` (lo crea `init-user-db.sh`) |
| `DB_PASSWORD` | Contraseña del usuario. | `dbpass` | `W4lFRuS0wosPePhL6Otr` (la crea `init-user-db.sh`) |
| `DB_SCHEMA` | Esquema JPA + Liquibase (`default-schema` y `hibernate.default_schema`). **Compartido con farm-auth.** | `public` | `public` |

> ⚠️ El defecto `54323` de los yml es un *placeholder* de desarrollo; el puerto real del compose es
> **5532**. El README antiguo decía `5432` (incorrecto para este repo).

**Pool de conexiones (HikariCP):** no es variable de entorno, está fijo en el yml —
`maximum-pool-size: 50`, `minimum-idle: 5`, timeouts 30 s.

---

## 4. Base de datos de `farm-auth` (`farm_auth_db`)

| Variable | Propósito | Defecto (yml) | Ejemplo real |
|----------|-----------|---------------|--------------|
| `DB_HOST_AUTH` | Host del PostgreSQL de autenticación. | `localhost` | `localhost` |
| `DB_PORT_AUTH` | Puerto del PostgreSQL de autenticación. | `54323` | `5533` (compose `auth-database`) |
| `DB_NAME_AUTH` | Nombre de la BD de auth. | `farm_auth_db` | `farm_auth_db` |
| `DB_USERNAME_AUTH` | Usuario de la BD de auth. | `dbusr` | `dbusr` |
| `DB_PASSWORD_AUTH` | Contraseña del usuario de auth. | `dbpass` | `W4lFRuS0wosPePhL6Otr` |
| `DB_SCHEMA` | (compartido con farm-service, ver arriba) | `public` | `public` |

---

## 5. Seguridad, JWT y CORS

El secreto y la audiencia se usan en ambos sentidos: `farm-auth` **firma**, `farm-service`
**valida**. Por eso deben ser idénticas en los dos procesos.

| Variable | Módulo | Propósito | Defecto (yml) | Válidos / notas |
|----------|--------|-----------|---------------|-----------------|
| `OAUTH2_JWT_SECRET` | **ambos** | Clave HMAC-SHA256 para **firmar y verificar** los JWT. En farm-service alimenta `NimbusJwtDecoder`; en farm-auth, `AuthConfigProperties.secretKey`. | `secret-key` | **Mínimo 32 caracteres.** Generar: `openssl rand -base64 32`. **Obligatorio idéntico en ambos servicios.** |
| `OAUTH2_JWT_AUDIENCE` | farm-auth | Claim `aud` del JWT. | `farm-audience` (yml) / `farm.api` (ejemplo) | Texto libre; debe coincidir con lo que espera el consumidor |
| `OAUTH2_JWT_AUTH_TOKEN_EXP` | farm-auth | Duración del **access token** (cantidad). | `3600` (yml) / `1` (ejemplo, que con `hours` = 1 h) | Entero ≥ 0 |
| `OAUTH2_JWT_AUTH_TOKEN_TYPE_EXP` | farm-auth | Unidad de la duración anterior. | `seconds` (yml) / `hours` (ejemplo) | `milliseconds`, `seconds`, `minutes`, `hours`, `days` (`TimeMeasureEnum`) |
| `OAUTH2_JWT_REFRESH_TOKEN_EXP` | farm-auth | Duración del **refresh token** (cantidad). | `86400` (yml) / `7` (ejemplo con `days`) | Entero ≥ 0 |
| `OAUTH2_JWT_REFRESH_TOKEN_TYPE_EXP` | farm-auth | Unidad de la duración del refresh token. | `seconds` (yml) / `days` (ejemplo) | `milliseconds`, `seconds`, `minutes`, `hours`, `days` |
| `OAUTH2_JWT_REFRESH_TOKEN_SECURE` | farm-auth | Comportamiento de la **cookie `refresh_token`** (httpOnly). `prod` → `secure=true` + `SameSite=None` (requiere HTTPS); `dev` → cookie insegura permitida en HTTP local. | `dev` | `dev`, `prod` (`RefreshTokenSecureEnum`) |
| `APP_CORS_ALLOWED_ORIGINS` | farm-auth | Orígenes permitidos por CORS (separados por coma). **Crítico** para que el frontend pueda llamar al login. | `http://localhost:4200` (yml) / `http://localhost:3000,http://localhost:3001` (ejemplo) | URLs exactas de origen, ej. `https://mi-frontend.com` |
| `APP_OAUTH2_REALM` | farm-service | Propiedad `oauth2-config.realm` del service. Hoy **no se lee en código Java** del service (reserva/config futura). | `farm-auth` | Texto libre |

> 📌 El README antiguo decía que `OAUTH2_JWT_AUDIENCE` por defecto era `farm.api`; el valor real en
> `application.yml` es `farm-audience`.

### Claims emitidos por farm-auth

```mermaid
flowchart LR
    TK["JWT (HmacSHA256)"] --> C1["exp / iat — expiración"]
    TK --> C2["iss = APP_SERVER_URL_AUTH<br/>(URL pública del issuer)"]
    TK --> C3["aud = OAUTH2_JWT_AUDIENCE"]
    TK --> C4["name — nombre del usuario<br/>(lo usa AuthUtil en farm-service)"]
    TK --> C5["realmAccess — roles/realm<br/>(lo lee AuditUserDataListener)"]
```

---

## 6. Variables usadas solo en build / infraestructura

| Variable | Dónde se usa | Propósito | Ejemplo |
|----------|--------------|-----------|---------|
| `KERNOTEC_USERNAME` | `settings.xml` | Usuario para autenticar contra el **Nexus privado** (`registry.kernotec.com`), que sirve el parent `core-boot-3` y las libs `core-*`. Sin ella no compila. | `mi.usuario` |
| `KERNOTEC_PASSWORD` | `settings.xml` | Contraseña de Nexus. | — |
| `POSTGRESQL_IMAGE` | `compose/*/.env` | Imagen Docker de PostgreSQL a usar. | `debezium/postgres:12` |
| `POSTGRES_PASSWORD` | `compose/*/.env` | Contraseña del superusuario `postgres` **del contenedor** (no confundir con `DB_PASSWORD`, que es la del usuario `dbusr` de la app). | `STu3IDRistemIpraS1ec` |

---

## 7. Variables de HTTPS local (opcionales)

Presentes en `local.env.example` bajo el comentario `# To https simulate`. Spring Boot las mapea
por *relaxed binding* al bloque `server.ssl.*` — **no** aparecen en los `application.yml`.

| Variable | Propósito | Ejemplo |
|----------|-----------|---------|
| `SERVER_SSL_KEY_STORE` | Ruta al keystore PKCS12 con el certificado. | `/ruta/a/mi.server.local.p12` |
| `SERVER_SSL_KEY_STORE_PASSWORD` | Contraseña del keystore. | — |
| `SERVER_SSL_KEY_STORE_TYPE` | Tipo de keystore. | `PKCS12` |
| `SERVER_SSL_KEY_ALIAS` | Alias del certificado a usar. | `tomcat` |

> Solo necesarias si quieres probar HTTPS en local. Recuerda que con HTTPS la cookie de refresh
> debe ir con `OAUTH2_JWT_REFRESH_TOKEN_SECURE=prod`.

---

## 8. Variables mencionadas en el README antiguo que NO existen

Para evitar confusiones al leer documentación vieja:

- **`DB_PORT` "default 5432"** → el default real del yml es `54323`; el compose expone `5532`.
- **`SERVER_PORT_FARM` "default 7783"** → ✅ correcta.
- No existe ninguna variable `APP_ENV`, `NODE_ENV`, `API_KEY`, etc. El sistema se configura
  **exclusivamente** con las variables listadas aquí.

---

## 9. Tabla maestra (todas las variables en una vista)

| # | Variable | Grupo | Módulos | Defecto (yml) |
|---|----------|-------|---------|----------------|
| 1 | `SERVER_PORT_FARM` | Servicio | farm-service | `7783` |
| 2 | `AUTH_SERVER_PORT` | Servicio | farm-auth | `7784` |
| 3 | `SPRING_PROFILES_ACTIVE` | Servicio | ambos | `dev` (en `local.env.example`) |
| 4 | `LOGGING_LEVEL` | Servicio | ambos | `INFO` |
| 5 | `APP_TITLE` | Swagger | ambos | `FARM API` / `FARM AUTH API` |
| 6 | `APP_DESCRIPTION` | Swagger | ambos | ver yml |
| 7 | `APP_VERSION` | Swagger | ambos | `local` |
| 8 | `APP_SERVER_URL` | Swagger | farm-service | `http://localhost:7783` |
| 9 | `APP_SERVER_URL_AUTH` | Swagger/Auth | ambos | `http://localhost:7784` |
| 10 | `APP_SERVER_DESCRIPTION` | Swagger | ambos | ver yml |
| 11 | `DB_HOST` | BD service | farm-service | `localhost` |
| 12 | `DB_PORT` | BD service | farm-service | `54323` |
| 13 | `DB_NAME` | BD service | farm-service | `farm_db` |
| 14 | `DB_USERNAME` | BD service | farm-service | `dbusr` |
| 15 | `DB_PASSWORD` | BD service | farm-service | `dbpass` |
| 16 | `DB_SCHEMA` | BD ambos | ambos | `public` |
| 17 | `DB_HOST_AUTH` | BD auth | farm-auth | `localhost` |
| 18 | `DB_PORT_AUTH` | BD auth | farm-auth | `54323` |
| 19 | `DB_NAME_AUTH` | BD auth | farm-auth | `farm_auth_db` |
| 20 | `DB_USERNAME_AUTH` | BD auth | farm-auth | `dbusr` |
| 21 | `DB_PASSWORD_AUTH` | BD auth | farm-auth | `dbpass` |
| 22 | `OAUTH2_JWT_SECRET` | JWT | ambos | `secret-key` |
| 23 | `OAUTH2_JWT_AUDIENCE` | JWT | farm-auth | `farm-audience` |
| 24 | `OAUTH2_JWT_AUTH_TOKEN_EXP` | JWT | farm-auth | `3600` |
| 25 | `OAUTH2_JWT_AUTH_TOKEN_TYPE_EXP` | JWT | farm-auth | `seconds` |
| 26 | `OAUTH2_JWT_REFRESH_TOKEN_EXP` | JWT | farm-auth | `86400` |
| 27 | `OAUTH2_JWT_REFRESH_TOKEN_TYPE_EXP` | JWT | farm-auth | `seconds` |
| 28 | `OAUTH2_JWT_REFRESH_TOKEN_SECURE` | JWT/Cookie | farm-auth | `dev` |
| 29 | `APP_CORS_ALLOWED_ORIGINS` | CORS | farm-auth | `http://localhost:4200` |
| 30 | `APP_OAUTH2_REALM` | Auth | farm-service | `farm-auth` |
| 31 | `KERNOTEC_USERNAME` | Build | settings.xml | — (obligatoria) |
| 32 | `KERNOTEC_PASSWORD` | Build | settings.xml | — (obligatoria) |
| 33 | `POSTGRESQL_IMAGE` | Docker | compose | `debezium/postgres:12` |
| 34 | `POSTGRES_PASSWORD` | Docker | compose | — |
| 35–38 | `SERVER_SSL_KEY_STORE` / `_PASSWORD` / `_TYPE` / `_ALIAS` | HTTPS local | farm-* | — (opcionales) |
