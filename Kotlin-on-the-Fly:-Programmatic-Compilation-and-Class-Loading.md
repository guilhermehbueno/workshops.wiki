## 🌟 Introduction

This guide shows how to use the Kotlin compiler programmatically. Instead of compiling code through Gradle or an IDE, you'll learn how to compile `.kt` files directly from your application.

This is useful for:
- Dynamic code generation
- Developer tools and plugins
- Automation and DSLs

We'll start with compiling to disk using `K2JVMCompiler`, then explore how to load and run the compiled classes.

---

## 🚀 Getting Started

To compile Kotlin code from your application, you’ll need to add the Kotlin compiler as a dependency.

### ✅ Add Dependencies

In your `build.gradle.kts`:

```kotlin
dependencies {
    implementation("org.jetbrains.kotlin:kotlin-compiler-embeddable:1.9.25")
}
```

This gives you access to `K2JVMCompiler`, the main entry point for compiling `.kt` files.

---

### 📄 Minimal Kotlin File

Save a simple Kotlin file (e.g. `Greeting.kt`) to a temporary folder:

```kotlin
package my.generated

data class Greeting(val message: String)
```

---

### 🧪 Compile with `K2JVMCompiler`

```kotlin
val kotlinHome = System.getenv("KOTLIN_HOME") ?: error("KOTLIN_HOME is not set")
val sourceFile = File("build/tmp/Greeting.kt")
val outputDir = File("build/tmp/classes").apply { mkdirs() }

val result = K2JVMCompiler().exec(
    System.out,
    "-kotlin-home", kotlinHome,
    "-d", outputDir.absolutePath,
    sourceFile.absolutePath
)

check(result == ExitCode.OK) { "Compilation failed with $result" }
```

This compiles `Greeting.kt` into `.class` files inside `build/tmp/classes`.

---

## 📁 Load and Use the Compiled Class

Once compiled, you can load the class using a `URLClassLoader` and instantiate it using reflection:

```kotlin
val classLoader = URLClassLoader(arrayOf(outputDir.toURI().toURL()))
val clazz = classLoader.loadClass("my.generated.Greeting")

val constructor = clazz.getConstructor(String::class.java)
val instance = constructor.newInstance("Hello from Kotlin")

println(instance) // Output: Greeting(message=Hello from Kotlin)
```

This lets you dynamically load and use any Kotlin class that was compiled at runtime.

---

## Example of use

```kotlin
package com.example.compiler

import org.jetbrains.kotlin.cli.common.ExitCode
import org.jetbrains.kotlin.cli.jvm.K2JVMCompiler
import org.junit.jupiter.api.Test
import java.io.File
import java.net.URLClassLoader
import kotlin.test.assertEquals

class KotlinCompilerTest {

    @Test
    fun `should compile and load Greeting class dynamically`() {
        // 1. Kotlin source code
        val classSource = """
            package my.generated

            data class Greeting(val message: String)
        """.trimIndent()

        // 2. Write to a file
        val file = File("build/tmp/Greeting.kt").apply {
            parentFile.mkdirs()
            writeText(classSource)
        }

        // 3. Compile it
        val kotlinHome = System.getenv("KOTLIN_HOME") ?: error("KOTLIN_HOME is not set")
        val outputDir = File("build/tmp/classes")
        val result = K2JVMCompiler().exec(
            System.out,
            "-kotlin-home", kotlinHome,
            "-d", outputDir.absolutePath,
            file.absolutePath
        )

        require(result == ExitCode.OK) { "Compilation failed with $result" }

        // 4. Load compiled class
        val classLoader = URLClassLoader(arrayOf(outputDir.toURI().toURL()), this::class.java.classLoader)
        val clazz = classLoader.loadClass("my.generated.Greeting")

        // 5. Instantiate and verify
        val constructor = clazz.getConstructor(String::class.java)
        val instance = constructor.newInstance("Hello Test")
        assertEquals("Greeting(message=Hello Test)", instance.toString())
    }
}
```