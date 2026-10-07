# 02 — Tecnologías y versiones

> **Criterio de este documento:** para cada tecnología se indica **qué papel cumple dentro de este
> proyecto** y un **enlace a su documentación oficial**. No se explica cómo usarla — para eso está
> la documentación oficial.

## Resumen de versiones (verificadas en el código, no en el README histórico)

| Tecnología | Versión exacta | Dónde se define |
|------------|----------------|-----------------|
| Java (JDK) | **17** (en desarrollo: `17.0.8-zulu`) | `pom.xml` (`java.version`), `.sdkmanrc` |
| Maven | **3.8.6** (SDKMAN) / wrapper **3.9.11** (`./mvnw`) | `.sdkmanrc`, `.mvn/wrapper/maven-wrapper.properties` |
| Spring Boot | **3.1.2** | heredado de `com.kernotec:core-boot-3` |
| Spring Framework | 6.0.11 | gestionado por Spring Boot 3.1.2 |
| Spring Security | 6.1.2 | gestionado por Spring Boot 3.1.2 |
| Spring Data JPA / Hibernate ORM | **6.2.6.Final** | gestionado por Spring Boot 3.1.2 |
| PostgreSQL (driver JDBC) | **42.6.0** | gestionado por Spring Boot 3.1.2 |
| PostgreSQL (servidor, Docker) | **12** — imagen `debezium/postgres:12` | `compose/*/.env` |
| Liquibase | **4.20.0** | gestionado por Spring Boot 3.1.2 |
| HikariCP (pool de conexiones) | 5.0.1 | gestionado por Spring Boot 3.1.2 |
| springdoc-openapi (Swagger UI) | **2.2.0** | `farm-service/pom.xml` |
| Lombok | **1.18.28** | `core-boot-3` |
| MapStruct | **1.5.5.Final** | `core-boot-3` |
| JasperReports | **6.21.5** | `farm-service/pom.xml` |
| Apache POI (Excel) | **5.4.1** | `farm-service/pom.xml` |
| OpenCSV / commons-csv | **5.3** / **1.8** | `farm-service/pom.xml` |
| ZXing (códigos) / Barcode4J | **3.4.0** / **2.1** | `farm-service/pom.xml` |
| Nimbus JOSE + JWT | **9.37.3** | `farm-auth/pom.xml` |
| logstash-logback-encoder | **8.0** | ambos `pom.xml` |
| Logback / SLF4J | 1.4.4 / 2.0.3 | `core-boot-3` |
| JUnit Jupiter | **5.9.3** | `core-boot-3` |
| Docker / Docker Compose | versión local instalada | `compose/*/docker-compose.yml` |

> **Nota:** las versiones "gestionadas por X" vienen del BOM del parent interno
> `com.kernotec:core-boot-3`, que a su vez importa `spring-boot-dependencies:3.1.2`.

---

## Stack base

### Java 17
- **Versión:** 17 (LTS) — `17.0.8-zulu` en `.sdkmanrc`.
- **Propósito aquí:** lenguaje de toda la API. Se usan records, *switch* con pattern matching,
  *text blocks* y `instanceof` con patrones (ej. `AuthUtil`).
