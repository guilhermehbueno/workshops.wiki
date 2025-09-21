# Spring Data JPA Workshop — Complete Step-by-Step Guide

Welcome to the **Hibernate Batching Workshop**! This guide will take you from zero to a fully functional project demonstrating Hibernate JDBC batching with different ID generation strategies.

By the end of this workshop, you'll have built a comprehensive testing suite that **proves when and why** Hibernate batching works (or doesn't work).

---

## 🎯 Learning Goals

* **Understand** Hibernate JDBC batching and when it applies
* **Configure** batching correctly (`hibernate.jdbc.batch_size`, `order_inserts`, `order_updates`)
* **Observe** batching behavior with Datasource-Proxy monitoring
* **Compare** IDENTITY vs SEQUENCE vs Assigned ID strategies
* **Build** a complete test suite to verify batching effectiveness

---

## 🚀 Workshop Overview

We'll build this step by step:

1. **Project Setup** - Create Spring Boot project with dependencies
2. **Database Configuration** - Set up PostgreSQL with Testcontainers
3. **Entity Models** - Create entities with different ID strategies
4. **Repository Layer** - Spring Data JPA repositories
5. **Batch Monitoring** - Datasource-proxy observability system
6. **Test Infrastructure** - Base test class with optimal configuration
7. **Batch Tests** - Comprehensive test suite for each strategy
8. **Verification** - Run tests and analyze results

Let's begin!

## 📋 Prerequisites

Before starting, ensure you have:
- **Java 17+** installed
- **Your favorite IDE** (IntelliJ IDEA recommended)
- **Docker** running (for Testcontainers)
- **Basic knowledge** of Spring Boot and JPA

---

## 🛠️ Step 1: Project Setup

### 1.1 Create the Project Structure

Create a new directory and set up the Gradle project:

```bash
mkdir springboot-jpa-hibernate-workshop
cd springboot-jpa-hibernate-workshop

# Create Gradle wrapper files
mkdir gradle
mkdir gradle/wrapper
mkdir app
mkdir app/src
mkdir app/src/main
mkdir app/src/main/kotlin
mkdir app/src/main/resources
mkdir app/src/test
mkdir app/src/test/kotlin
mkdir app/src/test/resources
mkdir docs
```

### 1.2 Root Configuration Files

Create `settings.gradle.kts`:
```kotlin
rootProject.name = "springboot-jpa-hibernate-workshop"
include("app")
```

Create `build.gradle.kts` (empty file):
```kotlin
// Root build file - empty for this workshop
```

