# Introduction

## Introduction

When working with relational databases, managing schema changes across environments can quickly become messy without proper tooling. Flyway offers a structured and versioned way to handle database migrations, ensuring consistency and traceability.

In this guide, you'll learn how to:
- Add Flyway to a Spring Boot application using Gradle
- Connect it to a PostgreSQL database
- Create and apply migrations using Gradle tasks
- Integrate Flyway so it runs automatically on Spring Boot startup

Whether you're setting up your first migration or incorporating Flyway into an existing project, this step-by-step walkthrough will get you up and running smoothly.

---

## 1. Create a springboot app

See: [springboot-minimal.md](springboot-minimal.md)


## 2. Configuring Flyway plugin

### Add the plugin 

`app/build.gradle.kts`:

```kotlin
plugins {
    ...
    id("org.flywaydb.flyway") version "11.4.0"
    ...
}
```

> 💡 **Heads Up:** Flyway detects the DB type via classpath. To make it work with PostgreSQL, we need to manually add the driver and Flyway's Postgres-specific support to the buildscript classpath.

```kotlin
...
buildscript {
    dependencies {
        classpath("org.postgresql:postgresql:42.7.3")
        classpath("org.flywaydb:flyway-database-postgresql:10.20.1")
    }
}
...
```

### Configuring the plugin

`app/build.gradle.kts`:
```kotlin
...
flyway {
    url = "jdbc:postgresql://localhost:5432/kotlin-gradle-step-by-step"
    user = "user"
    schemas = arrayOf("public")
    locations = arrayOf("classpath:db/migration")
}
...
```


## 3. Exploring Gradle Tasks

```bash
gradle tasks
```

```bash
Flyway tasks
------------
flywayBaseline - Baselines an existing database, excluding all migrations up to and including baselineVersion.
flywayClean - Drops all objects in the configured schemas.
flywayInfo - Prints the details and status information about all the migrations.
flywayMigrate - Migrates the schema to the latest version.
flywayRepair - Repairs the Flyway schema history table.
flywayUndo - Undoes the most recently applied versioned migration. Flyway Teams only.
flywayValidate - Validate applied migrations against resolved ones (on the filesystem or classpath) to detect accidental changes that may prevent the schema(s) from being recreated exactly. Validation fails if differences in migration names, types or checksums are found, versions have been applied that aren"t resolved locally anymore or versions have been resolved that haven"t been applied yet

```


## 4. Creating and running the first migration

`src/main/resources/db/migration/V1__create_user_table.sql`:

```sql
-- Migration to create the "user" table
CREATE TABLE IF NOT EXISTS "user" (
    id SERIAL PRIMARY KEY,
    username VARCHAR(255) NOT NULL UNIQUE,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

```bash
gradle flywayInfo
```

```bash
> Task :app:flywayInfo
Schema version: << Empty Schema >>
+-----------+---------+-------------------+------+--------------+---------+----------+
| Category  | Version | Description       | Type | Installed On | State   | Undoable |
+-----------+---------+-------------------+------+--------------+---------+----------+
| Versioned | 1       | create user table | SQL  |              | Pending | No       |
+-----------+---------+-------------------+------+--------------+---------+----------+
```

```bash
gradle flywayMigrate
gradle flywayInfo
```

```bash
> Task :app:flywayInfo
Schema version: 1
+-----------+---------+-------------------+------+---------------------+---------+----------+
| Category  | Version | Description       | Type | Installed On        | State   | Undoable |
+-----------+---------+-------------------+------+---------------------+---------+----------+
| Versioned | 1       | create user table | SQL  | 2025-04-24 08:42:16 | Success | No       |
+-----------+---------+-------------------+------+---------------------+---------+----------+
```

### Checking the Database

**Note**: You can access your database to check if the table `user` was created.  

```bash
psql -U user -d kotlin-gradle-step-by-step
\d user
```

```bash
 id         | integer                     |           | not null | nextval('user_id_seq'::regclass)
 username   | character varying(255)      |           | not null |
 email      | character varying(255)      |           | not null |
 password   | character varying(255)      |           | not null |
 created_at | timestamp without time zone |           |          | CURRENT_TIMESTAMP
 updated_at | timestamp without time zone |           |          | CURRENT_TIMESTAMP
