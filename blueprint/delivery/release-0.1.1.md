# Release 0.1.1 — hello-service

## Release identity

| Field | Value |
| --- | --- |
| Version | `0.1.1` |
| Source commit | `9eed185f00945df193ff9742787b46901d7a7af5` |
| Version bump | `813907f0df62154d7528689937e95a3216882211` (PR #16, merged as `2cb9ad74647f0d0173a7089ab8bd347216701065`) |
| Release date | 2026-12-16 |
| CI run | [49863364225](https://github.com/JorvaCode/hello-service/actions/runs/49863364225), `success` (push on `9eed185`) |
| CD run | [49864042858](https://github.com/JorvaCode/hello-service/actions/runs/49864042858), `success` (`workflow_dispatch`, `staging`, `9eed185`) |
| JAR | `build/libs/hello-service-0.1.1.jar` (CI artifact `hello-service-0.1.1`, 23,514,773 bytes) |
| JAR SHA-256 | `0ac890d75a6bef07fd070857174448c3a4d1818995b79e26cd26f68f9d7839d0` |
| CI image ID | `9db593acb9b34db7dd904d29fc854f969078f638742004ae7cc602b1d1a076fb` |
| Published image | `quay.io/odysseia/hello-service:0.1.1` |
| Remote digest | `sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6` |
| Published at | 2026-12-16T17:51:00Z (Quay `last_modified`) |
| Deployed to | GitHub `staging` environment on the Actions runner, by digest |
| Kubernetes manifest | `ops/k8s/deployment.yml` pinned to the remote digest; no cluster deployment performed |

The CI image ID identifies the image built by CI on `9eed185`; the remote digest identifies
the image built and pushed by CD from the same commit. They are separate builds and are not
assumed equal. The immutable identity of the published release is the digest.

## Delivered scope

Requirements:

- `REQ-HELLO-001` — `GET /api/hello`.
- `REQ-STATUS-001` — `GET /api/status`.
- `REQ-OBS-001` — Actuator liveness/readiness probes, Prometheus metrics and correlated access
  log.
- `REQ-OBS-002` — eight Prometheus alert-rule definitions with scrape/probe documentation
  (definition only; no deployed evaluation or paging).

Changes:

- `CHG-OBS-002` — observability signals and alert definitions implementing `REQ-OBS-001` and
  `REQ-OBS-002`. They had been recorded against the `0.1.0` artifact line and are first
  packaged in a versioned release here.
- `CHG-DEL-005` — `target_environment` and `image_digest` in `cd.yml`; provides the digest
  deployment path used to deploy `0.1.1` and the promotion/rollback path.
- `CHG-DEL-004` — immutable Quay tag guard and protected `staging`/`production` environments.
- `CHG-PKG-001`, `CHG-PKG-002` — versioned artifact, secret scan and dependency vulnerability
  scan.
- `CHG-DEL-006` — this release record and the staging deployment record.

The release changes no existing HTTP contract. `/api/hello`, `/api/status` and their error
behaviour are unchanged from `0.1.0`.

## CI and CD checks

- PR #16 (`release: bump version to 0.1.1`) CI run `49841008468` on commit `813907f`:
  `success`. Merge commit `2cb9ad7`; push CI run `49841409036`: `success`.
- The final `main` commit is `9eed185`, after PR #17 added temporary OIDC diagnostics and
  PR #18 reverted them. CI push run `49863364225` on `9eed185`: `success`, with
  `BUILD SUCCESSFUL`; artifacts `hello-service-0.1.1`, `artifact-metadata`,
  `gitleaks-report` and `trivy-report`. The source tree under `src/` is unchanged from
  `fc69901`, whose 28-test suite is recorded in
  `blueprint/testing/observability-improvements.md`.
- CI artifact metadata (`artifact-metadata.json`, artifact id `17029999290`):
  `version=0.1.1`, `commit_sha=9eed185f00945df193ff9742787b46901d7a7af5`,
  `jar_sha256=0ac890d75a6bef07fd070857174448c3a4d1818995b79e26cd26f68f9d7839d0`,
  `image_id=9db593acb9b34db7dd904d29fc854f969078f638742004ae7cc602b1d1a076fb`.
- Earlier CD dispatch attempts failed in `Authenticate Quay.io` with HTTP 400. Diagnostic
  run `49862082655` recorded `aud=https://github.com/JorvaCode` and Quay error
  `{"message":"Token audience is not allowed for this robot"}`. After the operator added
  `https://github.com/JorvaCode` to the OIDC audiences of the `staging` and `production`
  federation entries for robot `odysseia+github_actions`, CD run `49864042858` succeeded.
  The temporary diagnostics were reverted in PR #18 (`9eed185`).
- CD run `49864042858` evidence:
  - `Resolved version=0.1.1`
  - `Published quay.io/odysseia/hello-service:0.1.1@sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6`
  - `Resolved publish deployment: quay.io/odysseia/hello-service@sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6`
  - `SMOKE_OK target=staging code=200 content-type=text/plain;charset=UTF-8 body=Hello, World!`
  - CD artifact `image-digest` id `17030641984`.
- Quay tag API verification: tag `0.1.1`, manifest digest
  `sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6`,
  `last_modified` `Wed, 16 Dec 2026 17:51:00 -0000`.

## Promotion to staging

| Field | Value |
| --- | --- |
| Environment | `staging` (GitHub environment restricted to `main`) |
| Promotion mode | `workflow_dispatch` publish-and-deploy from `main` at `9eed185` |
| Run | [49864042858](https://github.com/JorvaCode/hello-service/actions/runs/49864042858), `success` |
| Timestamps | 2026-12-16T17:49:57Z to 2026-12-16T17:51:27Z; smoke at 17:51:07Z |
| Approval | Solo-maintainer `workflow_dispatch`; no independent approval |
| Result | Published `0.1.1`, deployed the digest-derived image to `staging` and passed the `GET /api/hello` smoke test |

The environment had been left on the `0.0.1-SNAPSHOT` digest after the 2026-11-06 rollback
exercise. This deployment replaced that container with `0.1.1`. The deployment record is
`blueprint/deployment/remote-staging-0.1.1.md`.

## Rollback plan

Target: previous release `0.1.0` at
`quay.io/odysseia/hello-service@sha256:0d8deffb7c8427c9f72be9496c6ad851e68b00fd147094d0df297db9e5c6ce17`.
The Quay tag `0.1.0` remains active and points to that digest (`last_modified`
`2026-11-01T18:02:39Z`).

Procedure:

1. Verify the target digest is pullable before dispatching; the superseded `0.1.0` digest
   `4d06e51` was listed by the tag API but returned `manifest unknown` on 2026-11-06
   (finding F-01 in `blueprint/testing/staging-rollback.md`).
2. Dispatch `cd.yml` from `main` with `target_environment=staging`,
   `image_digest=sha256:0d8deffb7c8427c9f72be9496c6ad851e68b00fd147094d0df297db9e5c6ce17` and
   `allow_republish=false`. Digest mode skips build, publication and tag mutation.
3. Confirm the workflow's smoke test (`GET /api/hello` -> `200`, `Hello, World!`).

The digest deployment and rollback mechanism was exercised on 2026-11-06 (run
`42241543717` to `0.0.1-SNAPSHOT`). A rollback specifically from `0.1.1` to `0.1.0` was not
exercised in this release. There is no persistent state or schema migration to reverse; the
change is a container replacement.

For Kubernetes, revert the `image` digest and `version` labels in `ops/k8s/deployment.yml` to
the previous target and roll out. That path was not exercised on a cluster.

## Failure history and external configuration

Earlier CD dispatch attempts failed before publication in Quay OIDC authentication due to the
audience mismatch described above; no partial image was pushed by those runs. The
authorization change was external Quay configuration; it is not versioned in this
repository. The temporary diagnostic workflow change (PR #17) was reverted in PR #18; no
diagnostic code remains on `main`.

## Approval and limitations

- Approval: solo-maintainer self-review in `blueprint/reviews/release-0.1.1.md`. The
  repository has no independent human reviewer, and this record does not claim independent
  approval.
- Gates: P-10, P-11 and P-12 are updated in `blueprint/gates.md` with the `0.1.1` evidence.
  P-13 remains scoped to the local observability PoC with the same limitations.
- The `staging` environment is a GitHub environment on the Actions runner; no external
  staging host, orchestrator or production environment is claimed. Production was not
  deployed.
- The `0.1.1` digest was published and deployed to `staging`; the Kubernetes manifest is
  versioned configuration and was not applied to a cluster.
- A rollback from `0.1.1` to `0.1.0` was not exercised; verify target pullability before a
  rollback per F-01.
- No Git tag `0.1.1` was created. The only Git tag remains `0.1.0`; the release identity is
  commit `9eed185` and Quay digest `sha256:e4c85a...`.
- The eight alert rules defined under `REQ-OBS-002` remain configuration evidence; no
  Prometheus, Alertmanager, dashboard, metrics backend or paging path is deployed.
