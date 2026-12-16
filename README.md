# hello-service

PoC mínimo de servicio HTTP usado para recorrer las fases del Software Engineering
Blueprint. No es un servicio de producción. La versión actual `0.1.1` se publicó en Quay
y se desplegó por digest en el entorno `staging` de GitHub el 2026-12-16; conserva los
registros históricos de `0.1.0` (release local, dos publicaciones remotas del 2026-11-01,
despliegue en `staging` y rollback remoto por digest del 2026-11-06).

## Alcance de cierre

El cierre aprobado cubre la PoC de `hello-service` con configuración de CI, despliegue
local, publicaciones remotas y despliegue/rollback remoto en `staging` mediante `cd.yml`.

- Las publicaciones remotas de `0.1.0` en Quay se realizaron el 2026-11-01 con `cd.yml`
  (runs 41332436297 y 41334455398); el digest de `0.1.0` es
  `sha256:0d8deffb7c8427c9f72be9496c6ad851e68b00fd147094d0df297db9e5c6ce17`.
- El 2026-12-16 se publicó la release `0.1.1` con `cd.yml` (run 49864042858) y se desplegó
  por digest en `staging` con smoke test correcto; el digest actual es
  `sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6`. Registros:
  `blueprint/delivery/release-0.1.1.md` y `blueprint/deployment/remote-staging-0.1.1.md`.
- El 2026-11-06 se desplegó el digest de `0.1.0` en el entorno `staging` (run 42241159036)
  y se ejecutó un rollback remoto por digest a `0.0.1-SNAPSHOT` (run 42241543717); aquel
  despliegue dejó `staging` en ese digest hasta el despliegue de `0.1.1` del 2026-12-16.
  El intento con el digest `4d06e51` falló con `manifest unknown` (run 42241318818) y queda
  registrado como F-01.
- El workflow `cd.yml` se ejecutó al fusionar los PR #5 y #6; ahora solo admite
  `workflow_dispatch` para evitar publicaciones automáticas. Desde el PR #13 acepta
  `target_environment` y `image_digest` para promover o revertir sin reconstruir.
- La revisión independiente de `REQ-STATUS-001` no se realizó; el cierre de P-07 registra
  una autoevaluación del mantenedor y no una aprobación independiente.
- No se crea `CHANGELOG.md`.
- El Blueprint no se declara formalmente validado.
- Los gates se cierran solo con su evidencia: P-02, P-06, P-07, P-10, P-11, P-12, P-13 y
  P-14 están cerrados; P-02, P-07, P-11, P-12, P-13 y P-14 registran autoevaluación del
  mantenedor porque no hay revisor independiente (ver `blueprint/gates.md`).
- El despliegue remoto se ejecuta en el runner de GitHub Actions, no en un host externo;
  no se reclama un despliegue de producción ni una aprobación independiente.

## Qué es y relación con el Blueprint

`hello-service` demuestra la implementación y verificación de dos requisitos:

- `REQ-HELLO-001`: `GET /api/hello`.
- `REQ-STATUS-001`: `GET /api/status` como señal de liveness.

El Blueprint se conserva como metodología reutilizable en `blueprint/`. Esta PoC no
demuestra por sí sola que el Blueprint esté formalmente validado.

## Tecnología y estructura del proyecto

`hello-service` es una aplicación Spring Boot 3.5.14 sobre Java 21, construida con Gradle
Wrapper 8.14.2 y JUnit Platform. Expone `GET /api/hello` y `GET /api/status`, e incluye
Spring Boot Actuator y Micrometer Registry Prometheus para probes y métricas.

- `src/main/java/com/example/hello/`: aplicación, handlers, filtro de `X-Request-ID` y
  access log.
- `src/test/`: pruebas JUnit de endpoints, handlers, Actuator, access log y reglas de
  alerta.
- `blueprint/`: artefactos de las fases del Software Engineering Blueprint (requisitos,
  ADR, diseño, pruebas, revisiones, entrega, despliegue, observabilidad y mejoras).
- `standards/` y `templates/`: estándares y plantillas del Blueprint.
- `.github/workflows/`: CI (`ci.yml`) y CD (`cd.yml`).
- `.opencode/` y `opencode.jsonc`: adaptador opcional de OpenCode (skills, subagente y
  permisos).
- `ops/`: manifiestos de Kubernetes y configuración de Prometheus/blackbox para el
  despliegue y la monitorización.
