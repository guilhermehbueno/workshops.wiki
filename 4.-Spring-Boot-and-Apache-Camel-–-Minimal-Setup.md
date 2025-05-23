# Introduction

This guide helps you build a basic Kotlin + Spring Boot project using Apache Camel for routing and integration.

We’ll cover:
- Creating a Gradle project
- Configuring Spring Boot
- Adding Apache Camel dependencies
- Creating a basic Camel route

By the end, you’ll have a simple timer-based route printing messages every second.

---

## Creating the Gradle Project Structure

We’ll manually create a minimal Gradle project with the following structure:

```
.
├── app
│   ├── build.gradle.kts
│   └── src
│       ├── main
│       │   ├── kotlin
│       │   │   └── com
│       │   │       └── example
│       │   │           └── Application.kt
│       │   └── resources
│       └── test
│           ├── kotlin
│           └── resources
└── settings.gradle.kts
```

To generate it:

```bash
mkdir -p app/src/main/kotlin/com/example
mkdir -p app/src/main/resources
mkdir -p app/src/test/kotlin
mkdir -p app/src/test/resources
touch settings.gradle.kts
touch app/build.gradle.kts
```

---

## Configuring Spring Boot & Apache Camel

In `settings.gradle.kts`:

```kotlin
rootProject.name = "camel-springboot-app"
include("app")
```

In `app/build.gradle.kts`:

```kotlin
plugins {
    // Applies Kotlin and Spring plugins for JVM support and Spring integration
    kotlin("jvm") version "1.9.20"
    kotlin("plugin.spring") version "1.9.20"
    id("org.springframework.boot") version "3.4.4"
    id("io.spring.dependency-management") version "1.1.7"
}

repositories {
    mavenCentral()
}

dependencies {
    // Web starter gives us Spring Boot web support including embedded Tomcat
    implementation("org.springframework.boot:spring-boot-starter-web")

    // Enforces consistent versions for Camel modules using BOM
    implementation(enforcedPlatform("org.apache.camel.springboot:camel-spring-boot-bom:4.11.0"))

    // Core Camel starter for Spring Boot auto-configuration and component loading
    implementation("org.apache.camel.springboot:camel-spring-boot-starter")

    // Testing utilities for Spring Boot apps
    testImplementation("org.springframework.boot:spring-boot-starter-test")
}

application {
    // Defines the main entry point class used when running the app
    mainClass.set("com.example.ApplicationKt")
}
```

---

## Writing the Application Entry Point

In `app/src/main/kotlin/com/example/Application.kt`:

```kotlin
package com.example

import org.springframework.boot.autoconfigure.SpringBootApplication
import org.springframework.boot.runApplication

// Marks this class as a Spring Boot application with auto-configuration
@SpringBootApplication
class Application

// Kotlin-style main function launching the app
fun main(args: Array<String>) {
    runApplication<Application>(*args)
}
```

---

## Creating a Camel Route

Let’s now create a basic route that logs a message every second.

```bash
mkdir -p app/src/main/kotlin/com/example/routes
touch app/src/main/kotlin/com/example/routes/FirstRoute.kt
```

In `FirstRoute.kt`:

```kotlin
package com.example.routes

import org.apache.camel.builder.RouteBuilder
import org.springframework.stereotype.Component

// Component annotation registers this class as a Spring Bean
@Component
class FirstRoute : RouteBuilder() {

    // Defines a simple Camel route triggered by a timer
    override fun configure() {
        from("timer:first?period=1000") // Trigger every 1 second
            .routeId("route1")           // Assigns an ID to this route
            .log("Hello, world!")       // Logs a message
    }
}
```

> 📝 **Note**: Fixed typo from `RoouteBuilder` to `RouteBuilder` and added `routeId` for clarity in logs.

---

## Running the Application

To start the app:

```bash
./gradlew bootRun
```

Expected output:

```text
Apache Camel 4.11.0 (camel-1) is starting
Started route1 (timer://first)
...
route1 : Hello, world!
route1 : Hello, world!
...
```

You’ll see “Hello, world!” printed once per second via the Camel timer route.

