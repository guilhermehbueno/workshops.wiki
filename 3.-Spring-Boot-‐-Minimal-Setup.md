# Introduction

This guide walks you through setting up a basic Spring Boot application using Kotlin and Gradle with full manual control over your project files.

We’ll cover:
- Adding essential Gradle plugins (`plugin.spring`, `org.springframework.boot`, and `io.spring.dependency-management`)
- Declaring Spring Boot dependencies
- Writing a minimal Spring Boot application in Kotlin

By the end, you’ll have a working project that you can run with `./gradlew bootRun`.

---

## Creating a Gradle Project

We'll manually create a minimal Gradle project with the following structure:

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

You can create this manually or use the following shell commands:

```bash
mkdir -p app/src/main/kotlin/com/example
mkdir -p app/src/main/resources
mkdir -p app/src/test/kotlin
mkdir -p app/src/test/resources
touch settings.gradle.kts
touch app/build.gradle.kts
```

---

## Adding the Spring Boot dependencies

In the `app/build.gradle.kts`, add the following content:

```kotlin
plugins {
    kotlin("jvm") version "1.9.20"
    kotlin("plugin.spring") version "1.9.20" // Enables class-opening for Spring annotations
    id("org.springframework.boot") version "3.4.4" // Adds Spring Boot tooling
    id("io.spring.dependency-management") version "1.1.7"
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web") // Adds web support (REST, Tomcat, etc.)
    testImplementation("org.springframework.boot:spring-boot-starter-test")
}

application {
    mainClass.set("com.example.ApplicationKt") // Tells Gradle the main entry point
}
```
---

## Writing the Application Entry Point

In `app/src/main/kotlin/com/example/Application.kt`, add:

```kotlin
package com.example

import org.springframework.boot.autoconfigure.SpringBootApplication
import org.springframework.boot.runApplication

@SpringBootApplication
class Application

fun main(args: Array<String>) {
    runApplication<Application>(*args)
}
```

### What this does:

- `@SpringBootApplication` marks this class as the Spring Boot configuration and entry point.
- `runApplication<Application>(*args)` launches your app using Spring Boot's auto-configuration and component scanning.

---

## Running the Application

Once everything is in place, you can start your app with:

```bash
./gradlew bootRun
```

Expected output:

```bash
Tomcat started on port(s): 8080 (http) with context path ''
Started ApplicationKt in X.XXX seconds
```