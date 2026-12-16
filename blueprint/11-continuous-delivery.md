# 11 — Continuous Delivery

Continuous Delivery takes a validated artifact through controlled release and deployment stages.

## Typical flow
CI
  -> artifact
  -> registry
  -> environment validation
  -> deployment
  -> smoke tests
  -> promotion

## External prerequisites (non-normative)

This section describes external prerequisites referenced by `cd.yml`. It does not define
a new gate, approve a promotion or assert that any prerequisite exists.

### Prerequisites checked by the workflow configuration

The workflow configuration contains explicit checks for these inputs:

- GitHub repository variable `QUAY_NAMESPACE`.
- GitHub repository variable `QUAY_AUTH`, defaulting to `oidc` when empty.
- For `oidc`: GitHub repository variable `QUAY_ROBOT_USERNAME`.
- For `robot`: GitHub Actions secrets `QUAY_USERNAME` and `QUAY_TOKEN`.

The prerequisite step is written to exit with an explicit blocked message when one of
those checked inputs is missing. This describes the workflow configuration only; no
`cd.yml` run has been verified in this closure, so no runtime fail-safe behavior is
claimed.

### External conditions not verified

The following conditions are expected but are not explicitly checked by the prerequisite
step:

- A Quay destination repository that exists and grants write permission to the selected
  identity.
- OIDC federation, or a robot credential, accepted by Quay.
- A configured target environment for deployment and promotion.

### Workflow execution status

- CI: run 10 (`pull_request`) on commit `6ccd170` completed with `success`; every step
  passed, including build and test, container image build, identity record and artifact
  upload. Evidence: GitHub Actions run `41043812371`, artifact `artifact-metadata`.
- Packaging: run 13 (`pull_request`) on commit `2e54476` completed with `success`; the
  secret scan, version resolution, versioned image, identity record and artifact uploads
  passed. Artifacts: `artifact-metadata`, `hello-service-0.1.0` and `gitleaks-report`.
  Evidence: GitHub Actions run `41046888744`.
- Release `0.1.1`: CI run `49863364225` (`push`) on commit
  `9eed185f00945df193ff9742787b46901d7a7af5` completed with `success`; artifacts
  `hello-service-0.1.1`, `artifact-metadata`, `gitleaks-report` and `trivy-report`. CD run
  `49864042858` (`workflow_dispatch`, `staging`) published
  `quay.io/odysseia/hello-service:0.1.1@sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6`
  and deployed it by digest with the smoke test passed. Records:
  `blueprint/delivery/release-0.1.1.md`,
  `blueprint/deployment/remote-staging-0.1.1.md` and
  `blueprint/changes/release-0.1.1.md`.
- Local promotion: version `0.1.0` was promoted to the `local` environment on
  2026-10-30. The release identity, checks, promotion result and rollback rehearsal are
  recorded in `blueprint/delivery/release-0.1.0.md`; the deployment record is
  `blueprint/deployment/local-0.1.0.md`.
- Remote publications: merging PR #5 pushed `c7d3a86` to `main` on 2026-11-01 and triggered
  `cd.yml`; run 41332436297 published
  `quay.io/odysseia/hello-service:0.1.0@sha256:4d06e515314b5efeb20d03133a88cfe9ad0ee8d7fd6a287a1dd84b886e6de31b`
  and deployed it by digest. Merging PR #6 pushed `21772cc` and triggered run 41334455398,
  which published
  `quay.io/odysseia/hello-service:0.1.0@sha256:0d8deffb7c8427c9f72be9496c6ad851e68b00fd147094d0df297db9e5c6ce17`
  and superseded the first digest. Automatic push publication is now disabled; `cd.yml`
  requires `workflow_dispatch`. The earlier statement that no `cd.yml` execution had
  occurred is superseded by `blueprint/changes/p11-remote-publication.md`.

### Current PoC boundary

- Remote publications to Quay for `0.1.0` were completed on 2026-11-01 (digest
  `sha256:0d8deffb7c8427c9f72be9496c6ad851e68b00fd147094d0df297db9e5c6ce17`); see
  `blueprint/changes/p11-remote-publication.md`. The current published release is `0.1.1`
  from 2026-12-16 (digest
  `sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6`), published and
  deployed to `staging` by CD run `49864042858`; see "Release 0.1.1 record" below.
