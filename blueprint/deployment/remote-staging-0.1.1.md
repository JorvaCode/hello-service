# Remote staging deployment - `0.1.1`

## Deployment identity

| Field | Value |
| --- | --- |
| Environment | `staging` (GitHub environment restricted to `main`) |
| Source commit | `9eed185f00945df193ff9742787b46901d7a7af5` |
| Strategy | `cd.yml` publish-and-deploy: publish tag `0.1.1` to Quay, resolve the pushed digest and replace the `hello-service-cd` Podman container with the digest-derived image; no rebuild after publication |
| Version | `0.1.1` |
| Image tag | `quay.io/odysseia/hello-service:0.1.1` |
| Deployed digest | `sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6` |
| Deployed image | `quay.io/odysseia/hello-service@sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6` |
| Deployment run | [49864042858](https://github.com/JorvaCode/hello-service/actions/runs/49864042858), `success` |
| Deployment timestamp | 2026-12-16T17:49:57Z to 2026-12-16T17:51:27Z (smoke at 2026-12-16T17:51:07Z) |
| Approval | Solo-maintainer `workflow_dispatch`; no independent approval |
| CD artifact | `image-digest` id `17030641984` |

## Previous environment state

After the 2026-11-06 rollback exercise, `staging` was left on the `0.0.1-SNAPSHOT` digest
`sha256:81ca2f236241fe443f4d1633b254dcc2b90e32fd3bc07b35e5969be3e7e9b833`, recorded in
`blueprint/deployment/remote-staging-0.1.0.md`. The 2026-12-16 deployment replaced that
container with `0.1.1`.

## Post-deployment verification

- `Resolved version=0.1.1`.
- `Published quay.io/odysseia/hello-service:0.1.1@sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6`.
- `Resolved publish deployment: quay.io/odysseia/hello-service@sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6`.
- Podman started the digest-derived image in the `staging` environment.
- `GET /api/hello` returned `200`, `text/plain;charset=UTF-8`, `Hello, World!`.
- Evidence log: `SMOKE_OK target=staging code=200 content-type=text/plain;charset=UTF-8
  body=Hello, World!`
- Quay tag API: tag `0.1.1` maps to the deployed digest; `last_modified` `Wed, 16 Dec 2026
  17:51:00 -0000`.

## Remote rollback

No rollback from `0.1.1` was exercised during this deployment. The planned rollback target is
the previous release `0.1.0`:

| Field | Value |
| --- | --- |
| Rollback target digest | `sha256:0d8deffb7c8427c9f72be9496c6ad851e68b00fd147094d0df297db9e5c6ce17` |
| Tag association | `0.1.0` (still active in the Quay tag API) |
| Rollback path | `cd.yml` `workflow_dispatch` with `target_environment=staging`, `image_digest=<digest>`, `allow_republish=false` |
| Rollback mechanism evidence | Digest rollout exercised on 2026-11-06 by run [42241543717](https://github.com/JorvaCode/hello-service/actions/runs/42241543717) to `0.0.1-SNAPSHOT`; the `0.1.0` digest was also deployed by digest on 2026-11-06 by run [42241159036](https://github.com/JorvaCode/hello-service/actions/runs/42241159036) |
| Pullability check | Required before rollback: on 2026-11-06 the superseded `0.1.0` digest `4d06e51` was listed by Quay but returned `manifest unknown` (F-01). The pullability of the `0d8deff` digest has not been re-verified in this release. |

Rollback is a container replacement; `hello-service` has no persistent state or schema
migration to reverse.

## Kubernetes manifest

`ops/k8s/deployment.yml` is updated to `version: 0.1.1` in the metadata and pod-template
labels and pins the image to
`quay.io/odysseia/hello-service@sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6`.
This is versioned configuration only; no Kubernetes cluster deployment was performed or is
claimed.

## Boundary

The GitHub `staging` environment is the selected deployment target, but the container runs
on the GitHub Actions runner. No external staging host, orchestrator or load balancer is part
of this PoC, and no production deployment is claimed. Approval is a solo-maintainer
`workflow_dispatch`; no independent approval is claimed.

## Records

- Release: `blueprint/delivery/release-0.1.1.md`.
- Change: `blueprint/changes/release-0.1.1.md`.
- Review: `blueprint/reviews/release-0.1.1.md`.
- Continuous delivery: `blueprint/11-continuous-delivery.md`.
- Deployment: `blueprint/12-deployment.md`.
- Previous staging deployment and rollback: `blueprint/deployment/remote-staging-0.1.0.md`.