- `Dockerfile`: imagen OCI con usuario no root, puerto 8080 y labels de procedencia.

## OpenCode: configuración, skills y agentes

OpenCode es un adaptador opcional, no una dependencia del Blueprint (ADR-002 y ADR-005):
el núcleo normativo vive en `blueprint/`, `standards/` y `templates/`, y los skills solo
enrutan a él.

Configuración en `opencode.jsonc`:

- Permisos por defecto en `ask`.
- `read`, `glob`, `grep` y `list` permitidos; `read` pregunta para `.env` y `.env.*` y
  permite `*.env.example`.
- `edit` pregunta; `bash` pregunta salvo los comandos Git de solo lectura (`git status`,
  `git diff`, `git log`), que están permitidos.
- `git push` está denegado; `git add` y `git commit` preguntan; las tareas `gradlew test`
  y `gradlew build` preguntan.
- `external_directory` pregunta para evitar trabajar fuera del proyecto sin confirmación.

Skills en `.opencode/skills/<nombre>/SKILL.md`:

| Skill | Fases | Uso |
| --- | --- | --- |
| `blueprint` | 00–14 | Router general del ciclo de vida: tabla de fases, estándares y skills de fase. Para una pasada autónoma remite al subagente `blueprint-orchestrator`. |
| `blueprint-requirements` | 01–02 | Análisis y especificación de requisitos con criterios de aceptación verificables. |
| `blueprint-architecture` | 03–04 | Decisiones de arquitectura (ADR) y diseño técnico. |
| `blueprint-development` | 05–08 | Implementación, pruebas, revisión de código y calidad/seguridad. |
| `blueprint-cicd` | 09–14 | CI, packaging, entrega continua, despliegue, observabilidad y mejora continua. |

Agente en `.opencode/agents/blueprint-orchestrator.md`:

- `mode: subagent` y `temperature: 0.1`; permisos de lectura/edición de artefactos y
  `task`; sin `webfetch` ni `websearch`; `bash` pregunta salvo `git status`, `git log`,
  `git diff` y `ls`.
- Ejecuta una pasada autónoma por las fases 00–14: inventaría el repositorio, clasifica
  cada fase como `satisfied`, `partial`, `missing` o `not applicable` con evidencia, crea
  solo artefactos de blueprint faltantes y devuelve resumen, matriz de fases, hallazgos,
  artefactos creados y elementos no verificados.
- No modifica código de aplicación, configuración ni pipelines, y no hace commit, push ni
  abre pull requests.

## Operación y despliegue (`ops/`)

Las definiciones de `ops/` son configuración versionada; no hay evidencia registrada de
despliegue en un clúster Kubernetes ni de un stack Prometheus en ejecución. Los
despliegues verificados de la PoC son el local con Podman y `staging` en el runner de
GitHub Actions.

Kubernetes (`ops/k8s/`):

| Archivo | Contenido |
| --- | --- |
| `namespace.yml` | Namespace `hello-service`. |
| `deployment.yml` | Deployment de 3 réplicas con `version: 0.1.1` y la imagen fijada por digest (`quay.io/odysseia/hello-service@sha256:e4c85a84...`), puerto 8080, requests `100m`/`128Mi`, límites `500m`/`512Mi` y probes HTTP `GET /api/hello` (liveness cada 10 s, readiness cada 5 s). |
| `service.yml` | Service `ClusterIP` en el puerto 8080. |
| `ingress.yml` | Ingress nginx para `hello-service.local` con TLS (`hello-service-tls`) y prefijo `/` hacia el service. |
| `ingress-lb.yml` | Service `LoadBalancer` del controlador `ingress-nginx` (namespace `ingress-nginx`, puertos 80 y 443). |
| `monitoring.yml` | Deployments y services de `prometheus` (puerto 9090, Service `LoadBalancer`) y `blackbox-exporter` (puerto 9115); montan los ConfigMap `prometheus-config` y `blackbox-config`, que no se definen en este repositorio. |

Monitorización (`ops/prometheus/`):