- 📄 [Documentación oficial](https://docs.oracle.com/en/java/javase/17/) · [SDKMAN!](https://sdkman.io/)

### Apache Maven (+ Maven Wrapper)
- **Versión:** 3.8.6 declarada en `.sdkmanrc`; el wrapper `./mvnw` descarga **3.9.11**.
- **Propósito aquí:** construir el proyecto multi-módulo (`farm-bom` → `farm-service` / `farm-auth`),
  gestionar dependencias vía BOM y ejecutar los plugins de Spring Boot, Liquibase, MapStruct y
  Surefire (tests). `settings.xml` apunta el mirror a Nexus privado Kernotec.
- 📄 [Maven](https://maven.apache.org/guides/getting-started/) · [Maven Wrapper](https://maven.apache.org/wrapper/)
- **Script relacionado:** `build.sh` → `mvn versions:set` + `clean install` + `versions:revert`.

### SDKMAN
- **Propósito aquí:** fijar versiones reproducibles de JDK y Maven para todo el equipo mediante
  `.sdkmanrc` (`java=17.0.8-zulu`, `maven=3.8.6`).
- 📄 [sdkman.io](https://sdkman.io/)

---

## Framework y ecosistema Spring

### Spring Boot 3.1.2
- **Propósito aquí:** núcleo de **ambas aplicaciones** (`farm-service` y `farm-auth`). Aporta el
  servidor embebido Tomcat, autoconfiguración de datasource, JPA, seguridad, Actuator, gestión de
  perfiles (`dev`/`prod`) y el plugin `spring-boot-maven-plugin` para empaquetar ejecutables.
- 📄 [spring.io/projects/spring-boot](https://spring.io/projects/spring-boot) ·
  [Reference docs 3.1](https://docs.spring.io/spring-boot/docs/3.1.2/reference/html/)

### Spring Web MVC (spring-webmvc 6.0.11)
- **Propósito aquí:** todos los `@RestController`/`@RequestMapping` de la API (`/api/farm/**` y los
  endpoints OIDC de `farm-auth`), manejo de multipart (imports de hasta 50 MB) y CORS.
- 📄 [docs.spring.io/spring-framework/web](https://docs.spring.io/spring-framework/reference/web.html)

### Spring Data JPA + Hibernate ORM 6.2.6.Final
- **Propósito aquí:** persistencia de las ~74 tablas de `farm-service` y las 3 de `farm-auth`.
  Repositorios con paginación/`Specification` (`CommonSpecification`), validación del esquema
  (`ddl-auto: validate`), zona horaria UTC, *batch* de inserciones (50) y mapeo JSON
  (`HibernateFormatMapper`) y dialecto PostgreSQL propio (`PGDialect`).
- 📄 [Spring Data JPA](https://docs.spring.io/spring-data/jpa/reference/jpa/) ·
  [Hibernate](https://hibernate.org/orm/documentation/6.2/)

### Spring Security 6.1.2
- **Propósito aquí:**
  - En `farm-service`: **resource server JWT** (`oauth2ResourceServer().jwt()`) — valida tokens
    emitidos por `farm-auth` con `NimbusJwtDecoder` + secreto HMAC (`JwtDecoderConfig`), protege
    todo salvo Swagger/actuator.
  - En `farm-auth`: `SecurityFilterChain` con `permitAll()`, **CORS** por `APP_CORS_ALLOWED_ORIGINS`
    y `BCryptPasswordEncoder` para contraseñas de usuario.
- 📄 [spring.io/projects/spring-security](https://docs.spring.io/spring-security/reference/)

### Spring OAuth2 Resource Server / Nimbus JWT
- **Propósito aquí:** firma y validación de JWT (HmacSHA256). `farm-auth` los emite
  (nimbus-jose-jwt **9.37.3**, claims `iss/aud/exp/name/realmAccess`); `farm-service` los valida.
- 📄 [Nimbus JOSE+JWT](https://connect2id.com/products/universal-oauth2-jose-jwt-library) ·
  [Spring Security OAuth2 Resource Server](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html)

### Spring Boot Actuator
- **Propósito aquí:** endpoints de salud/operación (`/actuator/**`) expuestos al 100%
  (`management.endpoints.web.exposure.include: "*"`) — útil para monitoreo, **a restringir en
  producción**.
- 📄 [docs.spring.io/actuator](https://docs.spring.io/spring-boot/reference/actuator/)

### Spring Cloud 2022.0.4
- **Propósito aquí:** viene en el BOM del parent (`core-boot-3`); **no se usan componentes cloud**
  (no hay service discovery, config server, etc.) en este repo.
- 📄 [spring.io/projects/spring-cloud](https://spring.io/projects/spring-cloud)

---

## Base de datos

### PostgreSQL 12 (servidor) + driver 42.6.0
- **Propósito aquí:** dos instancias en Docker — `farm_db` (operativa) y `farm_auth_db`
  (autenticación). Usa la extensión **`uuid-ossp`** (IDs UUID creados por BD).
- **Imagen:** `debezium/postgres:12` (variante con réplica lógica; aquí se usa como PG normal).
- 📄 [postgresql.org/docs/12](https://www.postgresql.org/docs/12/) ·
  [debezium/postgres en Docker Hub](https://hub.docker.com/r/debezium/postgres)

### HikariCP 5.0.1
- **Propósito aquí:** pool de conexiones JDBC de ambas apps (config en `spring.datasource.hikari`:
  máximo 50, mín. 5, timeouts 30 s).
- 📄 [github.com/brettwooldridge/HikariCP](https://github.com/brettwooldridge/HikariCP)

### Liquibase 4.20.0
- **Propósito aquí:** **única fuente de verdad del esquema**. Al arrancar la app aplica
  `db.changelog-master.xml` (35 cambios en `farm-service`, 4 en `farm-auth`); JPA solo *valida*.
- 📄 [docs.liquibase.com](https://docs.liquibase.com/)

---

## API y documentación

### springdoc-openapi 2.2.0
- **Propósito aquí:** genera el OpenAPI 3 automáticamente desde los `@RestController` y sirve
  **Swagger UI** en:
  - `http://localhost:7783/farm-service/swagger-ui.html`
  - `http://localhost:7784/farm-auth/swagger-ui.html`
  Títulos/descripciones/servers salen de las variables `APP_*` (ver `OpenApi3Config`).
- 📄 [springdoc.org](https://springdoc.org/)

### OpenAPI 3 / Swagger
- **Propósito aquí:** contrato de la API; los controllers están anotados con `@Tag` y `@Operation`
  (ej. `@Operation(summary = "Find all Activities")`) y el esquema declara `bearerAuth` (JWT).
- 📄 [swagger.io/specification](https://swagger.io/specification/)

---

## Procesamiento de archivos y reportes

### JasperReports 6.21.5
- **Propósito aquí:** generación de **reportes PDF** (`ReportActivityPdfExportCmd`,
  `ActivityRatingPdfExportCmd`, plantillas en `src/main/resources/MyReports`).
- 📄 [jasperreports.sourceforge.io](https://jasperreports.sourceforge.io/)

### Apache POI 5.4.1
- **Propósito aquí:** lectura de **imports Excel** (`ExcelImportCmd`, multipart en
  `/api/farm/data-imports/excel`) y export de reportes a **XLSX**.
- 📄 [poi.apache.org](https://poi.apache.org/)

### OpenCSV 5.3 + commons-csv 1.8
- **Propósito aquí:** importación/exportación **CSV** (paquete `parametric/rest/csv`, handler de
  archivos `HandleImport` → farms, devices, persons, chips, accounts...).
- 📄 [opencsv.sourceforge.net](https://opencsv.sourceforge.net/) ·
  [commons.apache.org/commons-csv](https://commons.apache.org/proper/commons-csv/)

### ZXing 3.4.0 + Barcode4J 2.1 + Batik 1.14
- **Propósito aquí:** generación de **códigos de barras/QR** y soporte SVG en reportes (companion
  de JasperReports para los PDFs).
- 📄 [zxing.org](https://zxing.org/) · [barcode4j.sourceforge.io](http://barcode4j.sourceforge.io/)

---

## Calidad de código

### Lombok 1.18.28
- **Propósito aquí:** elimina boilerplate (`@Getter/@Setter/@Builder/@RequiredArgsConstructor`)
  en entidades, DTOs y commands. Va con `lombok-mapstruct-binding` para convivir con MapStruct.
- 📄 [projectlombok.org](https://projectlombok.org/)

### MapStruct 1.5.5.Final
- **Propósito aquí:** mappers **compilados** entidad ↔ DTO con `componentModel = "spring"`
  (ej. `ActivityResponseMapper`). El procesador está configurado en `core-boot-3`.
- 📄 [mapstruct.org](https://mapstruct.org/)

### JUnit 5.9.3 (Jupiter)
- **Propósito aquí:** tests unitarios (14 en `farm-service`, 1 en `farm-auth`). El parent define
  los perfiles Maven `unit_tests` e `integration_tests` que filtran por grupos
  (`@Tag("UnitTests")` / `@Tag("IntegrationTests")`).
- 📄 [junit.org/junit5](https://junit.org/junit5/)

### JaCoCo 0.8.11 + Sonar (sonar-maven-plugin 3.10.0.2594)
- **Propósito aquí:** disponibles en el parent `core-boot-3` para cobertura y análisis estático
  (aún no hay configuración de SonarQube ni reportes de cobertura en este repo).
- 📄 [jacoco.org](https://www.jacoco.org/jacoco/) · [sonarqube.org](https://docs.sonarqube.org/)

---

## Infraestructura local y observabilidad

### Docker / Docker Compose
- **Propósito aquí:** levantar las **dos bases de datos** sin instalar nada:
  `compose/database` (puerto 5532) y `compose/auth-database` (puerto 5533), con volumen persistente,
  red externa `compose-net` y script `init-user-db.sh` que crea usuario, BD y extensión `uuid-ossp`.
  **No hay Dockerfile de la aplicación** — las apps corren en la JVM local.
- 📄 [docs.docker.com/compose](https://docs.docker.com/compose/)

### logstash-logback-encoder 8.0 (+ Logback 1.4.4 / SLF4J 2.0.3)
- **Propósito aquí:** habilitar la serialización de logs en **JSON** (formato Logstash) para
  ingestion en Elasticsearch/ELK. **Nota:** el repositorio **no incluye un `logback-spring.xml`**
  propio, así que el encoder hay que declararlo en la configuración de Logback cuando se quiera
  activar; el nivel de log se controla con `LOGGING_LEVEL`.
- 📄 [logstash-logback-encoder (GitHub)](https://github.com/logstash/logstash-logback-encoder) ·
  [logback.qos.ch](https://logback.qos.ch/)

### Librería interna `com.kernotec:*` (Nexus privado)
- **Propósito aquí:** `core-boot-3` (parent/BOM), `core-jpa`, `core-rest`, `core-command`,
  `core-security`, `core-postgresql`, `core-swagger`, `core-test`. Aportan los patrones base
  (commands, DTOs de respuesta, security config, utilidades) y **fijan la versión de Spring Boot**.
  Se descargan de `registry.kernotec.com` usando `settings.xml` + `KERNOTEC_USERNAME` /
  `KERNOTEC_PASSWORD`.
- 📄 Sin documentación pública — es código interno; ver el repositorio `core` de Kernotec.

---

## Resumen visual del stack

```mermaid
flowchart BT
    subgraph Runtime
        J17["Java 17 (Zulu)"]
        MVN["Maven / mvnw"]
    end
    subgraph Apps["Aplicaciones Spring Boot 3.1.2"]
        F1["farm-service :7783<br/>Web MVC · Data JPA · Security · Actuator · springdoc"]
        F2["farm-auth :7784<br/>Web MVC · Data JPA · Security · Nimbus JWT"]
    end
    subgraph Datos
        PG["PostgreSQL 12 (Docker)<br/>+ HikariCP + Liquibase 4.20"]
    end
    subgraph Extras["Capacidad funcional"]
        REP["Reportes: JasperReports + POI + ZXing"]
        IMP["Imports: POI (Excel) + OpenCSV (CSV)"]
        OBS["Logs JSON: logstash-logback-encoder"]
    end
    subgraph Interno["Kernotec core-* (Nexus)"]
        CORE["core-boot-3 · core-jpa · core-rest<br/>core-command · core-security · core-test"]
    end

    MVN --> J17
    J17 --> F1 & F2
    CORE --> F1 & F2
    F1 --> PG
    F2 --> PG
    F1 --> REP & IMP & OBS
```