- A staging promotion by digest and a remote rollback by digest for `0.1.0` were executed on
  2026-11-06 from `main` at `6d5fa89`; see "Staging promotion and remote rollback records"
  below and `blueprint/deployment/remote-staging-0.1.0.md`. The 2026-12-16 `0.1.1`
  deployment replaced the `0.0.1-SNAPSHOT` state left by that rollback.
- `ci.yml` no longer contains a publication path: it builds, tests and records the image
  identity only. No publication by that workflow is claimed.
- `cd.yml` contains the remote publication path through `workflow_dispatch`, including
  OIDC, registry login and image push, plus the existing-digest deployment path used for
  promotion and rollback. The automatic `push` trigger is removed after two post-closure
  publications; publication requires an explicit dispatch. The job runs in the selected
  GitHub environment, `staging` or `production`, both restricted to `main`.
- The local promotion of `0.1.0` is recorded and its rollback path was rehearsed. The
  remote publications, staging deployment and remote rollback are recorded separately. Git
  tags are protected by the `immutable-release-tags` ruleset and an existing Quay tag is
  refused unless `allow_republish=true`; the digest remains the immutable identity.
- Release `0.1.1` packages the post-closure observability changes (`REQ-OBS-001`,
  `REQ-OBS-002`, `CHG-OBS-002`) and pins `ops/k8s/deployment.yml` to digest `e4c85a84...`;
  see "Release 0.1.1 record" below.
- The gate identifiers P-02, P-06, P-07, P-10, P-11, P-12, P-13 and P-14 are defined in
  `blueprint/gates.md`.
- P-11 and P-12 are closed with the local promotion, remote publication, staging
  deployment and remote rollback evidence and a solo-maintainer self-approval; the records
  do not claim an independent approval. P-02 is closed with a solo-maintainer analysis
  self-review for the documentation and CI closure change set; P-07 is closed with the
  same limitation. The Quality gate above remains applicable to any promotion, local or
  remote.

## Local promotion record

- Release: `0.1.0` at `870500c`.
- Environment: `local` (single-node Podman on Windows/WSL).
- Promotion result: local build green (17 tests), image built, container ran as `appuser`,
  and smoke tests passed on `127.0.0.1:18080`.
- Rollback: `0.0.1-SNAPSHOT` from `f2b03e5` was built, run and probed; `0.1.0` was
  restored and probed again.
- Records: `blueprint/delivery/release-0.1.0.md`,
  `blueprint/deployment/local-0.1.0.md`.
- Approval: self-review in `blueprint/reviews/delivery-closure.md`; no independent
  reviewer exists. P-11 is closed with this self-approval and does not claim an
  independent approval.

## Remote publication records

Two publications of `0.1.0` were executed on 2026-11-01:

| Field | First | Second (current) |
| --- | --- | --- |
| Source commit | `c7d3a86b04e7b39a8ccfa55c37c8ae2c3dc4c2c0` | `21772ccb0012c36e2264ede3171758ddfd773525` |
| CI run | 41332436321 (`success`) | 41334455181 (`success`) |
| CD run | 41332436297 (`success`) | 41334455398 (`success`) |
| Digest | `sha256:4d06e515314b5efeb20d03133a88cfe9ad0ee8d7fd6a287a1dd84b886e6de31b` (superseded) | `sha256:0d8deffb7c8427c9f72be9496c6ad851e68b00fd147094d0df297db9e5c6ce17` |
| Environment at publication time | GitHub Actions runner, Podman by digest; no staging or production target | Same |
| Registry | `quay.io/odysseia/hello-service:0.1.0` | Same |
| Auth mode | `oidc` | `oidc` |
| Promotion result | Published, deployed by digest and smoke-tested | Published, deployed by digest and smoke-tested |
| Promotion mechanism at publication time | Prepared for the same digest; no second environment configured | Prepared for the same digest; no second environment configured |
| Rollback at publication time | Not exercised; no previous remote release recorded | Not exercised; no previous remote release recorded |
| Records | `blueprint/changes/p11-remote-publication.md`, `blueprint/reviews/remote-publication.md` | Same |
| Approval | Solo-maintainer self-review; no independent approval | Solo-maintainer self-review; no independent approval |