Create `gradlew` and `gradlew.bat` (download from [Gradle releases](https://gradle.org/releases/) or use IDE to generate).

### 1.3 App Module Configuration

Create `app/build.gradle.kts`:
```kotlin
plugins {
    kotlin("jvm") version "1.9.20"
    id("org.springframework.boot") version "3.4.4"
    id("io.spring.dependency-management") version "1.1.7"
    application
}

repositories {
    mavenCentral()
}

dependencies {
    // Kotlin
    implementation(kotlin("stdlib"))
    implementation("org.jetbrains.kotlin:kotlin-reflect")
    
    // Spring Boot
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    
    // Database
    runtimeOnly("org.postgresql:postgresql")
    
    // Testing
    testImplementation(kotlin("test"))
    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testImplementation("org.testcontainers:junit-jupiter:1.20.4")
    testImplementation("org.testcontainers:postgresql:1.20.4")
    
    // Batch monitoring
    testImplementation("com.github.gavlyukovskiy:p6spy-spring-boot-starter:1.12.0")
    testImplementation("com.github.gavlyukovskiy:datasource-proxy-spring-boot-starter:1.12.0")
}

application {
    mainClass.set("com.example.workshop.jpa.ApplicationKt")
}

tasks.test {
    systemProperty("java.util.logging.config.file", "src/test/resources/jul.properties")
    forkEvery = 1
    useJUnitPlatform()
}
```

---

## 🗃️ Step 2: Database Configuration

### 2.1 Application Configuration

Create `app/src/main/resources/application.yml`:
```yaml
spring:
  jpa:
    properties:
      # Core batching settings
      hibernate.jdbc.batch_size: 25
      hibernate.order_inserts: true
      hibernate.order_updates: true
      hibernate.jdbc.batch_versioned_data: true
      
      # Optional optimizations
      hibernate.id.optimizer.pooled.preferred: pooled-lo
      hibernate.generate_statistics: true
      
    hibernate:
      ddl-auto: create-drop
      
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5

logging:
  level:
    net.ttddyy.dsproxy.listener: INFO
    org.hibernate.SQL: INFO
```

### 2.2 Test Logging Configuration

Create `app/src/test/resources/jul.properties`:
```properties
# Configure Java Util Logging for tests
handlers=java.util.logging.ConsoleHandler
.level=INFO

# Reduce Testcontainers noise
org.testcontainers.level=WARN
com.github.dockerjava.level=WARN

# Show important SQL info
net.ttddyy.dsproxy.listener.level=INFO
```

---

## 🏗️ Step 3: Entity Models

Create the directory structure:
```bash
mkdir -p app/src/main/kotlin/com/example/workshop/jpa/model
```

### 3.1 Base User Entity (Optional)

Create `app/src/main/kotlin/com/example/workshop/jpa/model/User.kt`:
```kotlin
package com.example.workshop.jpa.model

import jakarta.persistence.*

@Entity @Table(name = "users")
class User(
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    var id: Long = 0,
    @Column(nullable = false) var name: String = "",
    @Column(nullable = false) var email: String = ""
)
```

### 3.2 IDENTITY Strategy Entity

Create `app/src/main/kotlin/com/example/workshop/jpa/model/UserIdentity.kt`:
```kotlin
package com.example.workshop.jpa.model

import jakarta.persistence.*

@Entity @Table(name = "users_identity")
class UserIdentity(
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    var id: Long = 0,
    @Column(nullable = false) var name: String = "",
    @Column(nullable = false) var email: String = ""
)
```

### 3.3 SEQUENCE Strategy Entity

Create `app/src/main/kotlin/com/example/workshop/jpa/model/UserSequence.kt`:
```kotlin
package com.example.workshop.jpa.model

import jakarta.persistence.*

@Entity @Table(name = "users_sequence")
@SequenceGenerator(name = "user_seq_seq", sequenceName = "user_seq_seq", allocationSize = 50)
class UserSequence(
    @Id @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "user_seq_seq")
    var id: Long = 0,
    @Column(nullable = false) var name: String = "",
    @Column(nullable = false) var email: String = "",
)
```

### 3.4 Assigned ID Entity

Create `app/src/main/kotlin/com/example/workshop/jpa/model/UserAssigned.kt`:
```kotlin
package com.example.workshop.jpa.model

import jakarta.persistence.*

@Entity @Table(name = "users_assigned")
class UserAssigned(
    @Id var id: Long = 0,
    @Column(nullable = false) var name: String = "",
    @Column(nullable = false) var email: String = ""
)
```

---

## 📊 Step 4: Repository Layer

Create the repository directory:
```bash
mkdir -p app/src/main/kotlin/com/example/workshop/jpa/repository
```

### 4.1 Main Repository

Create `app/src/main/kotlin/com/example/workshop/jpa/repository/UserRepository.kt`:
```kotlin
package com.example.workshop.jpa.repository

import com.example.workshop.jpa.model.User
import org.springframework.data.jpa.repository.JpaRepository
import org.springframework.stereotype.Repository

@Repository
interface UserRepository : JpaRepository<User, Long> {
    fun findByEmail(email: String): User?
}
```

### 4.2 Specific Repository Types

Create `app/src/main/kotlin/com/example/workshop/jpa/repository/Repos.kt`:
```kotlin
package com.example.workshop.jpa.repository

import com.example.workshop.jpa.model.*
import org.springframework.data.jpa.repository.JpaRepository
import org.springframework.stereotype.Repository

@Repository
interface UserIdentityRepo : JpaRepository<UserIdentity, Long>

@Repository 
interface UserSequenceRepo : JpaRepository<UserSequence, Long>

@Repository
interface UserAssignedRepo : JpaRepository<UserAssigned, Long>
```

---

## 🔍 Step 5: Batch Monitoring System

This is the key to observing batching behavior. Create the support directory:
```bash
mkdir -p app/src/test/kotlin/com/example/workshop/jpa/repository/support
```

### 5.1 SQL Operation Types

Create `app/src/test/kotlin/com/example/workshop/jpa/repository/support/SqlOp.kt`:
```kotlin
package com.example.workshop.jpa.repository.support

enum class SqlOp {
    INSERT, UPDATE, DELETE, OTHER
}
```

### 5.2 Batch Capture Storage

Create `app/src/test/kotlin/com/example/workshop/jpa/repository/support/BatchCapture.kt`:
```kotlin
package com.example.workshop.jpa.repository.support

object BatchCapture {
    val insertBatches = mutableListOf<Int>()
    val updateBatches = mutableListOf<Int>()
    val deleteBatches = mutableListOf<Int>()

    // For single multi-row INSERT statements (driver-rewritten or app-generated)
    val multiRowInsertGroups = mutableListOf<Int>()
    // Optional: keep raw SQL statements if you want to inspect later
    val statements = mutableListOf<String>()

    fun reset() {
        insertBatches.clear()
        updateBatches.clear()
        deleteBatches.clear()
        multiRowInsertGroups.clear()
        statements.clear()
    }
}
```

### 5.3 Batch Detection Listener

Create `app/src/test/kotlin/com/example/workshop/jpa/repository/support/CaptureBatchListener.kt`:
```kotlin
package com.example.workshop.jpa.repository.support

import net.ttddyy.dsproxy.ExecutionInfo
import net.ttddyy.dsproxy.QueryInfo
import net.ttddyy.dsproxy.listener.QueryExecutionListener

class CaptureBatchListener : QueryExecutionListener {
    override fun beforeQuery(execInfo: ExecutionInfo, queries: MutableList<QueryInfo>) {}

    override fun afterQuery(execInfo: ExecutionInfo, queries: MutableList<QueryInfo>) {
        if (queries.isEmpty()) return
        val raw = queries.first().query ?: return
        val sql = raw.trimStart()
        val lower = sql.lowercase()

        fun opOf(): SqlOp = when {
            lower.startsWith("insert") -> SqlOp.INSERT
            lower.startsWith("update") -> SqlOp.UPDATE
            lower.startsWith("delete") -> SqlOp.DELETE
            else -> SqlOp.OTHER
        }

        // A) True JDBC batch (addBatch/executeBatch)
        if (execInfo.isBatch) {
            when (opOf()) {
                SqlOp.INSERT -> BatchCapture.insertBatches += execInfo.batchSize
                SqlOp.UPDATE -> BatchCapture.updateBatches += execInfo.batchSize
                SqlOp.DELETE -> BatchCapture.deleteBatches += execInfo.batchSize
                else -> Unit
            }
            return
        }

        // B) Single multi-row INSERT (driver rewrote the batch or app built it)
        //    Count VALUES groups:  insert ... values (...),(...),(...)
        if (lower.startsWith("insert")) {
            val valuesIdx = lower.indexOf("values")
            if (valuesIdx >= 0) {
                val valuesPart = sql.substring(valuesIdx + "values".length)
                val groups = valuesPart.count { it == '(' }
                if (groups > 1) { // >1 means multi-row
                    BatchCapture.multiRowInsertGroups += groups
                    BatchCapture.statements += raw
                    return
                }
            }
        }

        // C) Single-statement DELETE with IN-list fan-out (not JDBC batch, but still grouped work)
        //    e.g. delete from users where id in (?, ?, ?, ...)
        if (lower.startsWith("delete") && lower.contains(" in (")) {
            // Count placeholders/values heuristically by counting '(' after " in " and commas inside
            val inIdx = lower.indexOf(" in (")
            if (inIdx >= 0) {
                val afterIn = sql.substring(inIdx + 4) // starts with " ("
                val parenStart = afterIn.indexOf('(')
                val parenEnd = afterIn.indexOf(')', startIndex = parenStart + 1)
                if (parenStart >= 0 && parenEnd > parenStart) {
                    val inside = afterIn.substring(parenStart + 1, parenEnd)
                    val count = if (inside.isBlank()) 0 else inside.count { it == ',' } + 1
                    // Not a JDBC batch, but useful if you want to assert grouped deletes
                    BatchCapture.deleteBatches += count
                    BatchCapture.statements += raw
                }
            }
        }
    }
}
```

### 5.4 Datasource Proxy Configuration

Create `app/src/test/kotlin/com/example/workshop/jpa/repository/support/DsProxyListeners.kt`:
```kotlin
package com.example.workshop.jpa.repository.support

import net.ttddyy.dsproxy.listener.logging.SLF4JLogLevel
import net.ttddyy.dsproxy.support.ProxyDataSourceBuilder
import org.springframework.boot.test.context.TestConfiguration
import org.springframework.context.annotation.Bean
import org.springframework.context.annotation.Primary
import javax.sql.DataSource

@TestConfiguration
class DsProxyListeners {

    @Bean
    @Primary
    fun dataSource(actualDataSource: DataSource): DataSource {
        return ProxyDataSourceBuilder.create(actualDataSource)
            .name("BatchCaptureDS")
            .listener(CaptureBatchListener())
            .logQueryBySlf4j(SLF4JLogLevel.INFO)
            .multiline()
            .build()
    }
}
```

---

## 🧪 Step 6: Test Infrastructure

### 6.1 Base Test Class

Create `app/src/test/kotlin/com/example/workshop/jpa/repository/BaseBatchTest.kt`:
```kotlin
package com.example.workshop.jpa.repository

import com.example.workshop.jpa.repository.support.BatchCapture
import com.example.workshop.jpa.repository.support.DsProxyListeners
import org.junit.jupiter.api.BeforeEach
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest
import org.springframework.context.annotation.Import
import org.springframework.test.context.DynamicPropertyRegistry
import org.springframework.test.context.DynamicPropertySource
import org.testcontainers.containers.PostgreSQLContainer
import org.testcontainers.junit.jupiter.Container
import org.testcontainers.junit.jupiter.Testcontainers

@DataJpaTest(properties = ["spring.test.database.replace=NONE"])
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Testcontainers
@Import(DsProxyListeners::class)
abstract class BaseBatchTest {
    companion object {
        @Container
        @JvmStatic
        val postgres = PostgreSQLContainer("postgres:16").apply {
            withDatabaseName("testdb"); withUsername("test"); withPassword("test")
        }

        @JvmStatic
        @DynamicPropertySource
        fun props(reg: DynamicPropertyRegistry) {
            reg.add("spring.datasource.url") { postgres.jdbcUrl + "?reWriteBatchedInserts=true" }
            reg.add("spring.datasource.username", postgres::getUsername)
            reg.add("spring.datasource.password", postgres::getPassword)

            reg.add("spring.jpa.hibernate.ddl-auto") { "create-drop" }
            reg.add("spring.jpa.properties.hibernate.jdbc.batch_size") { "25" }
            reg.add("spring.jpa.properties.hibernate.order_inserts") { "true" }
            reg.add("spring.jpa.properties.hibernate.order_updates") { "true" }
            reg.add("spring.jpa.properties.hibernate.jdbc.batch_versioned_data") { "true" }
            // Optional (SEQUENCE case): pooled optimizer preference
            reg.add("spring.jpa.properties.hibernate.id.optimizer.pooled.preferred") { "pooled-lo" }
        }
    }

    @BeforeEach
    fun resetCapture() = BatchCapture.reset()
}
```

---

## 🎯 Step 7: Batch Tests

Now create the actual test classes that demonstrate batching behavior.

### 7.1 SEQUENCE Strategy Test (Should Batch)

Create `app/src/test/kotlin/com/example/workshop/jpa/repository/UserSequenceBatchTest.kt`:
```kotlin
package com.example.workshop.jpa.repository

import com.example.workshop.jpa.model.UserSequence
import com.example.workshop.jpa.repository.support.BatchCapture
import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Test
import org.springframework.beans.factory.annotation.Autowired

class UserSequenceBatchTest @Autowired constructor(
    private val repo: UserSequenceRepo
) : BaseBatchTest() {

    @Test
    fun `SEQUENCE enables batched inserts`() {
        val users = (1..53).map { i -> UserSequence(name = "U$i", email = "u$i@example.com") }
        repo.saveAll(users)
        repo.flush()

        val batches = if (BatchCapture.insertBatches.isNotEmpty())
            BatchCapture.insertBatches
        else
            BatchCapture.multiRowInsertGroups

        assertEquals(listOf(25, 25, 3), batches, "Unexpected insert batching: $batches")
    }
}
```

### 7.2 IDENTITY Strategy Test (Should NOT Batch)

Create `app/src/test/kotlin/com/example/workshop/jpa/repository/UserIdentityBatchTest.kt`:
```kotlin
package com.example.workshop.jpa.repository

import com.example.workshop.jpa.model.UserIdentity
import com.example.workshop.jpa.repository.support.BatchCapture
import org.junit.jupiter.api.Assertions.*
import org.junit.jupiter.api.Test
import org.springframework.beans.factory.annotation.Autowired

class UserIdentityBatchTest @Autowired constructor(
    private val repo: UserIdentityRepo
) : BaseBatchTest() {

    @Test
    fun `IDENTITY prevents batched inserts`() {
        val users = (1..53).map { i -> UserIdentity(name = "U$i", email = "u$i@example.com") }
        repo.saveAll(users)
        repo.flush()

        // IDENTITY strategy should NOT produce any batches
        assertTrue(BatchCapture.insertBatches.isEmpty(), 
            "IDENTITY should not batch, but got: ${BatchCapture.insertBatches}")
        assertTrue(BatchCapture.multiRowInsertGroups.isEmpty(),
            "IDENTITY should not produce multi-row inserts, but got: ${BatchCapture.multiRowInsertGroups}")
    }
}
```

### 7.3 Assigned ID Strategy Test (Should Batch)

Create `app/src/test/kotlin/com/example/workshop/jpa/repository/UserAssignedBatchTest.kt`:
```kotlin
package com.example.workshop.jpa.repository

import com.example.workshop.jpa.model.UserAssigned
import com.example.workshop.jpa.repository.support.BatchCapture
import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Test
import org.springframework.beans.factory.annotation.Autowired

class UserAssignedBatchTest @Autowired constructor(
    private val repo: UserAssignedRepo
) : BaseBatchTest() {

    @Test
    fun `assigned IDs enable batched inserts`() {
        val users = (1..53).map { i -> UserAssigned(id = i.toLong(), name = "U$i", email = "u$i@example.com") }
        repo.saveAll(users)
        repo.flush()

        val batches = if (BatchCapture.insertBatches.isNotEmpty())
            BatchCapture.insertBatches
        else
            BatchCapture.multiRowInsertGroups

        assertEquals(listOf(25, 25, 3), batches, "Unexpected insert batching: $batches")
    }
}
```

### 7.4 Update Batching Test

Create `app/src/test/kotlin/com/example/workshop/jpa/repository/UserRepositoryUpdateBatchTest.kt`:
```kotlin
package com.example.workshop.jpa.repository

import com.example.workshop.jpa.model.UserSequence
import com.example.workshop.jpa.repository.support.BatchCapture
import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Test
import org.springframework.beans.factory.annotation.Autowired

class UserRepositoryUpdateBatchTest @Autowired constructor(
    private val repo: UserSequenceRepo
) : BaseBatchTest() {

    @Test
    fun `updates are batched regardless of ID strategy`() {
        // First, create users
        val users = (1..53).map { i -> UserSequence(name = "U$i", email = "u$i@example.com") }
        val savedUsers = repo.saveAll(users)
        repo.flush()
        
        // Reset capture to focus on updates only
        BatchCapture.reset()
        
        // Modify all users
        savedUsers.forEach { it.name = it.name + "-updated" }
        
        // Save updates
        repo.saveAll(savedUsers)
        repo.flush()

        // Verify updates were batched
        assertEquals(listOf(25, 25, 3), BatchCapture.updateBatches, 
            "Expected update batching: [25, 25, 3], but got: ${BatchCapture.updateBatches}")
    }
}
```

### 7.5 Basic Repository Test

Create `app/src/test/kotlin/com/example/workshop/jpa/repository/UserRepositoryTest.kt`:
```kotlin
package com.example.workshop.jpa.repository

import com.example.workshop.jpa.model.User
import org.junit.jupiter.api.Assertions.*
import org.junit.jupiter.api.Test
import org.springframework.beans.factory.annotation.Autowired

class UserRepositoryTest @Autowired constructor(
    private val repo: UserRepository
) : BaseBatchTest() {

    @Test
    fun `basic repository operations work`() {
        val user = User(name = "John Doe", email = "john@example.com")
        val saved = repo.save(user)
        
        assertNotNull(saved.id)
        assertEquals("John Doe", saved.name)
        
        val found = repo.findByEmail("john@example.com")
        assertNotNull(found)
        assertEquals("John Doe", found?.name)
    }
}
```

---

## 🏃 Step 8: Application Entry Point

Create `app/src/main/kotlin/com/example/workshop/jpa/Application.kt`:
```kotlin
package com.example.workshop.jpa

import org.springframework.boot.autoconfigure.SpringBootApplication
import org.springframework.boot.runApplication

@SpringBootApplication
class Application

fun main(args: Array<String>) {
    runApplication<Application>(*args)
}
```

---

## ✅ Step 9: Verification and Testing

### 9.1 Run All Tests

Now let's verify everything works:

```bash
# Build and run all tests
./gradlew clean :app:test

# Run only batch tests with verbose output
./gradlew :app:test --tests "*BatchTest" -i

# Run specific test class
./gradlew :app:test --tests "*UserSequenceBatchTest"
```

### 9.2 Expected Results

When you run the tests, you should see these results:

#### ✅ UserSequenceBatchTest - PASSES
```
Expected: [25, 25, 3]
Actual: [25, 25, 3]
✅ Test passed - SEQUENCE strategy enables batching
```

#### ✅ UserIdentityBatchTest - PASSES  
```
Expected: No batches
Actual: No batches
✅ Test passed - IDENTITY strategy prevents batching
```

#### ✅ UserAssignedBatchTest - PASSES
```
Expected: [25, 25, 3]  
Actual: [25, 25, 3]
✅ Test passed - Assigned IDs enable batching
```

#### ✅ UserRepositoryUpdateBatchTest - PASSES
```
Expected: [25, 25, 3]
Actual: [25, 25, 3]  
✅ Test passed - Updates are batched regardless of ID strategy
```

### 9.3 Understanding the Numbers

The test results `[25, 25, 3]` mean:
- **First batch**: 25 INSERT statements executed together
- **Second batch**: 25 INSERT statements executed together  
- **Third batch**: 3 remaining INSERT statements executed together
- **Total**: 53 entities saved with only 3 database round-trips!

Compare this to IDENTITY strategy:
- **53 individual statements**: Each INSERT requires immediate ID feedback
- **53 database round-trips**: No batching possible

### 9.4 Observe SQL Logging

In the test output, look for logging like this:

```sql
-- SEQUENCE Strategy (Batched)
Batch executed: size=25, time=15ms
INSERT INTO users_sequence (name, email, id) VALUES (?, ?, ?), (?, ?, ?), ... (25 rows)

-- IDENTITY Strategy (Individual)  
Single executed: time=2ms
INSERT INTO users_identity (name, email) VALUES (?, ?) RETURNING id
Single executed: time=2ms
INSERT INTO users_identity (name, email) VALUES (?, ?) RETURNING id
... (53 individual statements)
```

---

## 🎓 Step 10: Understanding What You've Built

### Key Components Summary

| Component | Purpose | Key Learning |
|-----------|---------|--------------|
| **Entity Models** | Demonstrate different ID strategies | IDENTITY vs SEQUENCE vs Assigned impact on batching |
| **BatchCapture** | Monitor SQL execution | Real-time batch size measurement |
| **CaptureBatchListener** | Intercept database calls | Distinguish batched vs individual statements |
| **BaseBatchTest** | Common test setup | Optimal Hibernate configuration for batching |
| **Test Classes** | Verify batching behavior | Prove when batching works and when it doesn't |

### Configuration Impact

The critical settings that enable batching:

```yaml
hibernate.jdbc.batch_size: 25        # Max statements per batch
hibernate.order_inserts: true        # Group identical INSERTs  
hibernate.order_updates: true        # Group identical UPDATEs
reWriteBatchedInserts: true          # PostgreSQL driver optimization
```

### ID Strategy Decision Matrix

| Use Case | Recommended Strategy | Reason |
|----------|---------------------|---------|
| **High-volume inserts** | SEQUENCE or Assigned | Enables batching for performance |
| **Simple CRUD apps** | IDENTITY | Simpler setup, performance less critical |
| **Distributed systems** | Assigned (UUIDs) | Application controls uniqueness |
| **Legacy database** | IDENTITY | Often required by existing schema |

---

## 🚀 Step 11: Next Steps and Experiments

### 11.1 Try Different Batch Sizes

Experiment with different batch sizes to see the performance impact:

```bash
# Test with batch size 10
./gradlew :app:test -Dspring.jpa.properties.hibernate.jdbc.batch_size=10

# Test with batch size 50
./gradlew :app:test -Dspring.jpa.properties.hibernate.jdbc.batch_size=50

# Test with batch size 100
./gradlew :app:test -Dspring.jpa.properties.hibernate.jdbc.batch_size=100
```

### 11.2 Add Performance Benchmarks

Create a new test to measure actual performance differences:

```kotlin
@Test
fun `benchmark batching vs non-batching performance`() {
    val entityCount = 10000
    
    // Test without batching
    val nonBatchTime = measureTimeMillis {
        val users = (1..entityCount).map { UserIdentity(name = "U$it", email = "u$it@test.com") }
        identityRepo.saveAll(users)
        identityRepo.flush()
    }
    
    // Test with batching  
    val batchTime = measureTimeMillis {
        val users = (1..entityCount).map { UserSequence(name = "U$it", email = "u$it@test.com") }
        sequenceRepo.saveAll(users)
        sequenceRepo.flush()
    }
    
    println("Non-batching time: ${nonBatchTime}ms")
    println("Batching time: ${batchTime}ms")
    println("Performance improvement: ${nonBatchTime.toDouble() / batchTime}x")
}
```

### 11.3 Explore Advanced Scenarios

1. **Mixed Entity Types**: What happens when you batch different entities?
2. **Large Datasets**: How does performance scale with 100k+ entities?
3. **Complex Relationships**: How do @OneToMany relationships affect batching?
4. **Bulk Operations**: When should you use JPQL bulk updates instead?

### 11.4 Production Considerations

Before using in production:

1. **Load Testing**: Verify performance improvements under realistic load
2. **Memory Monitoring**: Ensure large batches don't cause OOM issues
3. **Transaction Boundaries**: Plan optimal transaction scope for your use case
4. **Error Handling**: Consider partial failure scenarios in batches
5. **Monitoring**: Set up metrics to track batch effectiveness

---

## 📚 Additional Resources

### Hibernate Documentation
- [Hibernate Batching Guide](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#batch)
- [ID Generation Strategies](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#identifiers)

### Spring Data JPA  
- [Spring Data JPA Reference](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
- [Batch Processing with Spring](https://spring.io/guides/gs/batch-processing/)

### Database-Specific Optimization
- [PostgreSQL Batch Insert Optimization](https://jdbc.postgresql.org/documentation/use/#batch-insert)
- [MySQL Batch Processing](https://dev.mysql.com/doc/connector-j/en/connector-j-usagenotes-batch.html)

---

## 🎯 Workshop Summary

Congratulations! You've successfully built a comprehensive Hibernate batching workshop that:

✅ **Demonstrates** why different ID strategies impact batching  
✅ **Proves** batching effectiveness through measurable tests  
✅ **Provides** production-ready configuration patterns  
✅ **Includes** sophisticated monitoring and observability  
✅ **Teaches** fundamental performance optimization concepts  

You now have both the knowledge and the tools to optimize database performance in your own applications using Hibernate batching techniques.

**Key Takeaway**: The choice of ID generation strategy has a profound impact on your application's database performance. Choose wisely based on your specific requirements!

---

## Hibernate Batching Essentials (Reference)

* `hibernate.jdbc.batch_size`: max statements per JDBC batch (e.g., 25). No batching if `0` or missing.
* `hibernate.order_inserts=true`: sorts inserts by entity/PK to maximize same-SQL grouping.
* `hibernate.order_updates=true`: reorders updates similarly.
* **IDENTITY** inserts are **not batchable** (per-row key retrieval); **SEQUENCE** and **assigned IDs** are batchable.
* JDBC driver support matters (e.g., PostgreSQL benefits from `reWriteBatchedInserts=true`).

### Quick config (test scope)

`app/src/main/resources/application.yaml`

```yaml
spring:
  jpa:
    properties:
      hibernate.jdbc.batch_size: 25
      hibernate.order_inserts: true
      hibernate.order_updates: true
      # optional
      hibernate.generate_statistics: true
  datasource:
    hikari:
      maximum-pool-size: 5
      minimum-idle: 0
      # Postgres-only optimization
      data-source-properties:
        reWriteBatchedInserts: true
logging:
  level:
    net.ttddyy.dsproxy.listener: INFO
    com.zaxxer.hikari: INFO
    org.hibernate.SQL: INFO
```

> **Env var form (Postgres):** `SPRING_DATASOURCE_HIKARI_DATA_SOURCE_PROPERTIES_reWriteBatchedInserts=true`

---

## Observability with QueryExecutionListener

We wire **Datasource-Proxy** and a custom `QueryExecutionListener` to:

* count `INSERT`/`UPDATE` statements,
* detect batch boundaries and sizes,
* expose an API (`withBatchCapture { ... }`) to assert in tests.

Key pieces (already in `support/`):

* `DsProxyListeners.kt` — registers the proxy + listener.
* `CaptureBatchListener.kt` — accumulates events per test run.
* `BatchCapture.kt` / `SqlOp.kt` — fluent assertions.

**How we use it in tests:**

```kotlin
withBatchCapture { repo.saveAll(entities) }
assertBatch(op = SqlOp.INSERT) { hasTotalCount(50) }
```

---

## Testing the batching — why it matters

Batching reduces round-trips and can drastically cut insert/update time under load. The tests below make the behavior **observable** and **repeatable**, so you can prove effectiveness (or diagnose why batching didn’t happen).

---

## Batching Test Suite

### Expectations

| Entity         | ID Strategy       | Insert Batching | Update Batching | Reason                                   |
| -------------- | ----------------- | --------------- | --------------- | ---------------------------------------- |
| `UserIdentity` | `IDENTITY`        | ❌               | ✅               | per-row key gen prevents insert batching |
| `UserSequence` | `SEQUENCE`        | ✅               | ✅               | sequence pre-allocation enables batches  |
| `UserAssigned` | Assigned (no gen) | ✅               | ✅               | app-provided ids; Hibernate can batch    |

### Run commands

```bash
# 1) Clean & run all tests
./gradlew clean :app:test

# 2) Only batching tests (verbose)
./gradlew :app:test --tests "com.example.workshop.jpa.repository.*BatchTest" -i

# 3) Single class
./gradlew :app:test --tests "*UserSequenceBatchTest"

# 4) Force sequential classes if DB/pool contends
./gradlew :app:test -Djunit.jupiter.execution.parallel.mode.classes.default=same_thread

# 5) Crank up batch size temporarily
./gradlew :app:test -Dspring.jpa.properties.hibernate.jdbc.batch_size=50

# 6) (Postgres) enable batched inserts via env var
SPRING_DATASOURCE_HIKARI_DATA_SOURCE_PROPERTIES_reWriteBatchedInserts=true \
  ./gradlew :app:test

# 7) Inspect logs just for batches
./gradlew :app:test --tests "*BatchTest" -i | sed -n '/dsproxy\|Batch/p'
```

### Minimal test skeletons

**SEQUENCE — insert batching**

```kotlin
@DataJpaTest
class UserSequenceBatchTest(@Autowired val repo: UserRepository) : BaseBatchTest() {
    @Test
    fun `inserts are batched with sequence`() {
        val users = (1..50).map { UserSequence(name = "u$it", email = "u$it@example.com") }
        withBatchCapture { repo.saveAll(users) }
        assertBatch(op = SqlOp.INSERT) { hasTotalCount(50) }
    }
}
```

**IDENTITY — no insert batching**

```kotlin
@DataJpaTest
class UserIdentityBatchTest(@Autowired val repo: UserRepository) : BaseBatchTest() {
    @Test
    fun `inserts are NOT batched with identity`() {
        val users = (1..50).map { UserIdentity(name = "u$it", email = "u$it@example.com") }
        withBatchCapture { repo.saveAll(users) }
        assertNoBatch(op = SqlOp.INSERT)
    }
}
```

**Assigned ID — insert batching**

```kotlin
@DataJpaTest
class UserAssignedBatchTest(@Autowired val repo: UserRepository) : BaseBatchTest() {
    @Test
    fun `inserts are batched with assigned id`() {
        val users = (1..50).map { i -> UserAssigned(id = i.toLong(), name = "u$i", email = "u$i@example.com") }
        withBatchCapture { repo.saveAll(users) }
        assertBatch(op = SqlOp.INSERT) { hasTotalCount(50) }
    }
}
```

**Updates — all strategies**

```kotlin
@DataJpaTest
class UserRepositoryUpdateBatchTest(@Autowired val repo: UserRepository) : BaseBatchTest() {
    @Test
    fun `updates are batched`() {
        val saved = repo.saveAll((1..50).map { UserSequence(name = "u$it", email = "u$it@example.com") })
        saved.forEach { it.name = it.name + "-x" }
        withBatchCapture { repo.saveAll(saved) }
        assertBatch(op = SqlOp.UPDATE) { hasTotalCount(50) }
    }
}
```

---

## `order_inserts` & `order_updates` (what they do)

* **`order_inserts`**: sorts pending insert actions so Hibernate can group identical SQL (same table/columns) and fill batches up to `batch_size`.
* **`order_updates`**: reorders updates to maximize grouping; may slightly change execution order but not semantics.

---

## Notes on `Persistable`

You **don’t need** `Persistable` for these tests. Use it only when you assign IDs **and** need to tell Spring an entity is *new* despite having a non-null ID (to force `INSERT` and skip existence checks).

---

## Troubleshooting quick checks

* If you see `HikariPool - Connection is not available` during parallel tests, either increase pool size or run classes sequentially.
* Confirm your DB/driver supports batching (Postgres does; enable `reWriteBatchedInserts`).
* Ensure your entity changes actually trigger SQL (dirty checking). No change → no `UPDATE`.
