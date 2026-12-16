# Change: `CHG-DEL-006` — Release 0.1.1 publication, staging deployment and registration

## Identity

| Field | Value |
| --- | --- |
| Change ID | `CHG-DEL-006` |
| Date | 2026-12-16 |
| Owner | Jorva (maintainer) |
| Status | Implemented and verified; self-reviewed |
| Related gates | P-10 (packaging evidence), P-11 (release), P-12 (deployment) |
| Related requirements | `REQ-HELLO-001`, `REQ-STATUS-001`, `REQ-OBS-001`, `REQ-OBS-002` |
| Trigger | Publication of `0.1.1` to Quay and deployment to `staging` on 2026-12-16 |

## Requirement

This change delivers the existing requirements `REQ-HELLO-001`, `REQ-STATUS-001`,
`REQ-OBS-001` and `REQ-OBS-002` in the versioned release `0.1.1`. It introduces no new
requirement and no acceptance criterion. The observability signals and alert definitions from
`CHG-OBS-002` had previously been recorded against the `0.1.0` artifact line; `0.1.1` is the
first published release that carries them. The HTTP contract of `/api/hello` and
`/api/status` is unchanged.

## Design

The release changes no application structure, interface, data or dependency. The version
had already been bumped to `0.1.1` in `build.gradle.kts` and `Dockerfile` and published by CD
before this change. This change registers the release and updates deployment configuration:

- create `blueprint/delivery/release-0.1.1.md` and
  `blueprint/deployment/remote-staging-0.1.1.md`;
- update `ops/k8s/deployment.yml` labels to `version: 0.1.1` and pin the image to
  `quay.io/odysseia/hello-service@sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6`;
- update current-state records in `blueprint/11-continuous-delivery.md`,
  `blueprint/12-deployment.md`, `blueprint/packaging/hello-service.md`,
  `blueprint/gates.md`, `blueprint/improvements/continuous-improvements.md`,
  `blueprint/observability/hello-service.md`, `blueprint/13-observability.md` and
  `README.md`, while leaving the historical `0.1.0` records intact.

### Patterns

None. No application code is introduced; the change is documentation and one manifest pin.

### ADR

None. The change is release registration and deployment configuration for an already
published artifact. It does not change architecture, interface, data, dependencies or quality
thresholds under `standards/terms.md`.

## Implementation

- Version bump: commit `813907f0df62154d7528689937e95a3216882211` sets `version = "0.1.1"` in
  `build.gradle.kts` and the matching Dockerfile default; PR #16 merged as
  `2cb9ad74647f0d0173a7089ab8bd347216701065`.
- CI: PR #16 run `49841008468` (`success`); push on merge run `49841409036` (`success`).
- Temporary diagnostics: PR #17 (`6ffc9cd`, merged `a236c16`) added build-step output for the
  GitHub OIDC subject/audience and the Quay federation error response during diagnosis. PR #18
  reverted it (`bca66a3`, merged `9eed185f00945df193ff9742787b46901d7a7af5`). Final CI run on
  `main`: `49863364225`, `success`.
- Publication and deployment: CD run `49864042858` (`workflow_dispatch`,
  `target_environment=staging`, `image_digest` empty) published
  `quay.io/odysseia/hello-service:0.1.1` with digest
  `sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6`, deployed the
  digest-derived image to `staging` and passed the smoke test.
- External configuration: earlier dispatches failed at `Authenticate Quay.io` because the
  Quay robot federation entries required audience `quay` while the GitHub token carried
  `aud=https://github.com/JorvaCode`. The operator added `https://github.com/JorvaCode` to
  the OIDC audiences for the `staging` and `production` entries of robot
  `odysseia+github_actions`. No token or credential value is recorded.
- Identity update: `ops/k8s/deployment.yml` now names `version: 0.1.1` and pins the digest
  above; no cluster deployment was executed.
- Records: this change, `blueprint/delivery/release-0.1.1.md`,
  `blueprint/deployment/remote-staging-0.1.1.md` and
  `blueprint/reviews/release-0.1.1.md`.

## Tests

