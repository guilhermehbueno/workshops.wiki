## Introduction

A **WebJar** is a JAR file that packages static frontend assets—such as HTML, JavaScript, and CSS—so they can be served directly from the classpath in a Java application.

You’re free to organize your project however you prefer. The only requirement is:

> **All static assets must be located under:** `META-INF/resources/`

This is the directory where servlet containers like Spring Boot will look for static resources inside a JAR file.

### About this Guide

This guide will walk you through the process of creating a WebJar from a modern frontend application. Specifically, you will learn how to:

* Build a React app using **Vite**.
* Integrate Vite build tasks into your **Gradle** workflow.
* Serve the resulting WebJar in a **Spring Boot** application.

## Development

Follow these steps to create a WebJar from a React app:

1. Configure the `com.github.node-gradle.node` plugin.
2. Create the React project using Vite.
3. Integrate Vite build tasks into your Gradle workflow.
4. Create a Spring Boot app and serve the resulting WebJar.

### 1. Configure the `com.github.node-gradle.node` plugin

Add the plugin to your `build.gradle.kts`:

```kotlin
plugins {
    id("com.github.node-gradle.node") version "7.1.0"
}

repositories {
    mavenCentral()
}

node {
    version.set("20.11.0") // Node.js version
    npmVersion.set("10.2.3") // npm version
    download.set(true) // Download Node/npm locally
    workDir.set(file("${project.buildDir}/nodejs"))
    nodeProjectDir.set(file("src/main/frontend")) // Directory containing package.json
}
```

### 2. Create the React project with Vite

Create the directory structure:

```bash
mkdir -p src/main/frontend
```

Inside `src/main/frontend`, run:

```bash
npm init vite@latest . -- --template react
```

Note: The `.`symbol indicates the app will be created into the `src/main/frontend` directory.

> 💡 You can choose any Vite template that suits your needs.

Then install dependencies:

```bash
npm install
```

Update the `vite.config.js`

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

// https://vite.dev/config/
export default defineConfig({
  base: '<<module-name>>', // Set to match where your app is served
  plugins: [react()],
})

```

> ℹ️ **Note**: The base option ensures that asset URLs in your generated HTML point to the correct path. If you're serving the WebJar at /haiku-ui/, this value must match.

### 3. Integrate Vite build tasks into your Gradle workflow

Define custom Gradle tasks to run the Vite build:

```kotlin

/**
 * Plugin settings
 */
node {
    version.set("20.11.0") // Node.js version to use
    npmVersion.set("10.2.3") // npm version to use
    download.set(true) // Download locally instead of using system-installed Node/npm
    workDir.set(file("${project.buildDir}/nodejs")) // Where Node will be downloaded
    nodeProjectDir.set(file("src/main/frontend/")) // Location of the package.json
}

// The 'NpmTask' indicates it will be executed as an NPM task.
val viteBuild by tasks.registering(com.github.gradle.node.npm.task.NpmTask::class) {
    dependsOn("npmInstall") // The npmInstall task is exposed by the plugin
    args.set(listOf("run", "build"))
    workingDir.set(file("src/main/frontend/"))
}

val viteDev by tasks.registering(com.github.gradle.node.npm.task.NpmTask::class) {
    dependsOn("npmInstall") // The npmInstall task is exposed by the plugin
    args.set(listOf("run", "dev"))
    workingDir.set(file("src/main/frontend/"))
}

// Responsible for copying the build content from 'dist' to 'META-INF/resources/'
tasks.named<ProcessResources>("processResources") {
    dependsOn(viteBuild)
    /*
     The final JAR will include the dist content inside 'META-INF/resources/'
     The webapp will automatically serve this content at:
     http://localhost:<port>/react-ui/index.html
    */
    from("src/main/frontend/dist") {
        into("META-INF/resources/haiku-ui")
    }
}
```

This setup ensures that your frontend is built and packaged automatically into the final JAR.

Note: Check if the project was built properly with:

```bash
jar -tf haiku-ui/build/libs/haiku-ui.jar
META-INF/
META-INF/MANIFEST.MF
META-INF/resources/
META-INF/resources/haiku-ui/
META-INF/resources/haiku-ui/index.html
META-INF/resources/haiku-ui/vite.svg
META-INF/resources/haiku-ui/assets/
META-INF/resources/haiku-ui/assets/react-CHdo91hT.svg
META-INF/resources/haiku-ui/assets/index-D8b4DHJx.css
META-INF/resources/haiku-ui/assets/index-Ce_lYCZ8.js
```


### 4. Serve the WebJar in a Spring Boot Application

See: [springboot-minimal.md](springboot-minimal.md)

In your Spring Boot app:

1. Add the WebJar module as a dependency (if it's published separately).
2. Start the application and access the React app via:

```
http://localhost:<port>/haiku-ui/index.html
```

You can optionally declare a controller to expose the WebJar under a custom route.


```kotlin
package com.braveinnov.haiku.app.configuration

import org.springframework.stereotype.Controller
import org.springframework.web.bind.annotation.GetMapping

@Controller
class WebjarForwardController {

    @GetMapping("/haiku/**")
    fun forwardToFlowUI(): String = "forward:/haiku-ui/index.html"

}
```

> 💡 Tip: If you use a controller to serve from /haiku/**, make sure the vite.config.js base is set to /haiku-ui/. Otherwise, the browser won’t resolve asset paths correctly.