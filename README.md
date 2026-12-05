# oci-mariadb

A rootless, hardened MariaDB container image (`mariadb:12.3-ubi` Red Hat UBI base) and reusable Helm chart designed to run under arbitrary non-root UIDs in Kubernetes clusters enforcing the `restricted` Pod Security Standard.

Container images are published to GitHub Container Registry at `ghcr.io/joeckr/mariadb` and Helm charts at `oci://ghcr.io/joeckr/charts/mariadb`.

---

## Features

- **Rootless Red Hat UBI Image (`Dockerfile`)**:
  - Built on `docker.io/library/mariadb:12.3-ubi` running as numeric non-root `USER 1031` with GID 0 (`g+rwX`) permissions across `/var/lib/mysql`, `/run/mariadb`, `/var/log/mysql`, and `/docker-entrypoint-initdb.d`.
  - Builds and runs cleanly in unprivileged rootless container builders and Kubernetes PSS `restricted` namespaces.
- **Reusable Helm Chart (`deploy/helm/`)**:
  - Ready to deploy standalone or as a Helm subchart dependency in `lab-*` repositories.
  - Hardened PSS `restricted` defaults (`runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `RuntimeDefault` seccomp, `automountServiceAccountToken: false`).
  - Supports external secret management via `secret.existingSecret`, configurable CSI persistent storage (`PVC`), and ConfigMap-based `schema.sql` initialization (`initSchema.enabled`).
- **Local Compose (`compose.yml` & `compose.upstream.yml`)**:
  - Compare unmodified upstream behavior against the hardened local build in seconds.
- **Structured Documentation (`docs/`)**:
  - Dedicated guides for Helm subchart integration, hardened security architecture, and multi-tier testing.
- **Environment & Tooling (`mise` & `hk`)**:
  - `mise.toml`: Tool version management (`helm`, `trivy`, `hadolint`, `actionlint`, `shellcheck`, `zizmor`, `betterleaks`, `addlicense`, `hk`, `pkl`, `tombi`, `yamllint`) and task aliases.
  - `hk.pkl`: Git hooks and checks enforcing Conventional Commits, branch protection, secret scanning (`betterleaks`), Dockerfile linting (`hadolint`), Helm linting, IaC misconfiguration scanning (`trivy config`), workflow linting/audits (`actionlint`, `zizmor`), YAML/TOML linting, shell checking (`shellcheck`), and license checks.
- **GitHub Actions CI (`.github/workflows/`)**:
  - Reusable workflows powered by [`joeckr/ci-templates`](https://github.com/joeckr/ci-templates) (`v1.25.0`):
    - `lint.yml`: Lints workflows (`actionlint`), Conventional Commits (`commitlint`), `Dockerfile` (`hadolint`), and shell scripts (`shellcheck`).
    - `security.yml`: Runs `betterleaks`, SBOM generation, `trivy-fs`, `trivy-config` across `deploy/`, and `zizmor`.
    - `release.yml`: Semantic Versioning (`deploy/helm/Chart.yaml` sync), multi-arch OCI image build & push to GHCR, and Helm chart OCI publish.
    - `test_release.yml`: PR dry-run validation for semantic release, OCI image build, and Helm chart packaging.
    - `trivy-image.yml` & `cleanup-ghcr.yml`: Scheduled CVE scans on `ghcr.io/joeckr/mariadb:latest` and GHCR untagged package cleanup.

---

## Documentation

Extended guides live under [`docs/`](docs/README.md):

- [Helm Chart & Subchart Usage](docs/chart.md) — Consuming the image and reusable subchart from `lab-*` repos, `existingSecret` wiring, `initSchema`, storage, and `values.yaml` reference.
- [Security & Hardened Architecture](docs/security.md) — Rootless UBI Dockerfile design, arbitrary UID / GID 0, read-only rootfs, PSS `restricted` compliance matrix, and hardened Podman setup.
- [Testing & Validation](docs/testing.md) — Local Compose (`compose.yml` / `compose.upstream.yml`), Podman Play Kube, live Kubernetes Helm verification, and Trivy scans.

---

## Directory Structure

```text
.
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       ├── cleanup-ghcr.yml         # Scheduled cleanup of untagged GHCR versions
│       ├── dependabot-auto-merge.yml
│       ├── lint.yml                 # actionlint, commitlint, hadolint, shellcheck
│       ├── release.yml              # Semantic release, OCI image build, and Helm publish
│       ├── security.yml             # betterleaks, SBOM, trivy-fs, trivy-config, zizmor
│       ├── test_release.yml         # PR dry-run for release, OCI build, and Helm chart
│       └── trivy-image.yml          # Scheduled CVE scan of published GHCR image
├── deploy/
│   └── helm/
│       ├── Chart.yaml               # Helm chart metadata
│       ├── values.yaml              # Default configuration values
│       ├── config/
│       │   └── schema.sql           # Init schema for ConfigMap
│       └── templates/               # Deployment, Service, PVC, Secret, ConfigMap
├── docs/
│   ├── README.md                    # Documentation index
│   ├── chart.md                     # Subchart consumption, secrets, storage, and values
│   ├── security.md                  # Rootless image, PSS restricted matrix, Podman setup
│   └── testing.md                   # Compose, Podman Play Kube, K8s, and Trivy validation
├── Dockerfile                       # Rootless MariaDB image (mariadb:12.3-ubi)
├── compose.yml                      # Local hardened build compose stack
├── compose.upstream.yml             # Unmodified upstream comparison compose stack
├── schema.sql                       # Local Compose init schema
├── hk.pkl                           # hk git hooks and checks configuration
├── mise.toml                        # Mise tools and tasks
└── README.md
```

---

## Quick Start & Tasks

### Setup

```bash
# Install tools and git hooks
mise run install
```

### Available Tasks

Run tasks with `mise run <task>`:

| Task | Description | Command |
|---|---|---|
| `install` | Install tools, set up git hooks, and apply GitHub repo settings | `hk install --mise` (depends on `repo-settings`) |
| `repo-settings` | Enable delete-branch-on-merge, security alerts, and branch ruleset via `gh` | `gh repo edit ...` |
| `hk` (or `check`) | Run all linters and hook checks | `hk check --all` |
| `build` | Build container image locally with Podman Buildx | `podman buildx build --platform linux/amd64 -t ghcr.io/joeckr/mariadb:test . --load` |
| `compose` | Build and start local container stack with Podman Compose | `podman compose up -d --build` |
| `down` | Stop local Podman Compose stack | `podman compose down` |
| `logs` | View Podman Compose logs | `podman compose logs -f` |
| `play` | Test Helm chart manifests locally with Podman Play Kube | `podman play kube rendered.yaml --publish-all` |
| `play-d` | Stop and remove Podman Play Kube pods | `podman play kube rendered.yaml --down` |
| `helm-d` | Build Helm chart dependencies | `helm dependency build deploy/helm/` |
| `helm-l` | Lint Helm chart | `helm lint deploy/helm/` |
| `helm-t` | Render Helm chart templates to `rendered.yaml` | `helm template test deploy/helm/ > rendered.yaml` |
| `helm-i` | Install Helm chart to current Kubernetes cluster | `helm install test deploy/helm/` |
| `helm-u` | Uninstall Helm chart release from cluster | `helm uninstall test` |
| `trivy-config` | Scan `deploy/` for IaC misconfigurations | `trivy config --severity CRITICAL,HIGH --exit-code 1 deploy` |
| `trivy-fs` | Scan repository filesystem for security vulnerabilities | `trivy fs .` |
| `trivy-i` | Build and scan container image with Trivy | `trivy image ghcr.io/joeckr/mariadb:test` |

---

## Conventional Commits & Releases

Commits must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:
- `feat: add new feature` -> Triggers a **minor** release (e.g., `v0.4.0` -> `v0.5.0`).
- `fix: resolve issue` -> Triggers a **patch** release (e.g., `v0.4.0` -> `v0.4.1`).
- `feat!: breaking change` -> Triggers a **major** release.
- `chore:`, `docs:`, `ci:`, `test:`, `refactor:` -> Maintenance changes (no release bump).

Upon merging to `main`, `release.yml` automatically computes the next version (including Dependabot base-image bumps via `dependabot-semver: true`), updates `version` and `appVersion` in `deploy/helm/Chart.yaml`, creates a Git tag and GitHub Release, builds and pushes multi-arch images to `ghcr.io/joeckr/mariadb`, and publishes the Helm chart to GHCR.

## Support

If you find this project useful, consider supporting my work on [Ko-fi](https://ko-fi.com/joeckr):

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/joeckr)

## License

Licensed under the Apache License, Version 2.0. Please refer to the [LICENSE](LICENSE) file for details. This license applies to the repository files (Dockerfiles, scripts, configurations, and Helm charts); upstream software packaged inside the container image retains its respective license (documented in the published SBOM).