The application and test sources under `src/` are unchanged from `fc69901`, whose 28-test
suite (0 failures, 0 errors, 0 skipped) is recorded in
`blueprint/testing/observability-improvements.md`. CI run `49863364225` on `9eed185`
completed with `BUILD SUCCESSFUL` and uploaded the versioned JAR, metadata, secret scan and
dependency scan reports. Release verification is evidence-based:

| Criterion | Level | Check that verifies it |
| --- | --- | --- |
| Existing HTTP contracts and observability requirements | Unit/integration | 28-test suite unchanged since `3753313`/`fc69901`; CI run `49863364225` at `9eed185` `success` |
| Versioned artifact identity | CI packaging | `artifact-metadata.json`: `version=0.1.1`, `commit_sha=9eed185...`, `jar_sha256=0ac890...`, `image_id=9db593...` |
| Secret and dependency scans | CI security | `gitleaks-report` and `trivy-report` artifacts attached to run `49863364225`; run `success` |
| Immutable published identity | Registry check | Quay tag `0.1.1` resolves to digest `sha256:e4c85a...`; CD log `Published ...@sha256:e4c85a...` |
| Staging deployment and function | Remote smoke | CD run `49864042858` `success`; `SMOKE_OK target=staging code=200 content-type=text/plain;charset=UTF-8 body=Hello, World!` |
| Rollback path | Process rehearsal | Digest rollout exercised on 2026-11-06 (run `42241543717`, `0.0.1-SNAPSHOT`); rollback from `0.1.1` to `0.1.0` not exercised; verify pullability per F-01 |

## Security

- No new endpoint, dependency, secret or input path is added. The release uses the existing
  `QUAY_AUTH=oidc` keyless path with the federated robot account; no static Quay token is
  stored in the repository.
- CI run `49863364225` passed gitleaks (`--exit-code 1`) and Trivy on `gradle.lockfile` with
  `.trivyignore` applied; no unaccepted HIGH or CRITICAL finding was reported.
- The temporary diagnostic (PR #17) printed the OIDC `sub`, `aud`, `iss`, `environment` claims
  and the Quay error response, not the token value; it was reverted in PR #18 before the
  release commit `9eed185`.
- The Kubernetes manifest pins the image by digest; the Quay tag guard and protected
  environments remain in `cd.yml`.
- The OIDC audience allowance is external repository configuration in Quay; it restricts the
  token audience accepted by the robot to the GitHub repository owner audience.

## Deployment

| Field | Value |
| --- | --- |
| Environment | `staging` (GitHub environment restricted to `main`) |
| Run | [49864042858](https://github.com/JorvaCode/hello-service/actions/runs/49864042858), `success` |
| Source commit | `9eed185f00945df193ff9742787b46901d7a7af5` |
| Image | `quay.io/odysseia/hello-service@sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6` |
| Timestamps | 2026-12-16T17:49:57Z to 2026-12-16T17:51:27Z |
| Smoke | `GET /api/hello` -> `200`, `text/plain;charset=UTF-8`, `Hello, World!` |
| Approval | Solo-maintainer `workflow_dispatch`; no independent approval |

The staging container runs on the GitHub Actions runner, not an external host. No production
deployment is claimed. There is no database or schema migration. `ops/k8s/deployment.yml` is
updated as versioned configuration and was not applied to a Kubernetes cluster.

## Rollback

- Revert this documentation and manifest change commit to return the repository records and
  manifest pin to the previous recorded state.
- For the running `staging` environment, dispatch `cd.yml` from `main` with
  `target_environment=staging`,
  `image_digest=sha256:0d8deffb7c8427c9f72be9496c6ad851e68b00fd147094d0df297db9e5c6ce17` and
  `allow_republish=false` to deploy the previous release `0.1.0` by digest. Verify the target
  digest is pullable first per finding F-01; the superseded `4d06e51` digest returned
  `manifest unknown` on 2026-11-06.
- The digest deployment and rollback mechanism was exercised on 2026-11-06 by run
  `42241543717`; a rollback specifically from `0.1.1` to `0.1.0` was not exercised in this
  release. No persistent state or schema migration is involved.

## Deletions

None. The temporary OIDC diagnostic introduced by PR #17 was reverted by PR #18 before the
release commit and is not part of `0.1.1`.