| Archivo | Contenido |
| --- | --- |
| `README.md` | Indica que son evidencias de configuración de `IMP-001`, `IMP-003`, `IMP-004` e `IMP-005`, no un stack desplegado, y documenta scrape, probes y validación con `promtool`. |
| `prometheus.yml` | Scrape cada 15 s, carga de `hello-service-alerts.yml` y cuatro jobs: `hello-service` sobre `/actuator/prometheus` y sondas blackbox para liveness, readiness y contrato `/api/hello`. |
| `blackbox.yml` | Módulo `http_2xx` (GET HTTP/1.1 o HTTP/2.0, timeout 5 s, solo código 200). |
| `hello-service-alerts.yml` | Reglas de alerta para las ocho señales de observabilidad (caída, tasa 5xx, probes, contrato, latencia, reinicio y correlación), con `severity`, `service`, `summary`, `description` y `runbook_url`. |

El flujo de entrega asociado está en `.github/workflows/ci.yml` y
`.github/workflows/cd.yml`: CI construye, prueba, escanea secretos y dependencias y produce
la imagen OCI sin publicar; CD se dispara solo con `workflow_dispatch`, acepta
`target_environment` (`staging` o `production`) e `image_digest` opcional, publica en Quay
con digest inmutable o despliega un digest existente, y ejecuta el smoke test
`GET /api/hello`.

## Requisitos previos

Entorno registrado para la evidencia actual:

- Windows y PowerShell 5.1.
- Java 21.
- Gradle Wrapper 8.14.2 incluido en el repositorio.
- Caché local de dependencias si se ejecuta Gradle con `--offline`.

Las pruebas locales documentadas no requieren servicios externos, base de datos, secretos
ni configuración de Quay; la publicación remota usa la configuración de Quay del
repositorio.

## Ejecución local

Procedimiento verificado el 2026-10-30 sobre `870500c` con Java 21 y Podman. Desde la
raíz del repositorio en Windows PowerShell 5.1:

```powershell
.\gradlew.bat clean build --offline --no-daemon --console=plain
$sha = (git rev-parse HEAD).Trim()
podman build --build-arg APP_VERSION=0.1.0 --build-arg CI_REPOSITORY=JorvaCode/hello-service --build-arg CI_SHA=$sha -t localhost/hello-service:0.1.0 .
podman run -d --name hello-service -p 18080:8080 localhost/hello-service:0.1.0
Invoke-WebRequest -Uri 'http://127.0.0.1:18080/api/hello' -UseBasicParsing
Invoke-WebRequest -Uri 'http://127.0.0.1:18080/api/status' -UseBasicParsing
podman stop hello-service
podman rm hello-service
```

Prerrequisitos: Java 21, una máquina Podman en ejecución y las dependencias de Gradle en
la caché local para `--offline`.

Evidencia: `blueprint/deployment/local-0.1.0.md` registra el despliegue, la verificación
posterior y el rollback ejercitado. `blueprint/testing/api-status-endpoint.md` conserva
la ejecución histórica en `127.0.0.1:18080`.

## Pruebas

Comando registrado para Windows PowerShell 5.1:

```powershell
.\gradlew.bat clean test --offline --no-daemon --console=plain
```

El flag `--offline` requiere que las dependencias estén disponibles en la caché local.
No se documenta una variante equivalente para otros shells que incluya los mismos
parámetros que el comando de PowerShell.

Resultado histórico en `blueprint/testing/api-status-endpoint.md`:

- `BUILD SUCCESSFUL`.
- 17 tests, 0 fallos, 0 errores, 0 omitidos.
- Base histórica: commit `f2b03e5f8d8306192922051dbf6359e23a9a0ee2`, fecha 2026-10-27.
- Repetición: 17 tests sobre `870500c` el 2026-10-30, como parte de la promoción local.

Resultado actual en `blueprint/testing/observability-improvements.md`:

- `BUILD SUCCESSFUL`.
- 28 tests, 0 fallos, 0 errores, 0 omitidos.
- Commit `37533139e1c950d49050eb584c2d9e0e3de4e932`, fecha 2026-11-06.
- Añade 11 pruebas de Actuator, probes, exposición, access log, contador de correlación y
  reglas de alerta; run 42239560605 en `fc69901`, `success`.
- La release `0.1.1` no cambia `src/`; CI run `49863364225` sobre `9eed185` pasó
  `BUILD SUCCESSFUL` con la misma suite y generó los artefactos de packaging y escaneos.

## Endpoints implementados