```

## 5. Configure the Springboot

In the `app/build.gradle.kts`, add the following dependencies:

```kotlin
...
implementation("org.postgresql:postgresql:42.7.3")
implementation("org.flywaydb:flyway-core")
implementation("org.flywaydb:flyway-database-postgresql")
implementation("org.springframework.boot:spring-boot-starter-jdbc")
...
```

In the `app/src/main/resources/application.yaml`, add the following:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/kotlin-gradle-step-by-step
    username: user
  flyway:
    locations: classpath:db/migration
    enabled: true
debug: true

logging:
  level:
    org.flywaydb: DEBUG
```

```bash
gradle bootRun
```

### Checking if the Flyway beans are instantiated

```bash
   FlywayAutoConfiguration matched:
      - @ConditionalOnClass found required class 'org.flywaydb.core.Flyway' (OnClassCondition)
      - @ConditionalOnProperty (spring.flyway.enabled) matched (OnPropertyCondition)
      - AnyNestedCondition 2 matched 1 did not; NestedCondition on FlywayAutoConfiguration.FlywayDataSourceCondition.FlywayUrlCondition @ConditionalOnProperty (spring.flyway.url) did not find property 'url'; NestedCondition on FlywayAutoConfiguration.FlywayDataSourceCondition.JdbcConnectionDetailsCondition @ConditionalOnBean (types: org.springframework.boot.autoconfigure.jdbc.JdbcConnectionDetails; SearchStrategy: all) found bean 'jdbcConnectionDetails'; NestedCondition on FlywayAutoConfiguration.FlywayDataSourceCondition.DataSourceBeanCondition @ConditionalOnBean (types: javax.sql.DataSource; SearchStrategy: all) found bean 'dataSource' (FlywayAutoConfiguration.FlywayDataSourceCondition)

   FlywayAutoConfiguration.FlywayConfiguration matched:
      - @ConditionalOnClass found required class 'org.springframework.jdbc.support.JdbcUtils' (OnClassCondition)
      - @ConditionalOnMissingBean (types: org.flywaydb.core.Flyway; SearchStrategy: all) did not find any beans (OnBeanCondition)

   FlywayAutoConfiguration.FlywayConfiguration#flywayConnectionDetails matched:
      - @ConditionalOnMissingBean (types: org.springframework.boot.autoconfigure.flyway.FlywayConnectionDetails; SearchStrategy: all) did not find any beans (OnBeanCondition)

   FlywayAutoConfiguration.FlywayConfiguration#flywayInitializer matched:
      - @ConditionalOnMissingBean (types: org.springframework.boot.autoconfigure.flyway.FlywayMigrationInitializer; SearchStrategy: all) did not find any beans (OnBeanCondition)

   FlywayAutoConfiguration.FlywayConfiguration#postgresqlFlywayConfigurationCustomizer matched:
      - @ConditionalOnClass found required class 'org.flywaydb.database.postgresql.PostgreSQLConfigurationExtension' (OnClassCondition)

```

### Checking the Flyway execution

