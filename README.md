# 🛒 CartForge

## Why this project

I built CartForge to learn how software is actually delivered in production teams, not just how to write it. Every phase adds one real-world practice: containers, CI, Kubernetes, GitOps, monitoring, and security scanning.

![Status](https://img.shields.io/badge/status-in%20progress-orange)
![Java](https://img.shields.io/badge/Java-21-blue)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.2-green)
![Next.js](https://img.shields.io/badge/Next.js-frontend-black)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Minikube-326CE5)

## About

CartForge is intentionally small on features and serious on engineering. The goal is not the shop itself, but everything around it: how code travels from a commit to a running, monitored deployment, following the practices used in production teams.

## Architecture

```mermaid
flowchart LR
    Dev[Developer] -->|pull request| GH[GitHub]
    GH -->|scan| J[Jenkins]
    GO[cartforge-gitops<br/>Helm chart and values] -->|helm upgrade| J
    J -->|build, test, push| R[(Local registry)]
    J -->|deploy dev / staging / prod| K8s
    R -->|image pull| K8s
    subgraph K8s[Minikube cluster]
        ING[Ingress] --> FE[Next.js frontend] --> CAT[catalog-service] --> DB[(PostgreSQL)]
    end
    K8s -.planned.-> P[Prometheus] --> G[Grafana]
```

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js (TypeScript) |
| Backend | Java 21, Spring Boot 4.1.2, Spring Data JPA |
| Database | PostgreSQL + Flyway migrations |
| Containers | Docker, multi-stage builds |
| CI/CD | Jenkins (pipeline as code, Configuration as Code, Docker-in-Docker agent) |
| Orchestration | Kubernetes (Minikube), Helm |
| Observability | Prometheus, Grafana, Spring Actuator / Micrometer |
| Security | Trivy, SonarQube, OWASP Dependency-Check |

## Project structure

```
cartforge-app/
├── services/
│   └── catalog-service/    # Spring Boot API (products), Flyway migrations, Dockerfile
├── frontend/               # Next.js app, Dockerfile
├── ci/                     # Jenkins + local registry (docker compose, config as code)
├── docs/adr/               # Architecture decision records
├── Jenkinsfile             # CI pipeline
├── docker-compose.yml      # Full local stack: db + backend + frontend
├── CONTRIBUTING.md
└── README.md
```

Kubernetes configuration lives in the companion repository [cartforge-gitops](https://github.com/RedaQal/cartforge-gitops).

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products` | List all products |
| GET | `/api/products/{id}` | Get one product (404 if unknown) |
| GET | `/actuator/health` | Liveness and readiness probes |
| GET | `/actuator/prometheus` | Metrics for Prometheus |

## Container images

Multi-stage builds, non-root users, and dependency layer caching:

| Image | Base | Size (compressed) | Runs as |
|---|---|---|---|
| catalog-service | `eclipse-temurin:21-jre-alpine` | ~127 MB | non-root (`app`) |
| frontend | `node:24-alpine` (Next.js standalone output) | ~75 MB | non-root (`node`) |

Build tools (Maven, JDK, dev dependencies) stay in the build stage and never reach the final image.

## Repositories

- **cartforge-app**: application code (this repo)
- **cartforge-gitops**: Helm charts and Kubernetes manifests

## Engineering principles

- Trunk-based development with protected `main` and pull requests only
- Conventional Commits and SemVer releases
- 12-factor configuration: env vars, no secrets in Git
- Build once, promote the same image through dev → staging → prod
- Shift-left security: scans run in the pipeline, not after release
- Decisions documented as ADRs in [`docs/adr`](docs/adr)

## Roadmap

- [x] Phase 0: repository foundations
- [x] Phase 1: catalog-service + Next.js frontend (MVP)
- [x] Phase 2: Dockerfiles and docker-compose
- [x] Phase 3: Jenkins CI pipeline
- [x] Phase 4: Kubernetes deployment with Helm
- [x] Phase 5: CD with dev / staging / prod environments
- [ ] Phase 6: Prometheus and Grafana monitoring
- [ ] Phase 7: order-service, auth-service, API gateway, autoscaling
- [ ] Phase 8: hardening (NetworkPolicies, RBAC, backups)

## Getting started

CartForge can run with Docker Compose (quickest) or on Kubernetes (see [Kubernetes deployment](#kubernetes-deployment)).

### Run the whole stack (Docker only)

**Prerequisite:** Docker Desktop (or Docker Engine with Compose v2).

```bash
git clone https://github.com/RedaQal/cartforge-app.git
cd cartforge-app
docker compose up --build
```

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Catalog API | http://localhost:8080/api/products |
| Backend health | http://localhost:8080/actuator/health |
| Frontend health | http://localhost:3000/api/health |
| Prometheus metrics | http://localhost:8080/actuator/prometheus |

Stop everything with `docker compose down` (add `-v` to also delete the database volume).

### Local development (without containers for the apps)

**Prerequisites:** JDK 21, Node.js LTS, Docker (for PostgreSQL and Testcontainers).

```bash
# 1. database
docker compose up -d db

# 2. backend
cd services/catalog-service
./mvnw spring-boot:run

# 3. frontend (new terminal)
cd frontend
echo "CATALOG_API_URL=http://localhost:8080" > .env.local
npm install
npm run dev
```

### Run the tests

```bash
cd services/catalog-service
./mvnw verify      # integration tests use Testcontainers, Docker must be running
```
## CI pipeline

Jenkins runs locally in Docker and builds every branch and pull request of this repository through a multibranch pipeline defined in the [`Jenkinsfile`](Jenkinsfile).

| Stage | What it does |
|---|---|
| Prepare | Computes the image tag from the git commit SHA |
| Build & test (parallel) | Backend: `mvnw verify` with Testcontainers. Frontend: `npm ci`, lint, build |
| Docker build | Builds both images tagged with the commit SHA |
| Trivy scan | Optional (`RUN_TRIVY` build parameter): fails on HIGH/CRITICAL vulnerabilities |
| Push | `main` only: pushes images to the local registry as `registry:5000/<name>:<sha>` |

### Jenkins stack

The stack in [`ci/docker-compose.yml`](ci/docker-compose.yml) contains three containers:

| Service | Role |
|---|---|
| `jenkins` | Jenkins controller (UI on http://localhost:8090), configured only by code |
| `docker` | Private `docker:29-dind` daemon used by builds and Testcontainers (`DOCKER_HOST=tcp://docker:2375`) |
| `registry` | Local `registry:2` image store, published on `localhost:5000` and reachable in the Compose network as `registry:5000` |

Builds do **not** use the host Docker daemon: the host socket is not mounted. `docker:dind` is a privileged sidecar with its own image store persisted in the `docker-data` volume. This isolates CI from host Docker and makes Testcontainers work without host-address workarounds (see [ADR 0005](docs/adr/0005-jenkins-builds-in-docker-in-docker.md)). Compose also attaches Jenkins and the registry to the external `shop` network created by Minikube, so Jenkins can reach the cluster API and the cluster can pull from `registry:5000`.

Jenkins plugins (`ci/jenkins/plugins.txt`), credentials, users and the multibranch job are all defined in the image and in [`ci/jenkins/casc.yaml`](ci/jenkins/casc.yaml). The `cartforge-app` job is created by Configuration as Code through a Job DSL script: GitHub source, branch discovery (excluding branches already covered by a PR), PR head discovery, tag discovery (`v*`) and a scan every 5 minutes. The `pipeline-graph-view` plugin adds the modern Pipeline Graph View to the Jenkins UI.

### Start the CI stack

The Compose file joins the `shop` network owned by Minikube, so create the cluster first (see [cartforge-gitops](https://github.com/RedaQal/cartforge-gitops)), then:

```bash
cd ci
cp .env.example .env        # then edit the values (admin password, GitHub user and tokens)
docker compose up -d --build
```

Then run `bash scripts/bootstrap-cicd.sh` from `cartforge-gitops` once to create the namespaces, database secrets, Jenkins ServiceAccount and `ci/secrets/kubeconfig`.

Jenkins: http://localhost:8090. Local registry: `localhost:5000`. No manual job setup is needed: `docker compose up -d --build` bakes `plugins.txt` and `casc.yaml` into the Jenkins image.

### Check the pushed images

```bash
curl localhost:5000/v2/_catalog
curl localhost:5000/v2/catalog-service/tags/list
```

![Jenkins pipeline](docs/images/jenkins-pipeline.png)

## Continuous delivery

Promotion is driven by git events and recorded back into [cartforge-gitops](https://github.com/RedaQal/cartforge-gitops):

| Trigger | What Jenkins does |
|---|---|
| Pull request / feature branch | Builds and tests only; no images are pushed and nothing is deployed |
| Merge to `main` | Pushes both images tagged with the 7-character SHA, deploys `shop-dev` (Helm + smoke tests), then commits `deploy(dev): <sha>` to cartforge-gitops |
| Release tag `vX.Y.Z` | Does not rebuild: checks that the images for that commit already exist in the registry, deploys `shop-staging`, waits for **manual approval** (up to 30 minutes), then deploys `shop-prod` and commits `deploy(prod): <sha>` |

The same image digest is promoted through all environments; tags are only ever 7-character git SHAs, never `latest`. Each deployment runs `scripts/deploy.sh` from cartforge-gitops: it updates the image tag in `values-<env>.yaml`, runs `helm upgrade --install --wait`, smoke-tests the frontend and catalog health endpoints inside the namespace, and only after success commits and pushes the new values. Git therefore always shows the last **successful** deployment.

A release:

```bash
git switch main && git pull
git tag -a v0.1.0 -m "CartForge v0.1.0"
git push origin v0.1.0
```

Then open Jenkins, watch the `v0.1.0` job deploy staging and pause at **Approve production**, check `http://staging.shop.local`, and approve to promote to `http://shop.local`. Locally, add `127.0.0.1 dev.shop.local staging.shop.local shop.local` to the Windows hosts file and keep `minikube -p shop tunnel` running.

![Jenkins Pipeline Graph View for the v0.1.0 release](docs/images/jenkins-v0.1.0-release.png)

*The `v0.1.0` release pipeline on commit `376952c`, shown in Jenkins Pipeline Graph View. Build, test, Docker build, Trivy scan, Push and Deploy dev are skipped because the images were already built and deployed from `main`; the release run checks that the images exist, deploys staging, waits at the manual **Approve production** gate, then promotes the same images to production. Total run time: 3 minutes 8 seconds.*

## Kubernetes deployment

The chart, per-environment values and cluster bootstrap scripts live in [cartforge-gitops](https://github.com/RedaQal/cartforge-gitops). Jenkins builds and pushes images tagged with the git SHA, and the deployed version is a value stored in that repo.

| Piece | Kubernetes object |
|---|---|
| frontend | Deployment + Service, exposed through an Ingress |
| catalog-service | Deployment + Service (cluster-internal only) |
| PostgreSQL | StatefulSet + PersistentVolumeClaim |
| Configuration | environment variables, database credentials in a Secret (never in Git) |
| Health | liveness, readiness and startup probes on the Actuator and `/api/health` endpoints |

Quick start (details in the gitops README):

```bash
bash scripts/minikube-up.sh
helm upgrade --install cartforge charts/cartforge \
  -n shop-dev -f charts/cartforge/values-dev.yaml --wait
```

Namespaces `shop-dev`, `shop-staging` and `shop-prod` each run the same chart with their own values file (`values-dev.yaml`, `values-staging.yaml`, `values-prod.yaml`). Jenkins deploys dev automatically on every `main` build and promotes release tags through staging and prod as described in [Continuous delivery](#continuous-delivery).

![kubectl-get-pods](docs/images/kubectl-get-pods.png)

![app-on-minikube](docs/images/app-on-minikube.png)

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| `Could not transfer ... repo.maven.apache.org` or `bad address` during a build | Docker's DNS is flaky. Set `"dns": ["1.1.1.1", "8.8.8.8"]` in Docker Desktop → Settings → Docker Engine, then restart Docker. |
| `permission denied` on `./mvnw` in Jenkins | The script lost its executable bit on Windows. Run `git update-index --chmod=+x services/catalog-service/mvnw`. |
| `/bin/sh^M: bad interpreter` | Windows line endings. The repo's `.gitattributes` forces LF. Run `git add --renormalize .`. |
| Pipeline aborted during the Trivy stage | Trivy was downloading its large vulnerability databases. It is opt-in for that reason. |
| `ImagePullBackOff` in Kubernetes | The Minikube node can't reach the registry. See the troubleshooting section of cartforge-gitops. |
| First build takes ~15 minutes, later builds ~1 minute | The DinD image cache (`docker-data` volume) starts empty and has to pull base images and Maven/npm dependencies once. |
| `docker compose up` fails because network `shop` is not found | Start the Minikube profile `shop` first (`bash scripts/minikube-up.sh` in cartforge-gitops); Compose attaches Jenkins and the registry to that external network. |
| Jenkins job config was reset after editing `casc.yaml` | `casc.yaml` is the source of truth and is reapplied at startup or via **Manage Jenkins → Configuration as Code → Reload**. |
| `helm.exe` blocked: "Application Control policy has blocked this file" | Unsigned executables can be blocked on Windows. cartforge-gitops includes a script that runs Helm in a container. |
## License

MIT