| Endpoint | Comportamiento documentado | Evidencia |
|---|---|---|
| `GET /api/hello` | `200`, `text/plain`, cuerpo `Hello, World!`; métodos no soportados `405`; ruta desconocida `404` | `blueprint/requirements/hello-endpoint.md`, `blueprint/reviews/hello-endpoint.md` |
| `GET /api/status` | `200`, `application/json`, cuerpo exacto `{"status":"UP"}`, `X-Request-ID`; `HEAD`/`OPTIONS` permitidos; métodos no soportados `405` con `Allow` que contiene `GET` | `blueprint/requirements/api-status-endpoint.md`, `blueprint/testing/api-status-endpoint.md` |
| `GET /actuator/health/liveness` y `GET /actuator/health/readiness` | `200` y cuerpo con `"status":"UP"` cuando el contexto está listo; readiness no comprueba dependencias externas porque no existen | `blueprint/testing/observability-improvements.md`, ADR-014 |
| `GET /actuator/prometheus` | `200`, formato Prometheus, métricas JVM y etiqueta `application="hello-service"` | `blueprint/testing/observability-improvements.md`, ADR-014 |

`/api/status` es una señal de liveness de la aplicación, no un readiness check ni un health
check de dependencias. `/actuator/health/readiness` es la señal separada para orquestadores.
Los endpoints de Actuator no están autenticados en el límite local; `health` oculta detalles y
`/actuator/env` no está expuesto (`404`).

`REQ-HELLO-001` y `REQ-STATUS-001` tienen registro de revisión. La revisión de
`REQ-STATUS-001` la realizó el asistente OpenCode, no un revisor humano independiente;
esa aprobación sigue pendiente y no debe presentarse como obtenida.

## Estado de CI, despliegue local, publicación remota y rollback

| Área | Evidencia de configuración | Evidencia de ejecución real | Estado |
|---|---|---|---|
| CI | `.github/workflows/ci.yml` define un único job de build/test, escaneo de secretos, escaneo de vulnerabilidades de dependencias sobre `gradle.lockfile`, construcción de la imagen y registro de su identidad; no contiene ruta de publicación | Run `49863364225` sobre `9eed185` (release `0.1.1`), `success`; runs históricos 13 sobre `2e54476`, 41610069726 sobre `8ea03d9` y 42239560605 sobre `fc69901`, todos `success` | Configuración validada por ejecución real; escaneo de dependencias `VERIFICADO` |
| Packaging | Versión `0.1.1`, JAR ejecutable, imagen OCI con labels de procedencia, identidad, escaneo gitleaks y escaneo Trivy de dependencias con lockfile | Run `49863364225` sobre `9eed185`: `artifact-metadata` (`version=0.1.1`, `jar_sha256=0ac890...`, `image_id=9db593...`), `hello-service-0.1.1`, `gitleaks-report` y `trivy-report`; runs históricos 13 y 41610069726 para `0.1.0`/observabilidad | P-10 `CLOSED`; escaneo de dependencias `VERIFICADO` |
| Pruebas locales | Gradle Wrapper y suite automatizada | 17 tests históricos sobre `f2b03e5`, `72c2ad5` y `870500c`; 28 tests sobre `3753313` el 2026-11-06; CI run `49863364225` sobre `9eed185` con `src/` sin cambios | Suite actual verde; run `49863364225` `success` |
| Despliegue local | `Dockerfile` OCI, usuario no-root, puerto `8080` y entrypoint del JAR | Procedimiento reproducible verificado el 2026-10-30: build local, imagen `0.1.0`, contenedor como `appuser`, probes en `127.0.0.1:18080` y rollback a `0.0.1-SNAPSHOT` | Procedimiento verificado; registro en `blueprint/deployment/local-0.1.0.md` |
| Release local, staging y rollback / P-11 y P-12 | Versión `0.1.1`, imagen fijada por digest en `ops/k8s/deployment.yml`; `cd.yml` con `target_environment` e `image_digest` | Promoción local de `0.1.0` registrada el 2026-10-30; rollback local ejercitado; despliegue de `0.1.0` en `staging` y rollback remoto por digest el 2026-11-06; release `0.1.1` publicada y desplegada en `staging` el 2026-12-16 (run `49864042858`, smoke `200`); intento fallido con `4d06e51` (run `42241318818`) | P-11/P-12 `CLOSED` con autoevaluación; `staging` queda en `0.1.1`; rollback desde `0.1.1` no ejercitado; sin aprobación independiente |
| Observabilidad / P-13 | Logs estructurados con `requestId`, `/api/status` liveness, Actuator liveness/readiness, métricas Prometheus, access log correlacionado y ocho reglas de alerta Prometheus; sin Prometheus/Alertmanager desplegados, dashboard ni evaluación | Registro en `blueprint/observability/hello-service.md`; 28 tests en `blueprint/testing/observability-improvements.md`; reglas en `ops/prometheus/hello-service-alerts.yml`; señales empaquetadas por primera vez en `0.1.1` | P-13 `CLOSED` con señales automatizadas y alertas definidas; evaluación y paging manuales; sin aprobación independiente |
| Mejora continua / P-14 | Registro de mejoras con propietario, artefacto y fuente de feedback; `IMP-001`, `IMP-003`, `IMP-004` e `IMP-005` implementados post-cierre; `IMP-004` a nivel de definición | Registro y cierre en `blueprint/improvements/continuous-improvements.md`; revisiones `continuous-improvement-closure.md` y `observability-improvements.md` | P-14 `CLOSED` para el registro; todos los bucles cerrados, `IMP-004` sin stack desplegado; sin aprobación independiente |
| CD / Quay | `.github/workflows/cd.yml` contiene pasos de OIDC, login y push a Quay; el único disparador es `workflow_dispatch`; acepta `target_environment` e `image_digest` | Run `49864042858` sobre `9eed185`: `success`; imagen `quay.io/odysseia/hello-service:0.1.1`, digest actual `sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6`, deploy por digest y smoke test `GET /api/hello` -> `200`; runs históricos 41332436297 y 41334455398 (`0.1.0`), 42241159036 y 42241543717 (staging y rollback) | Publicación remota de `0.1.1` completada; publicación automática deshabilitada; promoción a `staging` ejecutada; el despliegue corre en el runner de Actions |

