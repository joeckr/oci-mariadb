# Helm Chart & Subchart Usage

The Helm chart under [`deploy/helm/`](../deploy/helm/) deploys the rootless `ghcr.io/joeckr/mariadb` container image with Kubernetes Pod Security Standards (`restricted`) defaults, including `readOnlyRootFilesystem: true`, persistent storage, optional schema initialization, and external secret wiring. It is published as an OCI Helm artifact to GitHub Container Registry at `oci://ghcr.io/joeckr/charts/mariadb`.

---

## Consuming as a Subchart in `lab-*` Repositories

`lab-*` repositories consume this chart as a Helm dependency in their own `deploy/helm/Chart.yaml`:

```yaml
apiVersion: v2
name: lab-example
version: 0.1.0
dependencies:
  - name: mariadb
    version: "0.x.x"
    repository: "oci://ghcr.io/joeckr/charts"
```

Build the chart dependencies:

```bash
helm dependency build deploy/helm/
```

Configure the `mariadb` subchart in the parent chart's `values.yaml`:

```yaml
mariadb:
  app:
    name: mariadb
    db: appdb
    user: appuser
    storageSize: 5Gi
    storageClass: ""
  initSchema:
    enabled: false
  secret:
    create: false
    existingSecret: lab-example-db-secret
    keys:
      password: MARIADB_PASSWORD  # betterleaks:allow
      rootPassword: MARIADB_ROOT_PASSWORD  # betterleaks:allow
```

---

## Secret Management & `existingSecret` Wiring

By default (`secret.create: true` and `secret.existingSecret: ""`), the chart creates an `Opaque` Kubernetes `Secret` named `<app.name>-secret` populated from `secret.data` and injects a `checksum/secret` pod annotation so secret updates trigger a rollout.

For production or GitOps deployments (for example with **External Secrets Operator** or Sealed Secrets), disable chart-managed secret creation and point to an externally managed `Secret`:

```yaml
secret:
  create: false
  existingSecret: my-external-mariadb-secret
  keys:
    password: MARIADB_PASSWORD  # betterleaks:allow
    rootPassword: MARIADB_ROOT_PASSWORD  # betterleaks:allow
```

The `Deployment` maps both `MARIADB_PASSWORD` and `MARIADB_ROOT_PASSWORD` via `secretKeyRef` using `secret.existingSecret` (when set) and the key names configured in `secret.keys.password` and `secret.keys.rootPassword`.

---

## Schema Initialization (`initSchema` / `schema.sql`)

MariaDB executes scripts found in `/docker-entrypoint-initdb.d/` on first startup when `/var/lib/mysql` is empty:

- **Local Compose:** [`compose.yml`](../compose.yml) bind-mounts [`schema.sql`](../schema.sql) into `/docker-entrypoint-initdb.d/schema.sql:z`.
- **Helm Chart:** Enabled by default (`initSchema.enabled: true`). The chart creates a `ConfigMap` (`mariadb-schema`) from [`deploy/helm/config/schema.sql`](../deploy/helm/config/schema.sql) and mounts it at `/docker-entrypoint-initdb.d/schema.sql` using `subPath: schema.sql`. Disable it with `--set initSchema.enabled=false` if no bootstrap schema is needed.

---

## Storage, Persistence & Read-Only Root Filesystem

The chart provisions a `PersistentVolumeClaim` (`mariadb-pvc`) and mounts writable runtime paths cleanly so the container runs with `readOnlyRootFilesystem: true`:

| Mount Path | Volume Type | Purpose |
|---|---|---|
| `/var/lib/mysql` | `PersistentVolumeClaim` (`mariadb-pvc`) | Persistent MariaDB data directory (`MARIADB_DATA_DIR`). |
| `/run/mariadb` | `emptyDir` (`mariadb-run`) | Runtime directory (`MARIADB_RUN_DIR`) for `mariadb.sock` and PID files. |
| `/var/log/mysql` | `emptyDir` (`mariadb-log`) | Runtime log directory (`MARIADB_LOG_DIR`). |
| `/tmp` | `emptyDir` (`mariadb-tmp`) | Temporary files and internal temporary tables. |
| `/docker-entrypoint-initdb.d/schema.sql` | `ConfigMap` (`mariadb-schema`, optional) | Mounted read-only when `initSchema.enabled: true`. |

Configure `app.storageClass` if your cluster requires a specific CSI storage provisioner (e.g., `local-path`, `mayastor`, `ceph-block`), or leave it as `""` to use the cluster default `StorageClass`. `app.podSecurityContext.fsGroup: 1031` ensures mounted CSI volumes are writable by the non-root user.

---

## Standalone Installation

Install directly from this repository:

```bash
helm upgrade --install mariadb ./deploy/helm \
  --namespace mariadb \
  --create-namespace \
  --set secret.data.MARIADB_ROOT_PASSWORD="<your-strong-root-password>" \
  --set secret.data.MARIADB_PASSWORD="<your-strong-user-password>"
```

Or install from GHCR OCI:

```bash
helm upgrade --install mariadb oci://ghcr.io/joeckr/charts/mariadb \
  --set secret.create=false \
  --set secret.existingSecret=my-mariadb-secret
```

---

## Configuration Reference (`deploy/helm/values.yaml`)

| Parameter | Description | Default |
|---|---|---|
| `app.name` | Deployment, container, and Service name | `mariadb` |
| `app.replicaCount` | Number of replicas | `1` |
| `app.resources` | Container resource requests and limits | `{ limits: { cpu: 100m, memory: 200Mi } }` |
| `app.image` | Container image repository | `ghcr.io/joeckr/mariadb` |
| `app.tag` | Image tag override (defaults to `Chart.appVersion`) | `""` |
| `app.pullPolicy` | Image pull policy | `IfNotPresent` |
| `app.port` | MariaDB service and container port | `3306` |
| `app.db` | Default database name (`MARIADB_DATABASE`) | `mariadb` |
| `app.user` | Database user account (`MARIADB_USER`) | `mariadb` |
| `app.podAnnotations` | Extra annotations merged onto pod template | `{}` |
| `app.storageAccessMode` | PVC access mode | `ReadWriteOnce` |
| `app.storageSize` | PVC storage request | `1Gi` |
| `app.storageClass` | StorageClass name (`""` uses cluster default) | `""` |
| `app.podSecurityContext` | Pod security context (`runAsNonRoot`, `seccompProfile`, `fsGroup`) | `runAsNonRoot: true`, `RuntimeDefault`, `fsGroup: 1031` |
| `app.securityContext` | Container security context (`allowPrivilegeEscalation`, `readOnlyRootFilesystem`, `capabilities`) | `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `drop: [ALL]` |
| `initSchema.enabled` | Mount and execute `schema.sql` on first boot | `true` |
| `secret.create` | Create a Kubernetes `Secret` when `existingSecret` is empty | `true` |
| `secret.existingSecret` | Existing Kubernetes `Secret` name to reference instead of creating one | `""` |
| `secret.keys.password` | Key inside the `Secret` holding `MARIADB_PASSWORD` | `MARIADB_PASSWORD` |
| `secret.keys.rootPassword` | Key inside the `Secret` holding `MARIADB_ROOT_PASSWORD` | `MARIADB_ROOT_PASSWORD` |
| `secret.data.MARIADB_PASSWORD` | User password stored when `secret.create: true` | `changeme` |
| `secret.data.MARIADB_ROOT_PASSWORD` | Root password stored when `secret.create: true` | `really_replaceme` |
