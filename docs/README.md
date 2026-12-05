# Documentation

Detailed documentation for `oci-mariadb` lives in this directory, keeping the root [`README.md`](../README.md) focused on a high-level overview and quick start.

## Contents

- [Helm Chart & Subchart Usage](chart.md) — Consuming `ghcr.io/joeckr/mariadb` and the reusable Helm subchart from `lab-*` repositories via `Chart.yaml` dependencies, `existingSecret` wiring, `initSchema` / `schema.sql`, storage/persistence, and configuration reference.
- [Security & Hardened Architecture](security.md) — Rootless MariaDB UBI Dockerfile architecture, arbitrary UID / GID 0 permissions, read-only root filesystem, Kubernetes PSS `restricted` compliance matrix, and hardened Podman setup.
- [Testing & Validation](testing.md) — Validation workflow across upstream comparison (`compose.upstream.yml`), local container builds (`compose.yml`), Podman Play Kube (`podman play kube`), live Kubernetes clusters (`helm install`), and Trivy image/config scans.