## Publicación remota

### Release 0.1.1 (2026-12-16)

La release `0.1.1` se publicó el 2026-12-16 desde `main` en `9eed185` con `cd.yml` (OIDC
keyless) y se desplegó por digest en `staging`:

- Imagen: `quay.io/odysseia/hello-service:0.1.1`.
- Digest actual: `sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6`.
- CI run `49863364225` (`success`); CD run `49864042858` (`success`), smoke
  `GET /api/hello` -> `200`, `text/plain;charset=UTF-8`, `Hello, World!`.
- Los intentos previos de CD fallaron en la autenticación OIDC con Quay porque la
  federación del robot exigía un audience que el token de GitHub no incluía
  (`aud=https://github.com/JorvaCode`); tras añadir ese audience a las entradas `staging`
  y `production` del robot, el run `49864042858` pasó. El diagnóstico temporal de los
  PR #17/#18 se revirtió antes de la release.
- La release empaqueta los cambios de observabilidad ya implementados y actualiza
  `ops/k8s/deployment.yml` a `version: 0.1.1` con el digest; el manifiesto es
  configuración versionada y no se aplicó a un clúster.
- Registros: `blueprint/delivery/release-0.1.1.md`,
  `blueprint/deployment/remote-staging-0.1.1.md`, `blueprint/changes/release-0.1.1.md` y
  `blueprint/reviews/release-0.1.1.md`.

### Publicaciones de 0.1.0 (2026-11-01)

La publicación remota de `0.1.0` se realizó dos veces el 2026-11-01. La primera al
fusionar el PR #5, que disparó `cd.yml` sobre `c7d3a86`; la segunda al fusionar el PR #6
sobre `21772cc`, después de que el intento de deshabilitar el workflow no impidiera la
ejecución. El workflow usó autenticación OIDC y publicó en el namespace `odysseia`:

- Imagen: `quay.io/odysseia/hello-service:0.1.0`.
- Digest de `0.1.0` (superado por `0.1.1`): `sha256:0d8deffb7c8427c9f72be9496c6ad851e68b00fd147094d0df297db9e5c6ce17`.
- Primer digest, superado: `sha256:4d06e515314b5efeb20d03133a88cfe9ad0ee8d7fd6a287a1dd84b886e6de31b`.
- Deploy por digest y smoke test `GET /api/hello` -> `200`, `text/plain;charset=UTF-8`,
  `Hello, World!`.
- CI runs 41332436321 y 41334455181; CD runs 41332436297 y 41334455398, ambos `success`.
- El registro local de `0.1.0` sigue en `blueprint/delivery/release-0.1.0.md`; los eventos
  remotos se registran en `blueprint/changes/p11-remote-publication.md`.
