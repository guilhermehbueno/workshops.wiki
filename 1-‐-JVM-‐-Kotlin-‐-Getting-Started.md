# 🛠️ Introduction

This guide walks you through setting up your Kotlin development environment using [SDKMAN!](https://sdkman.io), a tool that makes it easy to install and manage parallel versions of multiple SDKs.

## ✅ Tools we'll install:
- **SDKMAN!** – Version manager for JVM tools
- **JDK** – Java Development Kit (required for Kotlin and Gradle)
- **Kotlin** – Programming language
- **Gradle** – Build automation tool

---

## ☁️ Install SDKMAN!

SDKMAN! allows you to easily install and switch between multiple versions of Java, Kotlin, Gradle, and more.

```bash
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk help
```

🔗 More info: [https://sdkman.io](https://sdkman.io)

---

## ☕ Install the JDK (Java Development Kit)

The JDK is required to compile and run Kotlin and Java programs.

```bash
sdk install java
java --version
echo $JAVA_HOME
```

📜 *Tip:* If you want a specific vendor/version, you can run `sdk list java` to see available options.

> **About `JAVA_HOME`**:
> This environment variable points to the currently active JDK. When you run:
> ```bash
> sdk use java <version>
> ```
> it sets `JAVA_HOME` **only for the current terminal session**.
>
> When you run:
> ```bash
> sdk default java <version>
> ```
> it sets that version as the default **for all future terminal sessions**.

---

## 🐘 Install Gradle

Gradle is used to build and manage Kotlin and Java projects.

```bash
sdk install gradle
gradle --version
```

📜 *Tip:* You can check available versions with `sdk list gradle`

---

## 🧬 Install Kotlin

This installs the Kotlin command-line compiler (`kotlinc`) and scripting support.

```bash
sdk install kotlin
kotlin --version
echo $KOTLIN_HOME
```

📜 *Note:* `kotlin` is used to run scripts and REPL, while `kotlinc` compiles `.kt` files.

> **About `KOTLIN_HOME`**:
> This environment variable points to the active Kotlin version.
> - `sdk use kotlin <version>` changes it **temporarily** in your current shell.
> - `sdk default kotlin <version>` changes it **persistently** across terminal sessions.

---

✅ Once all tools are installed, you can start creating and building Kotlin projects with Gradle!

