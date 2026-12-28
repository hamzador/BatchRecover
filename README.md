# BatchRecover

[![Maven Central](https://img.shields.io/maven-central/v/io.github.hamzador/batchrecover-spring-boot-starter)](https://central.sonatype.com/artifact/io.github.hamzador/batchrecover-spring-boot-starter/0.1.0)
[![Java 21+](https://img.shields.io/badge/Java-21%2B-orange)](docs/development.md)
[![Spring Boot 4.0.9](https://img.shields.io/badge/Spring%20Boot-4.0.9-brightgreen)](docs/starter.md)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue)](LICENSE)

**Capture. Correct. Replay.**

**Item-level recovery for Spring Batch applications.**

BatchRecover is an open-source Java library that enables developers to capture, correct and replay rejected batch records without reprocessing successfully completed items. It complements Spring Batch's existing skip, retry and job restart mechanisms rather than replacing them.

**Version 0.1.0 is available on [Maven Central](https://central.sonatype.com/artifact/io.github.hamzador/batchrecover-spring-boot-starter/0.1.0).**

## Why BatchRecover?

Imagine processing 10,000 customer records in a batch job. 9,950 records are successfully processed, but 50 are rejected because of invalid business data.

Why reprocess successful records when only the rejected records need recovery?

```mermaid
flowchart TD
    A["Spring Batch job — 10,000 records"] --> B["9,950 successful — no reprocessing"]
    A --> C["50 rejected — terminal processor skips"]
    subgraph BatchRecover
        D[Capture] --> E[Review and correct] --> F[Replay eligible records]
    end
    C --> D
    classDef success fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    classDef rejected fill:#fff3e0,stroke:#ef6c00,color:#7c2d12
    class B success
    class C rejected
```

BatchRecover provides a dedicated recovery lifecycle for rejected records while keeping business validation and replay logic under application control.

## Key features

- Item-level recovery without restarting the original job.
- Explicit, opt-in capture of terminal processor skips.
- Stable rejection identity, immutable original payload and correction history.
- Type-safe, application-defined recovery handlers.
- Configurable retry limits, lease-based claims and fenced recovery.
- Audit trail and optimistic locking.
- Bounded in-memory and durable JDBC storage.
- Opt-in Spring Boot auto-configuration.
- No mandatory web framework, ORM or database.

## Getting started

### Requirements

| Technology | Version |
| --- | --- |
| Java | 21+ |
| Spring Boot | 4.0.9 (tested) |
| Spring Batch | 6.0.6 (tested) |
| BatchRecover | 0.1.0 |

Other Spring Boot and Spring Batch versions are not certified.

### 1. Add the dependency

**Maven**

```xml
<dependency>
    <groupId>io.github.hamzador</groupId>
    <artifactId>batchrecover-spring-boot-starter</artifactId>
    <version>0.1.0</version>
</dependency>
```

**Gradle (Groovy DSL)**

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'io.github.hamzador:batchrecover-spring-boot-starter:0.1.0'
}
```

No additional Maven repository or local library build is required.

### 2. Enable BatchRecover

Configure your `application.yml`:

```yaml
batchrecover:
  enabled: true
  application-scope: customer-import
  storage:
    type: memory
```

In-memory storage is intended for bounded, single-JVM workloads. It is volatile and nontransactional: it does not share the original chunk's rollback or retain records after JVM exit. Use JDBC for durable, transaction-aware recovery.

### 3. Integrate with Spring Batch

Register a typed payload codec, recovery handler and skip listener, then attach the listener explicitly to your fault-tolerant step. Application-owned types and components are shown as placeholders:

```java
@Bean
Step customerImport(
        JobRepository jobRepository,
        PlatformTransactionManager transactionManager,
        SkipListener<CustomerInput, CustomerOutput> recoveryListener) {

    return new StepBuilder("customerImport", jobRepository)
            .<CustomerInput, CustomerOutput>chunk(100)
            .transactionManager(transactionManager)
            .reader(customerReader())
            .processor(customerProcessor())
            .writer(customerWriter())
            .faultTolerant()
            .skip(InvalidCustomerException.class)
            .skipLimit(100)
            .skipListener(recoveryListener)
            .build();
}
```

The application supplies a stable source occurrence identity, a safe versioned payload codec and a handler that revalidates and applies the intended business operation. Spring Batch remains responsible for original skip decisions.

See the [Spring Boot starter guide](docs/starter.md) for complete handler and listener registration.

### 4. Correct and replay rejected records

After the original job finishes and the application verifies the rejected records are safe to replay, review captured records, approve corrections and queue selected items for recovery. Inject `RecoveryStorage`, `RejectionService` and `BatchRecoverWorker`:

```java
var pending = storage.findPending("customer-import", 100);

// Select and authorize a rejection from pending; obtain approvedPayload
// (a ReplayPayload) through application-owned business review.
var corrected = rejectionService.correct(
        selected.id(),
        selected.version(),
        approvedPayload,
        "operator",
        "Approved correction"
);

rejectionService.queue(
        corrected.id(),
        corrected.version(),
        "operator",
        "Approved replay"
);

var result = worker.runOnce();
```

The worker processes at most one eligible queued record, not necessarily the specific record just queued. Schedule bounded polling outside transactions in the host, with backoff; the library does not automatically start workers. See the [quick start](docs/quickstart.md) for correction rules and troubleshooting.

## Storage options

| Storage | Tested version | Persistent |
| --- | --- | --- |
| In-memory | Java 21 | No |
| PostgreSQL | 16 | Yes |
| MySQL | 8.4 | Yes |
| Oracle Free | 23 | Yes |
| H2 (native) | 2.4 | Yes |

For JDBC storage, also add:

```xml
<dependency>
    <groupId>io.github.hamzador</groupId>
    <artifactId>batchrecover-storage-jdbc</artifactId>
    <version>0.1.0</version>
</dependency>
```

```yaml
batchrecover:
  enabled: true
  application-scope: customer-import
  storage:
    type: jdbc
    dialect: auto
```

Provide the appropriate JDBC driver, DataSource and the same compatible `JdbcTransactionManager` for the chunk, storage and local replay writes. Apply both V1 and V2 migrations explicitly before enabling the starter. No automatic migration or fallback to memory is performed.

See [storage capabilities](docs/storage.md) and [SQL dialects and migration generation](docs/sql-dialects.md).

## Available modules

| Module | Purpose |
| --- | --- |
| [batchrecover-core](https://central.sonatype.com/artifact/io.github.hamzador/batchrecover-core/0.1.0) | Recovery domain and engine |
| [batchrecover-spring-batch](https://central.sonatype.com/artifact/io.github.hamzador/batchrecover-spring-batch/0.1.0) | Spring Batch integration |
| [batchrecover-spring-boot-starter](https://central.sonatype.com/artifact/io.github.hamzador/batchrecover-spring-boot-starter/0.1.0) | Auto-configuration |
| [batchrecover-storage-memory](https://central.sonatype.com/artifact/io.github.hamzador/batchrecover-storage-memory/0.1.0) | Bounded in-memory storage |
| [batchrecover-storage-jdbc](https://central.sonatype.com/artifact/io.github.hamzador/batchrecover-storage-jdbc/0.1.0) | Persistent JDBC storage |

All five library modules are available on Maven Central under `io.github.hamzador`.

## Examples

Explore the standalone consumer applications:

- In-memory CSV import and recovery.
- PostgreSQL-backed CSV import and recovery.

Both use the real starter and demonstrate targeted replay without restarting the original job. The standalone examples resolve BatchRecover directly from Maven Central.

[Browse and run the examples](consumer-examples/README.md).

## Current scope and limitations

BatchRecover 0.1.0 focuses on processor skips in explicitly enrolled sequential chunk-oriented steps.

- Read and write skips, remote/partitioned steps, cross-database transactions and Spring Batch 5.2 compatibility are outside the current release scope.
- Recovery handlers remain responsible for business validation and safe handling of effects. Exactly-once external side effects are not guaranteed.
- The host application owns authorization, payload protection, retention and worker scheduling. No web UI or REST API is included.

## Documentation

- [Quick start and troubleshooting](docs/quickstart.md)
- [Spring Boot starter and configuration](docs/starter.md)
- [Java API and extension guide](docs/api.md)
- [Architecture and technical specification](docs/architecture.md)
- [Spring Batch adapter](docs/spring-batch-adapter.md)
- [Recovery engine](docs/recovery-engine.md)
- [Storage capabilities and SQL dialects](docs/storage.md)
- [Quality, testing and benchmarks](docs/quality.md)
- [Roadmap](docs/roadmap.md)
- [Release notes for 0.1.0](docs/release-notes-0.1.0.md) and [changelog](CHANGELOG.md)

## Building from source

```bash
git clone https://github.com/hamzador/BatchRecover.git
cd BatchRecover
./mvnw -B clean verify
```

Java 21 and Docker are required for the full verification suite. Run `./mvnw test` for unit tests. See [development setup](docs/development.md).

## Contributing

Contributions, bug reports and feature requests are welcome.

Please read the [contribution guidelines](CONTRIBUTING.md) and [security policy](SECURITY.md) before submitting a pull request or reporting a security issue.

## License

BatchRecover is released under the [Apache License 2.0](LICENSE) (SPDX: `Apache-2.0`). Third-party components retain their own licenses.

If BatchRecover helps your project, consider giving it a star on GitHub.