- `cd.yml` ahora solo admite `workflow_dispatch`; un push a `main` no publica.
- Se añaden controles de publicación: entornos `staging` y `production` protegidos por rama `main`, guardia de inmutabilidad por tag en Quay (se rechaza reutilizar un tag existente salvo `allow_republish=true`) y un ruleset de GitHub que protege `refs/tags/*`.

El tag `0.1.0` queda protegido contra movimientos/borrados por ruleset; si ya existe en Quay, `cd.yml` lo rechaza por defecto. El digest es la identidad inmutable del artefacto. La release `0.1.1` no tiene tag Git; su identidad es el commit `9eed185` y el digest `e4c85a84...` en Quay.

## Despliegue en staging y rollback remoto

### Release 0.1.1 (2026-12-16)

El 2026-12-16, desde `main` en `9eed185`, `cd.yml` publicó `0.1.1` y desplegó por digest
la imagen resultante en el entorno `staging` (run 49864042858, `success`; smoke
`GET /api/hello` -> `200`, `text/plain;charset=UTF-8`, `Hello, World!`). El digest
desplegado es
`sha256:e4c85a843a50945ac159ce036dd026d87cc9a832c7432df975609f092e9d93e6`. El despliegue
reemplazó el estado anterior de `staging`, que era el digest de `0.0.1-SNAPSHOT` tras el
rollback del 2026-11-06.

No se ha ejercitado un rollback desde `0.1.1`. El plan es desplegar por digest la release
anterior `0.1.0`
(`sha256:0d8deffb7c8427c9f72be9496c6ad851e68b00fd147094d0df297db9e5c6ce17`) mediante
`image_digest`, verificando antes que el digest sea extraíble (F-01). El mecanismo de
despliegue/rollback por digest se ejercitó el 2026-11-06. `ops/k8s/deployment.yml` fija
`version: 0.1.1` y ese digest; es configuración versionada, no un despliegue en clúster.
Registros: `blueprint/deployment/remote-staging-0.1.1.md`,
`blueprint/changes/release-0.1.1.md` y `blueprint/reviews/release-0.1.1.md`.

### Release 0.1.0 (2026-11-06)

El 2026-11-06, desde `main` en `6d5fa89`, `cd.yml` desplegó el digest de `0.1.0`
en el entorno `staging` sin reconstruir ni publicar (run 42241159036, `success`; smoke
`GET /api/hello` -> `200`, `text/plain;charset=UTF-8`, `Hello, World!`). Después se
ejercitó un rollback remoto por digest al artefacto `0.0.1-SNAPSHOT`
(`sha256:81ca2f236241fe443f4d1633b254dcc2b90e32fd3bc07b35e5969be3e7e9b833`) con el run
42241543717, también `success` y con el mismo smoke test. Aquel despliegue dejó `staging`
en ese digest hasta el despliegue de `0.1.1`.

El primer intento de rollback usó el digest `4d06e51` del `0.1.0` superado; Quay lo listaba
en la API de tags pero la extracción falló con `manifest unknown` (run 42241318818). El
fallo queda como F-01 y el procedimiento exige verificar que el digest sea extraíble antes
de elegirlo. El despliegue se ejecuta en el runner de GitHub Actions, no en un host externo;
no se reclama producción ni aprobación independiente. Registros:
`blueprint/deployment/remote-staging-0.1.0.md`,
`blueprint/testing/staging-rollback.md`, `blueprint/changes/p11-staging-rollback.md` y
`blueprint/reviews/staging-rollback.md`.

## Observabilidad

El registro de observabilidad de la PoC local está en
`blueprint/observability/hello-service.md`. Documenta el contexto de operación, los logs
estructurados, la correlación por `X-Request-ID`, la señal de liveness `/api/status`, las
probes de Actuator, las métricas Prometheus, el access log, ocho reglas de alerta, siete modos
de fallo y un runbook con nueve procedimientos.

- La instrumentación es automática (probes, métricas y access log) y las reglas de alerta están
  definidas en `ops/prometheus/hello-service-alerts.yml`; no hay Prometheus, Alertmanager,
  blackbox exporter, dashboard, backend de métricas ni paging desplegados, así que ninguna regla
  se evalúa ni se enruta.
- El access log emite una línea INFO por petición con método, path, estado, duración y
  `requestId`; no registra query string, cabeceras ni cuerpos. Si falta el `requestId`,
  incrementa `hello_service_access_log_missing_request_id_total`.
