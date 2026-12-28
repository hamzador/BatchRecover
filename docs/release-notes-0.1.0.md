# BatchRecover 0.1.0 — release notes

Capture. Correct. Replay.

First published version for item-level recovery of sequential Spring Batch processor skips. Explicitly enroll a step, capture rejected input, review and correct a selected payload, then replay only eligible rejected records. Successful original rows are not rerun.

## Highlights
- Licensed under Apache License 2.0; full text in the repository and binary JARs.
- Java 21, Spring Boot 4.0.9 and Spring Batch 6.0.6 verified.
- Pure Java domain and optional bounded volatile memory storage.
- JDBC storage using the host driver/DataSource/transaction manager, real tests on PostgreSQL 16, MySQL 8.4, Oracle Free 23 and H2 2.4 native.
- Explicit codecs, stable occurrence identity, immutable revision and audit history, optimistic concurrency, fenced claims and capped jittered retry.
- Offline, versioned DDL generation and extensible JDBC dialects; no automatic migrations.
- Opt-in starter and Micrometer outcomes; no web server, ORM, bundled database drivers or scheduler.
- Independent CSV applications for both memory and PostgreSQL; [quick start](quickstart.md), [API guide](api.md), [SQL dialects](sql-dialects.md) and verified quality reports.

## Published library modules
The five library modules (core, storage-memory, storage-jdbc, spring-batch and spring-boot-starter) are available on [Maven Central](https://central.sonatype.com/artifact/io.github.hamzador/batchrecover-spring-boot-starter/0.1.0) under `io.github.hamzador` at version `0.1.0`. The release uses a parent POM and library binary, source and Javadoc archives; examples, coverage, benchmarks and contract-test JARs are outside the public library modules. No local installation is required.

## Limits and operational requirements
Memory is bounded and volatile; it does not join chunk transactions or roll back handler effects. JDBC guarantees require the same physical transaction for the host chunk and local replay writes. No guarantee for remote effects, read/write skips, remote/partitioned steps, cross-database atomicity, older Spring Batch versions, or SQL engines outside the tested matrix. Host owns authorization, data retention, scheduling, safe business validation and compatible migrations.

See the [historical release checklist](release-checklist.md) and [pre-release review](release-review.md) for validation scope and earlier rehearsal evidence. Maven Central availability does not establish a Git tag, GitHub Release, exact signed commit or completion of every historical checklist item.
