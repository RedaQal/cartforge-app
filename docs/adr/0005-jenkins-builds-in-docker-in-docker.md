# 5. Run Jenkins builds in a Docker-in-Docker sidecar

Status: Accepted

Supersedes [ADR 0002](0002-jenkins-with-docker-socket.md). Amends the networking details of [ADR 0004](0004-local-registry-reached-as-registry-5000.md).

## Context

In ADR 0002 Jenkins mounted the host Docker socket (`/var/run/docker.sock`) and ran as root so builds could create images and start Testcontainers databases. Over time this caused three problems:

- Any pipeline step could control the host Docker daemon, which is effectively root access to the developer machine.
- Testcontainers containers were siblings on the host daemon, so reaching their mapped ports from Jenkins needed fragile host-address tricks (`host.docker.internal` / gateway IP).
- The registry and Jenkins containers had to be manually connected to the Minikube `shop` network after every recreation, which broke image pulls and `kubectl` access whenever a container was recreated.

## Decision

- Add a `docker:29-dind` service to `ci/docker-compose.yml` as the private build daemon for Jenkins.
  - It is `privileged: true`, disables TLS inside the isolated Compose network (`DOCKER_TLS_CERTDIR=""`, `--tls=false`), listens on `tcp://0.0.0.0:2375`, and is marked `--insecure-registry=registry:5000`.
  - Its image store lives in the `docker-data` named volume, separate from the host daemon.
- Jenkins no longer mounts the host Docker socket. It receives `DOCKER_HOST=tcp://docker:2375`, so `docker build`, `docker push` and Testcontainers all talk to the sidecar daemon.
- Images are tagged and pushed as `registry:5000/<name>:<sha>`. Compose places the registry on both the default network (service name `registry`) and the external `shop` network (alias `registry`), and attaches Jenkins to the default network plus `shop`, so Jenkins can reach both the registry and the Kubernetes API.
- The `shop` network is declared `external: true` in Compose. Compose owns the attachments; `scripts/bootstrap-cicd.sh` no longer runs `docker network connect` for Jenkins.

## Alternatives considered

- **Keep the host socket (ADR 0002):** fastest layer sharing with local Docker, but exposes the host daemon and keeps the Testcontainers/network workarounds.
- **Ephemeral Kubernetes agents or rootless BuildKit/Kaniko:** the right production answer, but too heavy for a single-laptop learning setup; still a good later improvement.
- **Docker-in-Docker with TLS enabled:** more secure if the daemon were exposed, but adds certificate distribution for no real gain on a private Compose network. The sidecar is not published to the host.

## Consequences

- Host Docker isolation: cleaning, pulling or breaking host images does not affect CI images, and a compromised build cannot use the host daemon through a socket. The sidecar is still privileged (Docker-in-Docker requires it), so this remains suitable only for trusted code on a local machine.
- The first build on a fresh `docker-data` volume is cold (~15 minutes) because it pulls base images and dependencies; later builds reuse the sidecar layer cache (about 1 minute for the `main` pipeline).
- The `docker-data` volume grows with images and build cache and is not touched by host `docker image prune`; prune it deliberately if disk space is tight.
- The Compose stack now requires the Minikube `shop` network to exist, so Minikube must be started before `docker compose up -d --build`.
- Compose recreating Jenkins or the registry restores the network attachments automatically, removing the manual reconnect step after container recreation.