- La correlación se verificó en una ruta de error (`POST /api/hello` -> `405`) con
  `X-Request-ID: p13-correlation-test`; el mismo valor aparece en la cabecera de respuesta y
  en el access log.
- El runbook cubre arranque, liveness, contrato, `5xx`, conflicto de puerto, correlación,
  inspección de señales y rollback a `0.0.1-SNAPSHOT`.
- La revisión es una autoevaluación del mantenedor en
  `blueprint/reviews/observability-improvements.md`; no es una aprobación independiente.

## Mejora continua

El registro de mejora continua está en
`blueprint/improvements/continuous-improvements.md`. Cada uno de los cinco items
(`IMP-001` … `IMP-005`) nombra un propietario, el artefacto que cambiaría y la fuente de
feedback que lo originó.

- `IMP-002` se implementó el 2026-11-02 con un escaneo Trivy sobre `gradle.lockfile`.
- `IMP-001` (métricas), `IMP-003` (readiness) e `IMP-005` (access log) se implementaron el
  2026-11-03 bajo `REQ-OBS-001`; `IMP-004` (reglas de alerta) se implementó a nivel de
  definición bajo `REQ-OBS-002`, sin desplegar el stack de evaluación ni paging.
- En aquel momento se añadió el requisito `REQ-OBS-001` sin crear una versión nueva; la
  release `0.1.1` del 2026-12-16 empaqueta después esos cambios y se publica en Quay.
- El cierre de la fase 14 está en el registro y en
  `blueprint/reviews/continuous-improvement-closure.md`; la implementación post-cierre se
  revisa en `blueprint/reviews/observability-improvements.md`; ambas son autoevaluaciones del
  mantenedor, no aprobaciones independientes.
- Los bucles de `IMP-001`, `IMP-002`, `IMP-003`, `IMP-004` e `IMP-005` quedan cerrados;
  `IMP-004` se limita a la definición de reglas y documentación de scrape/probes.

## Limitaciones conocidas

- `REQ-STATUS-001` no tiene revisión independiente realizada; la revisión de entrega es
  una autoevaluación, no una aprobación independiente.
- El Blueprint permanece `NO VERIFICADO` en cuanto a validación formal.
- No se crea `CHANGELOG.md`; el registro de la release actual es
  `blueprint/delivery/release-0.1.1.md` y el de `0.1.0` se conserva en
  `blueprint/delivery/release-0.1.0.md`.
- P-02, P-06, P-07, P-10, P-11, P-12, P-13 y P-14 están cerrados; P-02, P-07, P-11, P-12,
  P-13 y P-14 registran autoevaluación del mantenedor y no una aprobación independiente
  (definidos en `blueprint/gates.md`).
- `cd.yml` se ejecutó al fusionar los PR #5 y #6 y publicó `0.1.0` dos veces; el trigger
  automático se eliminó y ahora solo admite `workflow_dispatch`.
- La publicación remota de `0.1.1` tiene evidencia de ejecución y digest registrado; la
  promoción local de `0.1.0` sigue registrada y su rollback fue ejercitado. No se ha
  ejercitado un rollback desde `0.1.1` a `0.1.0`; el plan exige verificar antes la
  extraibilidad del digest anterior (F-01).
- El 2026-11-06 se ejecutó una promoción remota al entorno `staging` de GitHub y un rollback
  remoto por digest; el 2026-12-16 se desplegó allí la release `0.1.1` (run 49864042858).
  El contenedor corre en el runner de Actions, no en un host staging externo. El tag Git
  `refs/tags/*` está protegido por ruleset; no se creó tag Git `0.1.1`. La publicación
  rechaza reutilizar un tag existente en Quay por defecto; el tag remoto `0.1.0` ya existente
  no se reescribe sin `allow_republish=true` (decisión explícita del operador). El manifiesto
  `ops/k8s/deployment.yml` fija el digest de `0.1.1` como configuración versionada, sin
  despliegue en clúster.
- No hay despliegue en un host de producción; `staging` es un entorno de GitHub sobre el
  runner. Hay probes de Actuator y `readiness` separada de `/api/status`; `readiness` está
  `UP` porque no hay dependencias externas.
- Hay ocho reglas de alerta versionadas, pero no hay Prometheus, Alertmanager, blackbox
  exporter, dashboard, backend de métricas, trazas ni retención/envío del access log; la
  evaluación y el paging siguen siendo manuales y el runbook está en
  `blueprint/observability/hello-service.md`.
