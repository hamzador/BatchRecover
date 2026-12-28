# Pre-release review

> **Historical prepublication record.** BatchRecover 0.1.0 is now available on [Maven Central](https://central.sonatype.com/artifact/io.github.hamzador/batchrecover-spring-boot-starter/0.1.0). The preparation instructions, decisions, open gates and evidence below are retained as recorded before publication; they do not describe the current publication status or establish which final commit or bundle was published. Do not treat this record as authorization for a new release.

Scope: targeted maintainer review of domain validation, capture and state transitions, optimistic versions, handler dispatch, fencing, transaction boundaries, starter configuration, SQL dialects, and release scripts/build settings. Not an independent security audit or exhaustive review of third-party code.

| Area | Review result / residual requirement |
| --- | --- |
| Payload handling | Explicit typed codecs; bounded UTF-8 payloads; no arbitrary class loading. The host must prevent sensitive payload logging, restrict access and retain compatible decoders. |
| Identity | Metadata had a malformed UTF-16 gap: isolated surrogates could be rejected or replaced differently by drivers. Domain text validation now rejects malformed Unicode; supplementary characters remain valid. Public boundary regression tests included. |
| Capture | Default JDBC capture requires existing compatible transaction; no detached fallback. Memory is explicitly volatile and nontransactional. |
| Replay | Version/token/revision fencing and transactional local JDBC effect checked by real backend contracts. Idempotent handlers and bounded blocking remain host obligations. External side effects are out of scope. |
| SQL | Values parameterized; only trusted extension fragments enter SQL. Versioned PostgreSQL DDL preserved. Oracle/portable schema differences and H2 deployment limitations documented. |
| Authorization | Library API is trusted local code, not an authorization boundary; host must authorize scope and reject IDs. No web endpoint or remote scheduler. |
| Dependencies | OSV is now blocking for scanned reactor dependencies. SBOM, strict JaCoCo/PIT, SpotBugs, JMH and consumer checks retained. Not a scan of all build plugins, runner/container images or hosted secrets. |
| Build | Read-only GitHub Actions permissions, no persisted checkout credentials; no deployment execution or publishing token. Action tags and database image tags are not immutable digests; review/pin them separately as part of supply-chain hardening. |
| Distribution | Exact artifact allowlist excludes test classifiers and internal modules. CI signs the tested 0.1.0 artifacts with a disposable key and validates each signature and four checksums; Apache-2.0 is approved by the owner and the namespace is verified from the supplied screenshot; technical dependency license review was favorable on PR #14; final owner-signed bundle and publication authorization remain pending. |

Prior to public release, the owner must confirm all code and third-party distribution license obligations, Central namespace control, developer metadata, an independently held signing key, and review the release notes/operations limits. Fresh security scan and independent review remain recommended; the current checks do not establish production safety by themselves.