```bash
2025-04-24T10:19:48.615-03:00 DEBUG 91950 --- [           main] o.f.c.i.sqlscript.ParserSqlScript        : Found statement at line 13: ALTER TABLE "public"."flyway_schema_history" ADD CONSTRAINT "flyway_schema_history_pk" PRIMARY KEY ("installed_rank")
2025-04-24T10:19:48.616-03:00 DEBUG 91950 --- [           main] o.f.c.i.sqlscript.ParserSqlScript        : Found statement at line 14: CREATE INDEX "flyway_schema_history_s_idx" ON "public"."flyway_schema_history" ("success")
2025-04-24T10:19:48.616-03:00 DEBUG 91950 --- [           main] o.f.c.i.s.DefaultSqlScriptExecutor       : Executing SQL: CREATE TABLE "public"."flyway_schema_history" (
    "installed_rank" INT NOT NULL,
    "version" VARCHAR(50),
    "description" VARCHAR(200) NOT NULL,
    "type" VARCHAR(20) NOT NULL,
    "script" VARCHAR(1000) NOT NULL,
    "checksum" INTEGER,
    "installed_by" VARCHAR(100) NOT NULL,
    "installed_on" TIMESTAMP NOT NULL DEFAULT now(),
    "execution_time" INTEGER NOT NULL,
    "success" BOOLEAN NOT NULL
)
2025-04-24T10:19:48.625-03:00 DEBUG 91950 --- [           main] o.f.c.i.s.DefaultSqlScriptExecutor       : 0 rows affected
2025-04-24T10:19:48.625-03:00 DEBUG 91950 --- [           main] o.f.c.i.s.DefaultSqlScriptExecutor       : Executing SQL: ALTER TABLE "public"."flyway_schema_history" ADD CONSTRAINT "flyway_schema_history_pk" PRIMARY KEY ("installed_rank")
2025-04-24T10:19:48.627-03:00 DEBUG 91950 --- [           main] o.f.c.i.s.DefaultSqlScriptExecutor       : 0 rows affected
2025-04-24T10:19:48.627-03:00 DEBUG 91950 --- [           main] o.f.c.i.s.DefaultSqlScriptExecutor       : Executing SQL: CREATE INDEX "flyway_schema_history_s_idx" ON "public"."flyway_schema_history" ("success")
2025-04-24T10:19:48.630-03:00 DEBUG 91950 --- [           main] o.f.c.i.s.DefaultSqlScriptExecutor       : 0 rows affected
2025-04-24T10:19:48.630-03:00 DEBUG 91950 --- [           main] o.f.c.i.s.JdbcTableSchemaHistory         : Created Schema History table "public"."flyway_schema_history"
2025-04-24T10:19:48.646-03:00 DEBUG 91950 --- [           main] o.f.c.a.c.ClassicConfiguration           : CherryPickConfigurationExtension not found
2025-04-24T10:19:48.656-03:00  INFO 91950 --- [           main] o.f.core.internal.command.DbMigrate      : Current version of schema "public": << Empty Schema >>
2025-04-24T10:19:48.657-03:00 DEBUG 91950 --- [           main] o.flywaydb.core.internal.parser.Parser   : Parsing V1__create_user_table.sql ...
2025-04-24T10:19:48.658-03:00 DEBUG 91950 --- [           main] o.f.c.i.sqlscript.ParserSqlScript        : Found statement at line 2: -- Migration to create the "user" table
CREATE TABLE IF NOT EXISTS "user" (
    id SERIAL PRIMARY KEY,
    username VARCHAR(255) NOT NULL UNIQUE,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
2025-04-24T10:19:48.659-03:00 DEBUG 91950 --- [           main] o.f.core.internal.command.DbMigrate      : Starting migration of schema "public" to version "1 - create user table" ...
2025-04-24T10:19:48.663-03:00  INFO 91950 --- [           main] o.f.core.internal.command.DbMigrate      : Migrating schema "public" to version "1 - create user table"
2025-04-24T10:19:48.663-03:00 DEBUG 91950 --- [           main] o.f.c.i.s.DefaultSqlScriptExecutor       : Executing SQL: -- Migration to create the "user" table
CREATE TABLE IF NOT EXISTS "user" (
    id SERIAL PRIMARY KEY,
    username VARCHAR(255) NOT NULL UNIQUE,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
2025-04-24T10:19:48.684-03:00 DEBUG 91950 --- [           main] o.f.c.i.s.DefaultSqlScriptExecutor       : 0 rows affected
2025-04-24T10:19:48.684-03:00 DEBUG 91950 --- [           main] o.f.core.internal.command.DbMigrate      : Successfully completed migration of schema "public" to version "1 - create user table"
2025-04-24T10:19:48.689-03:00 DEBUG 91950 --- [           main] o.f.c.i.s.JdbcTableSchemaHistory         : Schema History table "public"."flyway_schema_history" successfully updated to reflect changes
2025-04-24T10:19:48.691-03:00 DEBUG 91950 --- [           main] o.f.c.a.c.ClassicConfiguration           : CherryPickConfigurationExtension not found
2025-04-24T10:19:48.696-03:00  INFO 91950 --- [           main] o.f.core.internal.command.DbMigrate      : Successfully applied 1 migration to schema "public", now at version v1 (execution time 00:00.025s)
2025-04-24T10:19:48.704-03:00 DEBUG 91950 --- [           main] org.flywaydb.core.FlywayExecutor         : Memory usage: 20 of 96M
2025-04-24T10:19:48.741-03:00  INFO 91950 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path '/'
```

## ✅ Conclusion

By the end of this guide, you've:
- Set up a Spring Boot project with Flyway and PostgreSQL
- Written and applied your first schema migration
- Explored essential Flyway Gradle tasks
- Verified migration results directly in the database
- Integrated Flyway into the Spring Boot lifecycle

This setup provides a solid foundation for managing your database schema in a consistent, automated, and version-controlled way. You're now ready to scale migrations as your application evolves.

