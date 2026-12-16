# Packaging — hello-service

## Version

- Current version: `0.1.1`.
- Source of truth: `version` in `build.gradle.kts`.
- Version bump commit: `813907f0df62154d7528689937e95a3216882211` (PR #16, merged as
  `2cb9ad74647f0d0173a7089ab8bd347216701065`); the Dockerfile default matches.
- The CI workflow reads the version from Gradle and passes it to the image as
  `APP_VERSION`; the Dockerfile default matches for local builds.

## Artifacts

- Executable JAR: `build/libs/hello-service-0.1.1.jar`.
- OCI image built in CI: `localhost/hello-service:0.1.1`, also tagged with the commit SHA.
- Published OCI image: `quay.io/odysseia/hello-service:0.1.1`, published by CD run
  `49864042858` with digest
  `sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6`.
- CI run `49863364225` at `9eed185f00945df193ff9742787b46901d7a7af5` uploaded the
  `hello-service-0.1.1` artifact (23,514,773 bytes), `artifact-metadata`, `gitleaks-report`
  and `trivy-report`.
- The historical `0.1.0` packaging evidence (run 13 at `2e54476`) remains recorded in
  `blueprint/delivery/release-0.1.0.md`.

## Identity

- `artifact-metadata.json` records `version`, `commit_sha`, `jar_sha256` and `image_id`.
- Current CI artifact metadata (run `49863364225` at
  `9eed185f00945df193ff9742787b46901d7a7af5`, artifact id `17029999290`):
  - `version`: `0.1.1`
  - `commit_sha`: `9eed185f00945df193ff9742787b46901d7a7af5`
  - `jar_sha256`: `0ac890d75a6bef07fd070857174448c3a4d1818995b79e26cd26f68f9d7839d0`
  - `image_id`: `9db593acb9b34db7dd904d29fc854f969078f638742004ae7cc602b1d1a076fb`
- `jar_sha256` is the SHA-256 of the executable JAR.
- `image_id` is the content-addressable OCI image ID reported by `podman inspect`.
- A consumer can verify the JAR checksum and the image ID without the source workspace.
- The image published to Quay is a separate build from the CI image ID; its immutable
  identity is the digest `sha256:e4c85a...` (Quay `last_modified` `2026-12-16T17:51:00Z`).

## Provenance and metadata

- OCI labels: `org.opencontainers.image.version`, `.source` and `.revision`.
- Build inputs recorded by CI: repository, commit SHA and Gradle version.
- Reproducibility: archive timestamps are disabled and file order is fixed in
  `build.gradle.kts`.
- The Dockerfile pins the base image by digest.
- Dependency locking is enabled; `gradle.lockfile` is committed and used by CI so the
  scanned dependency set matches the built artifact.

## Secret scan

- Tool: gitleaks `8.30.1`, pinned by version and SHA-256 of the release archive.
- Command: `gitleaks detect --source . --no-git --report-format json --report-path
  gitleaks-report.json --exit-code 1`.
- The report is uploaded as the `gitleaks-report` artifact and the step fails the job if a
  finding is reported.
- Result: GitHub Actions run `49863364225` on `9eed185` completed with `success`; the scan
  step used `--exit-code 1`, so its success means no finding was reported. The
  `gitleaks-report` artifact (159 bytes) is attached to the run. Historical run 13 on
  `2e54476` (`41046888744`) also passed.
- Evidence: `https://github.com/JorvaCode/hello-service/actions/runs/49863364225`.

## Dependency scan

- Tool: Trivy `0.76.1`, pinned by version and SHA-256 of the release archive.
- Target: `gradle.lockfile`, with `--scanners vuln --severity HIGH,CRITICAL
  --ignore-unfixed --exit-code 1`.
- Reports: `trivy-report.txt` and `trivy-report.json`, uploaded as the `trivy-report`
  artifact and summarized in the workflow step summary.
- Accepted findings: `.trivyignore` records the two `spring-webmvc` criticals that are
  fixed only in Spring Framework 7.0.9, with the reason they do not apply to this service.
- The lockfile and build overrides pin Tomcat `10.1.59`, Spring Framework `6.2.19` and
  Jackson BOM `2.21.7` while the Spring Boot plugin stays on `3.5.14`.
- Result: GitHub Actions run `49863364225` on `9eed185` completed with `success`; the
  `Dependency vulnerability scan` step passed with `.trivyignore` applied and uploaded the
  `trivy-report` artifact. No unaccepted HIGH or CRITICAL finding was reported. Historical
  runs `41610069726` at `8ea03d9` and `42239560605` at `fc69901` also passed.
- Evidence: `https://github.com/JorvaCode/hello-service/actions/runs/49863364225`.

## Gate

- P-10 is `CLOSED` for `0.1.1`: CI run `49863364225` at `9eed185` carries the versioned
  artifact, identity metadata, secret scan result and dependency scan result. The earlier
  `0.1.0` and observability evidence remains historical.