- `IMP-001`, `IMP-002`, `IMP-003`, `IMP-004` e `IMP-005` están implementados y sus bucles
  cerrados; `IMP-004` se cierra a nivel de definición, sin stack desplegado.
- El escaneo de dependencias acepta dos CVEs críticos de `spring-webmvc` en `.trivyignore`
  porque el servicio no usa `XsltView` ni Server-Sent Events y la corrección requiere
  Spring Framework 7.0.9.

## Documentación

- [Requisito `/api/hello`](blueprint/requirements/hello-endpoint.md)
- [Requisito `/api/status`](blueprint/requirements/api-status-endpoint.md)
- [Revisión de `/api/hello`](blueprint/reviews/hello-endpoint.md)
- [Revisión de `/api/status`](blueprint/reviews/api-status-endpoint.md)
- [Evidencia de pruebas de `/api/status`](blueprint/testing/api-status-endpoint.md)
- [Packaging](blueprint/packaging/hello-service.md)
- [Release 0.1.1](blueprint/delivery/release-0.1.1.md)
- [Despliegue y rollback en staging 0.1.1](blueprint/deployment/remote-staging-0.1.1.md)
- [Cambio de release 0.1.1](blueprint/changes/release-0.1.1.md)
- [Revisión de release 0.1.1](blueprint/reviews/release-0.1.1.md)
- [Release 0.1.0](blueprint/delivery/release-0.1.0.md)
- [Despliegue local 0.1.0](blueprint/deployment/local-0.1.0.md)
- [Cambio de publicación remota](blueprint/changes/p11-remote-publication.md)
- [Revisión de publicación remota](blueprint/reviews/remote-publication.md)
- [Despliegue y rollback en staging](blueprint/deployment/remote-staging-0.1.0.md)
- [Evidencia de pruebas de staging/rollback](blueprint/testing/staging-rollback.md)
- [Cambio de staging/rollback](blueprint/changes/p11-staging-rollback.md)
- [Revisión de staging/rollback](blueprint/reviews/staging-rollback.md)
- [Requisito de observabilidad](blueprint/requirements/observability-improvements.md)
- [Arquitectura de observabilidad](blueprint/architecture/observability-improvements.md)
- [ADR-014](blueprint/architecture/adr/adr-014-observability-stack.md)
- [Observabilidad local](blueprint/observability/hello-service.md)
- [Evidencia de pruebas de observabilidad](blueprint/testing/observability-improvements.md)
- [Revisión de observabilidad](blueprint/reviews/observability-improvements.md)
- [Revisión de observabilidad original](blueprint/reviews/observability-closure.md)
- [Cambio de observabilidad](blueprint/changes/observability-improvements.md)
- [Cambio de observabilidad original](blueprint/changes/p13-observability.md)
- [Revisión del cierre de entrega](blueprint/reviews/delivery-closure.md)
- [Gates de cierre](blueprint/gates.md)
- [Blueprint — Continuous Delivery](blueprint/11-continuous-delivery.md)
- [Blueprint — Deployment](blueprint/12-deployment.md)
- [Blueprint — Observability](blueprint/13-observability.md)
- [Definición de terminado](standards/definition-of-done.md)
- [Mejoras continuas](blueprint/improvements/continuous-improvements.md)
- [Revisión de mejora continua](blueprint/reviews/continuous-improvement-closure.md)
- [Cambio de mejora continua](blueprint/changes/p14-continuous-improvement.md)
- [Blueprint — Feedback and Continuous Improvement](blueprint/14-continuous-improvement.md)
- [Workflow CI](.github/workflows/ci.yml)
- [Workflow CD](.github/workflows/cd.yml)
- [Configuración de OpenCode](opencode.jsonc)
- [Agente blueprint-orchestrator](.opencode/agents/blueprint-orchestrator.md)
- [Skill blueprint](.opencode/skills/blueprint/SKILL.md)
- [Manifiesto Kubernetes de deployment](ops/k8s/deployment.yml)
- [Configuración de Prometheus](ops/prometheus/prometheus.yml)
- [Reglas de alerta de hello-service](ops/prometheus/hello-service-alerts.yml)
- [README de ops/prometheus](ops/prometheus/README.md)
- [Dockerfile](Dockerfile)
