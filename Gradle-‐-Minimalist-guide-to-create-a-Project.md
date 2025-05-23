# Introduction

Gradle is a powerful build automation tool commonly used in JVM-based projects such as those written in Java, Kotlin, and Groovy. It allows you to manage dependencies, compile source code, run tests, and package applications with flexible configurations.

In this guide, we’ll walk through creating a minimal Kotlin application from scratch using Gradle. The goal is to understand how the project structure is laid out, how dependencies are configured, and how to build and run a Kotlin application manually—without relying on project generators like Spring Initializr.

# Step by Step

This guide walks you through creating a minimal Kotlin project using Gradle from scratch, without relying on frameworks or generators.

## Creating a Gradle Project

We can create a Gradle project in multiple ways:

- Creating all the files manually
- Using the Spring Initializr
- Using the `gradle init` command

In this guide, we'll follow the most manual approach to learn all the moving parts.

```bash
mkdir kotlin-gradle-step-by-step
cd kotlin-gradle-step-by-step

# Create file to declare project-wide settings
touch settings.gradle.kts 

# Create expected directories for our module
mkdir -p app/src/main/resources
mkdir -p app/src/main/kotlin
mkdir -p app/src/test/resources
mkdir -p app/src/test/kotlin

# Create the build file for the app module
touch app/build.gradle.kts 
```

You can use the `tree` command to visualize the project structure:
```bash
brew install tree # if not installed
```

```bash
tree
```
```
├── app
│   ├── build.gradle.kts
│   └── src
│       ├── main
│       │   ├── kotlin
│       │   └── resources
│       └── test
│           ├── kotlin
│           └── resources
└── settings.gradle.kts
```

### Configuring our project

In the `settings.gradle.kts` file, register the module:

```kotlin
include("app") // Registers the app as a module in this project 
```

In the `app/build.gradle.kts`, define the Kotlin and dependency setup:

```kotlin
plugins {
    kotlin("jvm") version "1.9.20"
    application // Allows us to define a main class and run the app
}

repositories {
    mavenCentral()
}

dependencies {
    /*
        The 'stdlib' dependency exposes rich Kotlin features, such as:
        - Extension functions (e.g., for collections, strings, I/O)
        - Null-safety support (e.g., safe calls, Elvis operator)
        - Functional programming tools (e.g., map, filter, fold)
        - Data manipulation utilities (e.g., Pair, Triple, ranges)
        - Core platform types (e.g., Result, Regex, lazy, requireNotNull)
    */
    implementation(kotlin("stdlib"))

    /*
        The 'test' dependency brings Kotlin test support with:
        - Built-in assertions
        - JUnit integration
        - Test annotations (e.g., @Test)
    */
    testImplementation(kotlin("test"))
}

application {
    // Specifies the entry point of the application
    mainClass.set("com.example.ApplicationKt")
}
```

#### Listing modules

```bash
gradle projects
```

Sample output:
```bash
> Task :projects

Projects:
------------------------------------------------------------
Root project 'kotlin-gradle-step-by-step'
------------------------------------------------------------
\--- Project ':app'
```

#### Running the build

```bash
gradle build
```

Sample output:
```bash
BUILD SUCCESSFUL in 448ms
2 actionable tasks: 1 executed, 1 up-to-date
```

---

## Creating the Main File

```bash
mkdir -p app/src/main/kotlin/com/example
vi app/src/main/kotlin/com/example/Application.kt
```

Add the following content:

```kotlin
// The 'package' matches the directory structure after src/main/kotlin
package com.example

// The entry point for the application. This will be compiled as a static method in ApplicationKt.class
fun main(args: Array<String>) {
    println("Hello, World")
}
```

**Note**: Because `main` is a top-level function (not inside a class), the Kotlin compiler will generate a class named `ApplicationKt.class` to hold it.

---

## Running the Application

First, we have to add the `application` plugin configured in our build. So update and add the following to the `build.gradle.kts`:

```kotlin
plugins {
    ...
    application
}

...
application {
    // Specifies the entry point of the application
    mainClass.set("com.example.ApplicationKt")
}
```

Now that we have the `application` plugin and a `main` method, we can run the app with:

```bash
gradle run
```

Sample output:
```bash
> Task :app:run
Hello, World
```

---

## Bonus: Exploring Gradle Further

```bash
gradle tasks        # List all available tasks
```

```bash
gradle clean build  # Clean previous build and rebuild the project
```

You can also open the project in IntelliJ IDEA:
- Select `Open` and choose the root `kotlin-gradle-step-by-step` folder
- IntelliJ will detect it as a Gradle project and import everything automatically


## Generating Gradle Wrapper Files

To ensure your project uses a specific Gradle version and can be built consistently across environments, it's best to include the Gradle Wrapper in your repository.

You can generate the wrapper files by running:

```bash
gradle wrapper --gradle-version 8.5 # Add your current gradle version
```

This will generate the following files:

```
./gradlew            # Shell script to run Gradle
./gradlew.bat        # Windows script
./gradle/wrapper/    # Contains the wrapper JAR and properties file
```

You can now build and run your project using:

```bash
./gradlew build
./gradlew run
```

This makes it easier for others to build your project without installing Gradle globally.
