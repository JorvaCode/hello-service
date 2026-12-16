# Review: release 0.1.1 publication, staging deployment and registration

## Scope

Reviews `CHG-DEL-006`:

- release record `blueprint/delivery/release-0.1.1.md`;
- staging deployment record `blueprint/deployment/remote-staging-0.1.1.md`;
- manifest update `ops/k8s/deployment.yml` (version labels `0.1.1` and pinned digest);
- updates to the current-state Blueprint records (`11-continuous-delivery.md`,
  `12-deployment.md`, `packaging/hello-service.md`, `gates.md`,
  `improvements/continuous-improvements.md`, `observability/hello-service.md`,
  `13-observability.md`) and `README.md`.

## Evidence

- Version bump: commit `813907f0df62154d7528689937e95a3216882211` (PR #16, merged as
  `2cb9ad74647f0d0173a7089ab8bd347216701065`), setting version `0.1.1` in
  `build.gradle.kts` and `Dockerfile`.
- Final source commit on `main`: `9eed185f00945df193ff9742787b46901d7a7af5` (PR #18 reverting
  the temporary OIDC diagnostics from PR #17).
- CI run [49863364225](https://github.com/JorvaCode/hello-service/actions/runs/49863364225)
  on `9eed185`: `success`; `BUILD SUCCESSFUL`; artifacts `hello-service-0.1.1`,
  `artifact-metadata`, `gitleaks-report` and `trivy-report`.
- `artifact-metadata.json`: `version=0.1.1`, `commit_sha=9eed185...`,
  `jar_sha256=0ac890d75a6bef07fd070857174448c3a4d1818995b79e26cd26f68f9d7839d0`,
  `image_id=9db593acb9b34db7dd904d29fc854f969078f638742004ae7cc602b1d1a076fb`.
- CD run [49864042858](https://github.com/JorvaCode/hello-service/actions/runs/49864042858)
  on `9eed185`: `success`; `Resolved version=0.1.1`; published
  `quay.io/odysseia/hello-service:0.1.1@sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6`;
  deployed by digest to `staging`; smoke
  `SMOKE_OK target=staging code=200 content-type=text/plain;charset=UTF-8 body=Hello, World!`.
- Quay tag API: tag `0.1.1` maps to digest `e4c85a84...`, `last_modified`
  `Wed, 16 Dec 2026 17:51:00 -0000`.
- Source/test tree under `src/` is unchanged from `fc69901`; the 28-test evidence remains
  `blueprint/testing/observability-improvements.md`.

This is a self-review by the agent that produced the change and its evidence. It is not an
independent review.

## Board

### 1. Does the change match the requirement?

Yes. The change registers the already-published `0.1.1` release and updates the deployment
manifest to that release's version and immutable digest. It adds no new requirement and does
not alter the HTTP contract.

### 2. Is the release identity verifiable?

Yes. `blueprint/delivery/release-0.1.1.md` names the source commit `9eed185`, version bump
commit, CI and CD runs, JAR SHA-256, CI image ID, Quay tag and digest, publication timestamp
and deployment run. The CI artifact metadata and Quay tag API response confirm the values.

### 3. Are the CI checks present?

Yes. CI run `49863364225` on `9eed185` succeeded with build/test, gitleaks, Trivy and
packaging artifacts. The application/test sources did not change since the recorded 28-test
run at `fc69901`.

### 4. Is the deployment verified?

Yes. CD run `49864042858` published the version, resolved the pushed digest, deployed the
digest-derived image to `staging` and passed the `GET /api/hello` smoke test with `200`,
`text/plain;charset=UTF-8`, `Hello, World!`. The deployment record identifies the previous
`0.0.1-SNAPSHOT` staging state and the replacement with `0.1.1`.

### 5. Is the rollback path safe and stated?

The rollback path is stated: deploy the previous `0.1.0` digest
`sha256:0d8deffb7c8427c9f72be9496c6ad851e68b00fd147094d0df297db9e5c6ce17` through
`cd.yml`'s `image_digest` input. The mechanism was exercised on 2026-11-06, but a rollback
from `0.1.1` to `0.1.0` was not exercised and the pullability of the `0d8deff` digest was not
re-verified; F-01 requires a pullability check before selecting any rollback digest. This is
recorded as an open limitation, not hidden.

### 6. Are limitations stated?

Yes: no independent reviewer; `staging` runs on the GitHub Actions runner; production was not
deployed; `ops/k8s/deployment.yml` was not applied to a Kubernetes cluster; no Git tag
`0.1.1` was created; the eight alert rules remain definitions without deployed evaluation or
paging; the OIDC audience allowance is external Quay configuration.

### 7. Is the OIDC authorization failure handled safely?

Yes. The earlier failed dispatches stopped before publication. The temporary diagnostic
(PR #17) printed only OIDC claims and the Quay error response, not the token; it was reverted
in PR #18 before the successful run. The successful run used the existing keyless OIDC path.

## Findings

| ID | Severity | Finding | Disposition |
| --- | --- | --- | --- |
| R-01 | Info | No independent reviewer exists; this is a self-review by the agent that produced the change. | Recorded as a process limitation; independent approval remains unavailable. |
| R-02 | Info | The `staging` deployment runs on the GitHub Actions runner and production was not deployed. | Accepted and recorded as the PoC boundary; no external host or production deployment is claimed. |
| R-03 | Medium, open | A rollback from `0.1.1` to `0.1.0` was not exercised, and pullability of the `0d8deff` digest was not re-verified in this release. | Documented in the release, deployment and change records; verify pullability per F-01 before dispatching a rollback. The digest rollout mechanism was exercised on 2026-11-06. |
| R-04 | Info | No Git tag `0.1.1` was created; the only Git tag remains `0.1.0`. | Recorded; release identity is commit `9eed185` and Quay digest `sha256:e4c85a...`. The `immutable-release-tags` ruleset still protects `refs/tags/*`. |
| R-05 | Info, resolved | Early CD dispatches failed in `Authenticate Quay.io` with `Token audience is not allowed for this robot`. | Resolved by the operator adding `https://github.com/JorvaCode` to the OIDC audiences of the Quay robot federation entries for `staging` and `production`; run `49864042858` succeeded. Temporary diagnostic reverted in PR #18. |
| R-06 | Info | `ops/k8s/deployment.yml` pins the new digest but was not applied to a Kubernetes cluster. | Recorded as versioned configuration only; no cluster deployment is claimed. |

## Verdict

Approved for the recorded PoC release scope on the evidence above. The release identity,
publication, staging deployment and smoke verification are evidenced; limitations and the
unexercised `0.1.1` rollback are recorded. This review does not claim an independent approval
or a production deployment.

## Reviewer, independence and date

- Reviewer: OpenCode review assistant. It produced this change and its evidence, so this is a
  self-review, not an independent review.
- Independence limitation: the repository has one maintainer and no independent human
  reviewer is recorded.
- Date: 2026-12-16.