The digest is the immutable identity. The Git tag namespace is protected by a ruleset and
`cd.yml` refuses to overwrite an existing Quay tag unless the dispatcher sets
`allow_republish=true`. Automatic push publication is disabled; publication requires
`workflow_dispatch`.

## Staging promotion and remote rollback records

`cd.yml` now accepts `target_environment` (`staging` default, `production`) and an optional
`image_digest`. With a digest, the workflow validates `sha256:<64 hex>`, skips build,
publication, registry login and the tag guard, deploys
`quay.io/odysseia/hello-service@<digest>`, and runs the same smoke test. Without a digest it
keeps the publish-and-deploy path.

| Event | Run | Environment | Digest | Result |
| --- | --- | --- | --- | --- |
| Staging deployment | [42241159036](https://github.com/JorvaCode/hello-service/actions/runs/42241159036) | `staging` | `sha256:0d8deffb7c8427c9f72be9496c6ad851e68b00fd147094d0df297db9e5c6ce17` | `success`; built/published steps skipped; smoke passed |
| Unavailable rollback target | [42241318818](https://github.com/JorvaCode/hello-service/actions/runs/42241318818) | `staging` | `sha256:4d06e515314b5efeb20d03133a88cfe9ad0ee8d7fd6a287a1dd84b886e6de31b` | `failure`; `manifest unknown` |
| Remote rollback | [42241543717](https://github.com/JorvaCode/hello-service/actions/runs/42241543717) | `staging` | `sha256:81ca2f236241fe443f4d1633b254dcc2b90e32fd3bc07b35e5969be3e7e9b833` (`0.0.1-SNAPSHOT`) | `success`; built/published steps skipped; smoke passed |

All runs used `main` at `6d5fa89a3a4de7ae911e50054ab1be2a234e1b02` and the GitHub
`staging` environment, which is restricted to `main`. The deployment still runs on the
GitHub Actions runner, not an external host. The rollback target must be verified pullable:
the superseded `0.1.0` digest was listed by the tag API but returned `manifest unknown`.
The staging environment is left on the `0.0.1-SNAPSHOT` digest after the exercised rollback.
Records: `blueprint/changes/p11-staging-rollback.md`,
`blueprint/testing/staging-rollback.md`,
`blueprint/deployment/remote-staging-0.1.0.md`.

## Release 0.1.1 record

| Field | Value |
| --- | --- |
| Version | `0.1.1` |
| Source commit | `9eed185f00945df193ff9742787b46901d7a7af5` |
| Version bump | `813907f0df62154d7528689937e95a3216882211`; PR #16 merged as `2cb9ad74647f0d0173a7089ab8bd347216701065` |
| CI run | [49863364225](https://github.com/JorvaCode/hello-service/actions/runs/49863364225), `success`; artifacts `hello-service-0.1.1`, `artifact-metadata`, `gitleaks-report`, `trivy-report` |
| CD run | [49864042858](https://github.com/JorvaCode/hello-service/actions/runs/49864042858), `success`; `workflow_dispatch` on `main`, `target_environment=staging`, publish-and-deploy |
| Published image | `quay.io/odysseia/hello-service:0.1.1` |
| Remote digest | `sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6` |
| Published at | 2026-12-16T17:51:00Z (Quay `last_modified`) |
| Promotion result | Published and deployed by digest to `staging`; `SMOKE_OK target=staging code=200 content-type=text/plain;charset=UTF-8 body=Hello, World!` |
| Delivered scope | `REQ-HELLO-001`, `REQ-STATUS-001`, `REQ-OBS-001`, `REQ-OBS-002`; changes `CHG-OBS-002`, `CHG-DEL-005`, `CHG-DEL-004`, `CHG-PKG-001`, `CHG-PKG-002`, `CHG-DEL-006` |
| Rollback plan | Deploy previous `0.1.0` digest `sha256:0d8deffb7c8427c9f72be9496c6ad851e68b00fd147094d0df297db9e5c6ce17` through `image_digest`; verify pullability first per F-01. Rollback from `0.1.1` not exercised; digest mechanism exercised on 2026-11-06 |
| Approval | Solo-maintainer self-review; no independent approval |
| Records | `blueprint/delivery/release-0.1.1.md`, `blueprint/deployment/remote-staging-0.1.1.md`, `blueprint/changes/release-0.1.1.md`, `blueprint/reviews/release-0.1.1.md` |

The CI artifact metadata for `0.1.1` records `version=0.1.1`,
`commit_sha=9eed185f00945df193ff9742787b46901d7a7af5`,
`jar_sha256=0ac890d75a6bef07fd070857174448c3a4d1818995b79e26cd26f68f9d7839d0` and
`image_id=9db593acb9b34db7dd904d29fc854f969078f638742004ae7cc602b1d1a076fb`. The remote
digest identifies the separate image built and pushed by CD from the same commit. Earlier CD
dispatch attempts failed in Quay OIDC authentication because the robot federation entries
required audience `quay` while the GitHub token carried `aud=https://github.com/JorvaCode`;
after the operator added that audience to the `staging` and `production` federation entries,
run `49864042858` succeeded. The temporary diagnostic change (PR #17) was reverted in PR #18
(`9eed185`). `ops/k8s/deployment.yml` is pinned to the new digest as versioned configuration;
no Kubernetes cluster deployment was performed. The `staging` environment remains a GitHub
environment on the Actions runner, not an external host, and production was not deployed.

## Release controls

| Control | Where | Behaviour |
| --- | --- | --- |
| Manual publication | `.github/workflows/cd.yml` | Only `workflow_dispatch`; a push to `main` does not publish. |
| Environment protection | GitHub environments `staging` and `production` | Deployment branch policy allows `main` only. |
| Digest deployment / rollback | `cd.yml` input `image_digest` | Validates `sha256:<64 hex>` and deploys that image by digest without build, publication or tag mutation. |
| Git tag immutability | GitHub ruleset `immutable-release-tags` (`refs/tags/*`) | Blocks update, force-push and deletion of release tags. |
| Image tag immutability | `cd.yml` step `Enforce immutable release tag` | Refuses to publish if the version tag already exists in Quay; `allow_republish=true` is the explicit override. |

The environments use a branch policy rather than required reviewers: GitHub does not let
the user who triggered a run approve its deployment, and the repository has one maintainer.
The manual dispatch remains the approval signal; the limitation is recorded in
`blueprint/changes/p11-tag-immutable-env.md` and
`blueprint/changes/p11-staging-rollback.md`.

## Environments
Common examples:
- Development
- Test
- Staging
- Production

The exact environments depend on the project.

## Information items
### Inputs
- **Versioned artifact** — the output of `10-packaging.md`, with its identity.
- **Environment inventory** — the environments, their configuration source, and their owners.
- **Promotion criteria** — the checks and approvals each environment requires, declared rather than assumed.
- **Delivered scope** — the `FR-nn`, `NFR-nn` and change identifiers the artifact carries, from `01-requirements.md` and the change records. This is the endpoint of the chain that starts in requirements and a release record without it can describe what exists but not what was asked for.

### Outputs
- **Release record** — the artifact version, the identity from packaging, the environments it reached, the timestamp of each promotion, and the requirements and changes it delivers. A release that delivers no requirement, a base release, says so.
- **Promotion result** — the automated checks and the approvals that allowed each promotion, recorded per environment.
- **Rollback plan** — how to return to the previous version, and the evidence that it was rehearsed rather than only written down.

## Quality gate
Each promotion that happened is recorded with the checks and approvals that allowed it, and the rollback plan names a target version that was verified to work. The release record names the requirements and changes it delivers, or states that it delivers none, and each named criterion has a check in the criterion coverage of `06-testing.md`. A reviewer who did not take part in the release reaches the same verdict on what shipped and on whether it can be withdrawn, and can answer which requirement the release satisfies without consulting its author.
