# BatchRecover 0.1.0 release preparation

> **Historical prepublication record.** BatchRecover 0.1.0 is now available on [Maven Central](https://central.sonatype.com/artifact/io.github.hamzador/batchrecover-spring-boot-starter/0.1.0). The preparation instructions, decisions, open gates and evidence below are retained as recorded before publication; they do not describe the current publication status or establish which final commit or bundle was published. Do not treat this record as authorization for a new release.

This sprint prepares a local candidate only. **No publication, upload, tag or GitHub release is authorized.** The owner has authorized preparing version 0.1.0 and its SCM tag metadata, but not creating the tag or publishing.

## Local validation

```sh
./mvnw -B -ntp -Prelease-preparation clean install
./mvnw -B -ntp org.cyclonedx:cyclonedx-maven-plugin:2.9.3:makeAggregateBom \
  -DincludeTestScope=true -DoutputReactorProjects=false -Dcyclonedx.skipNotDeployed=false \
  -Dcyclonedx.skipAttach=true -DoutputFormat=json
python3 -m unittest discover -s scripts -p 'test_*.py'
python3 scripts/audit_dependencies.py target/bom.json --output target/osv-report.json
python3 scripts/coverage_summary.py batchrecover-coverage/target/site/jacoco-aggregate/jacoco.xml
python3 scripts/stage_release.py
```

Docker and JDK 21 are required. Install writes only to the local Maven repository; do not invoke deploy. The release-preparation profile attaches sources and Javadoc JARs. The local staging script checks archives and creates an unsigned preview ZIP with SHA-256 checksums. It validates version 0.1.0, SCM metadata and the approved Apache-2.0 license, but contains no signatures; it is not a Central-valid bundle. The preview includes the parent POM and five library modules; examples and coverage module are excluded. No active publishing extension or publishing credentials are configured. Sonatype Central Publisher 0.12.0 and Maven GPG 3.2.8 are prepared in pluginManagement only, with autoPublish=false, skipUpload=true and GPG best practices. Maven deployment is disabled.

## Quality and security

JaCoCo aggregates production classes of the five library modules and execution data from those modules plus the example integration tests. Separate module reports also exist. Strict CI requires 95% lines and instructions, 90% branches, 85% critical-domain PIT score, zero SpotBugs findings, and complete reports. Test names are English camelCase; Mockito explicit agent is used for unit tests on JDK 21.

CycloneDX produces a reactor dependency SBOM including test dependencies. The OSV query audit reports known advisories against resolved Maven coordinates; it is not SAST, a secrets scan, plugin dependency analysis, exploitability analysis or container image analysis. A failed request or incomplete response is a failure. CI now blocks on any matching advisory, incomplete response or request failure; review and resolve findings before release. No claims of absence of vulnerabilities beyond the scanned coordinates and data available at scan time.

## Owner decisions and prepublication gates

Historical owner-signed candidate review: commit `a9f4402479aa027c21730a79df8b44702061d863`; see [the prepublication report](release-review-0.1.0.md). Updated CI evidence (2026-11-16): PR #18 head `f504e17332ab154026fc7919ad24d17dcb5df366`, [successful run 43841923174](https://github.com/hamzador/BatchRecover/actions/runs/43841923174), merged into `main` as `a565ba929cf6ca6ccbacfae8dd838465a7107960`. This is not final-main CI evidence or approval to publish.

- [x] Owner approved Apache-2.0 (2026-11-15); full license, POM metadata and library license resources verified.
- [x] Technical third-party inventory: 95 external Maven coordinates with declared licenses; no third-party Java classes bundled; 25 complete Javadoc legal files across five JARs. Attribution review is not a legal opinion.
- [ ] Owner confirms rights to contribute and redistribute the code and all applicable third-party obligations.
- [x] Namespace io.github.hamzador shown Verified in owner-provided Central Portal screenshot (2026-11-15); no authenticated portal verification.
- [x] Maven metadata reviewed: developer id/name hamzador and public GitHub profile, SCM connection and planned tag v0.1.0; no invented personal contact details.
- [ ] Owner confirms developer metadata and identity as published.
- [x] Reviewed security boundaries, code, current tracked source/configuration, CI evidence and threat/operating limits. OSV: zero matches for 95 scanned Maven coordinates. Pattern-based secret review did not identify an actual credential in the reviewed snapshot.
- [x] Build-chain review: Maven distribution checksum/versions, read-only Actions, no persisted checkout credentials or publishing execution, independently checked signatures and comparison against CI.
- [x] Gitleaks reachable-history scan: no leaks reported on the latest successful PR #18 run. Repeat on the final SHA.
- [ ] Verify hosted secret-scanning/security settings (not accessible from CI).
- [x] Pin the three GitHub Actions to verified full commits used by the previous successful CI.
- [x] Build-chain remediation validated in PR #18 CI without lowering thresholds: 95 reactor Maven coordinates and 341 external resolved build coordinates scanned by OSV, zero advisory matches; all four local test images passed Trivy HIGH/CRITICAL gates. See [supply-chain hardening](supply-chain-hardening.md).
- [ ] Review residual build-chain scope and maintenance: recorded image identities, mutable OS package repositories/runner/JDK, duplicated plugin version pins, multiline Maven debug output, inactive plugins, Javadoc assets and lack of independent attestation. Keep publishing credentials out of diagnostic CI.
- [ ] Confirm successful full CI on the exact final `main` SHA, including coverage, PIT, SpotBugs, OSV, Trivy, Gitleaks and signing rehearsal.
- [x] Public API and supported transaction/storage contracts reviewed against source and CI; two independent consumer examples pass. First pre-1.0 release, not a promise of backwards compatibility or production support.
- [x] Owner authorized version 0.1.0 and planned SCM tag v0.1.0; library coordinates fixed. Final release commit not yet approved; actual tag not created.
- [x] Owner signing key configured; 21 signatures on the previous owner-signed candidate independently verified using the provided public key in an isolated keyring.
- [x] Independent GPG key retrieval from keys.openpgp.org passed the latest PR #18 CI run; repeat on final SHA. This is not Central remote bundle validation.
- [x] Previous corrected archive reviewed: exact six POMs, 15 JARs, 21 signatures and 84 checksums; 79 classes, 71 Java sources, 5 CI-identical Javadoc archives; no private signing key in the supplied bundle. Historical evidence only.
- [x] PR #18 disposable-key CI rehearsal passed: 21 artifacts, 21 verified signatures and 84 checksums. The CI ZIP must never be uploaded.
- [ ] Rebuild, sign with the owner's key and independently verify the final bundle from the approved final SHA; compare the exact artifact allowlist and checksums.
- [ ] Owner authorizes creation of tag v0.1.0 on the audited commit, and separately authorizes Central upload/publication.
- [ ] Central remote validation succeeds after authorized upload; release only after owner approval.

**Decision: GO for merging the validated PR #18; NO-GO for immediate public release.** The prior signed candidate is still tied to a9f4402 and is superseded for release purposes. Main CI, final build/signing and owner review remain required. See [supply-chain hardening](supply-chain-hardening.md). Do not tag, deploy, upload, or publish based on this document alone.

References: [Central requirements](https://central.sonatype.org/publish/requirements/), [Central Maven publishing plugin](https://central.sonatype.org/publish/publish-portal-maven/), [OSV batch API](https://google.github.io/osv.dev/post-v1-querybatch/), [JaCoCo report aggregation](https://www.jacoco.org/jacoco/trunk/doc/report-aggregate-mojo.html).

The approved roadmap now requires the generic storage and dialect milestones, tests on each advertised backend, and quality hardening before publication. The test-only core contract JAR is not included in the local preview; review attached artifacts before actual release.

Sprint 8 adds PIT, SpotBugs and isolated JMH. Complete the [quality guide](quality.md) commands, review reports and run `python3 scripts/quality_report.py --strict` successfully before publication. Do not bypass an unmet quality target or unreviewed finding.

Before publication, verify both standalone consumer applications with their independent Boot parent POMs and locally installed artifacts. The [quick start](quickstart.md), [API/extension guide](api.md) and [consumer examples](../consumer-examples/README.md) must match the verified release version. The release coordinates are now 0.1.0; the sample applications keep their independent versions.

## Signed rehearsal (no publication)

After the strict quality gate, CI runs:

```sh
bash scripts/rehearse_release.sh
```

This signs the actual 0.1.0 artifacts from the successful CI build (including integration tests and strict gates), using a one-day disposable signing key in an isolated GnuPG home. Exactly 21 artifacts, 21 signatures and 84 digests are checked. The private test key is removed on exit. Only its public key and DO-NOT-UPLOAD ZIP are archived. No upload, deploy, token or tag. Test keys must never be used for publication.

For the owner build, follow the [Windows signing guide](release-windows.md) from the exact validated final commit. Use the owner-controlled GPG key; keep the prior candidate separate. Do not send private keys, tokens or passphrases through chat or commit them. The allowlisted manual Central ZIP layout is documented in the [official upload guide](https://central.sonatype.org/publish/publish-portal-upload/); the official plugin remains inactive until an approved publishing change. No remote Central validation has been performed. Read [release notes](release-notes-0.1.0.md) and [review](release-review.md).
