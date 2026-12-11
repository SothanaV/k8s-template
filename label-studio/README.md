# Label Studio — Helm deployment

Label Studio data-labeling platform via the `heartex/label-studio` chart, with bundled Bitnami PostgreSQL 17 and Redis, traefik ingress, and `csi-s3-block` storage for all three PVCs.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Files](#files)
- [Installation](#installation)
- [Configuration](#configuration)
- [Verification](#verification)
- [Upgrade, Uninstall, Reinstall](#upgrade-uninstall-reinstall)
- [Troubleshooting](#troubleshooting)
- [Media Uploads (camera footage)](#media-uploads-camera-footage)

---

## Prerequisites

- Kubernetes cluster (tested on k3s `v1.36.5+k3s1`, single node `wnp-w92575`, Ubuntu 26.04.1 / kernel 7.0.0-44-generic)
- Helm 3+ and kubectl pointed at the cluster
- traefik ingress controller — the only IngressClass on this cluster
- `csi-s3-block` storage class (`ch.ctrox.csi.s3-driver`) — the sole default StorageClass since 2026-12-11 (see Troubleshooting)
- Chart/app version pairing: `heartex/label-studio` 2.0.14 ships app 1.23.2 (`heartexlabs/label-studio:1.23.2`, `bitnamilegacy/postgresql:17.6.0`, `bitnamilegacy/redis:8.0.3`)

---

## Files

| File | Description |
| ---- | ----------- |
| `values.yaml` | Custom values for this deployment (ingress, storage classes, resources, security contexts) |
| `default-values.yaml` | Upstream chart defaults, for reference (`helm show values heartex/label-studio`) |
| `README.md` | This document |

---

## Installation

All commands run from this directory (`label-studio/`).

### 1. Add the chart repo

```bash
helm repo add heartex https://charts.heartex.com/
helm repo update heartex
```

### 2. Check available versions

```bash
helm search repo heartex/label-studio --versions
```

**Keep the chart `APP VERSION` equal to the image tag you deploy** — 2.0.14 pairs with 1.23.2.

### 3. Refresh the defaults reference (optional)

```bash
helm show values heartex/label-studio > default-values.yaml
```

### 4. Install

```bash
helm install label-studio heartex/label-studio -f values.yaml --create-namespace -n label-studio
```

First boot runs PostgreSQL initdb plus Django migrations in the `db-migrations` init container; expect 2–4 minutes before the app pod is Ready.

---

## Configuration

Main knobs in `values.yaml`:

| Parameter | Description | Value here |
| --------- | ----------- | ---------- |
| `app.ingress.className` | IngressClass for the UI | `traefik` |
| `app.ingress.host` | UI hostname | `label-wnp-w92575.tlnw.magnecomp.com` |
| `app.podSecurityContext.appArmorProfile` | See Troubleshooting #1 | `Unconfined` |
| `global.persistence.config.volume.storageClass` | App data PVC (`label-studio-ls-pvc`) | `csi-s3-block`, 10Gi |
| `postgresql.auth.*` | DB user/password/name (dev-grade values — change for real use) | see values.yaml |
| `postgresql.primary.persistence.storageClass` | PostgreSQL PVC | `csi-s3-block`, 8Gi |
| `postgresql.primary.resources` | Overrides the chart's `nano` preset — see below | requests 250m/512Mi, limits 2Gi mem, no CPU cap |
| `postgresql.primary.podSecurityContext.appArmorProfile` | See Troubleshooting #1 | `Unconfined` |
| `postgresql.primary.containerSecurityContext.seccompProfile` | Kept `Unconfined` to match the proven gapc-dev-postgresql setup | `Unconfined` |
| `redis.master.persistence.storageClass` | Redis PVC | `csi-s3-block`, 8Gi |

Two chart gotchas baked into these values:

- **Values paths differ per subchart.** The bundled Bitnami PostgreSQL subchart uses the new `primary/` layout: persistence lives at `postgresql.primary.persistence.*`. Setting `postgresql.persistence.*` renders **without** `storageClassName` and fails silently. Redis (older layout) uses `redis.master.persistence.*`. Always confirm with `helm template label-studio heartex/label-studio -f values.yaml -n label-studio | grep storageClassName` — expect three hits (app PVC, postgres template, redis template).
- **`resourcesPreset: "nano"` is too small for PostgreSQL 17.** The subchart default preset is 150m CPU / 192Mi memory; PG17's `shared_buffers` alone defaults to 128MB, so startup gets CFS-throttled and migrations can OOM. `values.yaml` sets explicit `primary.resources` instead.

---

## Verification

```bash
kubectl get pods -n label-studio
kubectl get pvc -n label-studio
kubectl get ingress -n label-studio
```

Expected:

```text
label-studio-ls-app-<...>     2/2   Running   0
label-studio-postgresql-0     1/1   Running   0
label-studio-redis-master-0   1/1   Running   0
```

All three PVCs `Bound` with `csi-s3-block`; ingress `CLASS=traefik` with an `ADDRESS` assigned.

```bash
curl -s -H "Host: label-wnp-w92575.tlnw.magnecomp.com" http://172.16.29.44/health
```

Expected: `{"status": "UP"}`

---

## Upgrade, Uninstall, Reinstall

### Upgrade

```bash
helm upgrade label-studio heartex/label-studio -f values.yaml -n label-studio
```

> **Warning:** StatefulSet rollouts deadlock while a pod is never Ready — the controller refuses to replace a pod that is not Running+Ready. If `kubectl rollout status` stalls after changing the postgresql pod spec, delete the pod manually: `kubectl delete pod label-studio-postgresql-0 -n label-studio`.

### Uninstall

```bash
helm uninstall label-studio -n label-studio
kubectl delete pvc --all -n label-studio
```

> **Warning:** the PVC deletion destroys all annotation data. `helm uninstall` alone does NOT remove the StatefulSet PVCs (`data-label-studio-postgresql-0`, `redis-data-label-studio-redis-master-0`); the chart's own `label-studio-ls-pvc` is removed by the uninstall. The `label-studio-ls-app-django-secret` Secret is kept by the chart's resource policy, so `SECRET_KEY` survives reinstalls.

### Reinstall

```bash
helm install label-studio heartex/label-studio -f values.yaml --create-namespace -n label-studio
```

### Rollback

```bash
helm history label-studio -n label-studio
helm rollback label-studio <REV> -n label-studio
```

Rollback does not restore deleted PVCs — deleted volumes are gone.

---

## Troubleshooting

### 1. PostgreSQL crash-loops with signal errors

Symptoms in `kubectl logs label-studio-postgresql-0 -n label-studio`:

```text
FATAL:  could not signal for checkpoint: Permission denied
LOG:    startup process (PID N) exited with exit code 1
```

or on first boot only:

```text
pg_ctl: could not send stop signal (PID: N): Permission denied
```

Cause: the node's containerd default AppArmor profile (`cri-containerd.apparmor.d`) blocks `kill(2)` with any real signal on Ubuntu 26.04 / kernel 7.0. PostgreSQL cannot signal its own children — the entrypoint's `pg_ctl stop` during first-boot init fails (exit 1, unclean shutdown, truncated WAL), and the startup process fails ~60s after WAL redo completes when it requests the post-recovery checkpoint. The liveness probe then kills the container and the loop repeats.

Fix: `appArmorProfile: Unconfined` on the pod (already in `values.yaml` for both the app and postgresql pods; `gapc-dev-postgresql` runs the same way). Verify inside the pod:

```bash
kubectl exec label-studio-postgresql-0 -n label-studio -- cat /proc/1/attr/current
```

Expected: `unconfined`. Anything containing `cri-containerd.apparmor.d` means the override is not applied.

**Seccomp is not the culprit** — `seccompProfile: RuntimeDefault` allows `kill`; the block is AppArmor signal mediation. Both are set `Unconfined` here to match the proven gapc-dev configuration.

### 2. `helm upgrade` applied but the pod still runs the old spec

StatefulSet `RollingUpdate` waits for the current pod to be Ready before replacing it; a crash-looping pod is never Ready. Delete the pod:

```bash
kubectl delete pod label-studio-postgresql-0 -n label-studio
```

### 3. PVC comes up on the wrong (or no) storage class

- PVCs without an explicit class bind to whatever default StorageClass exists. `csi-s3` and `local-path` were both annotated default until 2026-12-11; `csi-s3-block` is now the sole default. Check with `kubectl get sc -o custom-columns=NAME:.metadata.name,DEFAULT:.metadata.annotations.storageclass\.kubernetes\.io/is-default-class`.
- A missing `storageClassName` in the rendered manifest means the values path is wrong — see the Configuration gotcha. Existing PVCs cannot change class in place: delete the StatefulSet's PVC (data must be disposable) and let it re-provision.

### 4. Ingress never gets an ADDRESS

`app.ingress.className` must be `traefik` — the cluster has no other IngressClass. A typo'd class (this deployment shipped `trarfik` once) renders fine but is never programmed.

### 5. App pod stuck in `Init:0/1`

The `db-migrations` init container waits for PostgreSQL. Fix PostgreSQL first (Troubleshooting #1); migrations then run and the app container starts.

### 6. Media URL returns 401 when opened directly

Sessions use `SESSION_ENGINE = signed_cookies` (`core/settings/label_studio.py`) — there are no `django_session` rows, and the session lives in the browser cookie. Opening `/data/upload/...` from another browser, an incognito window, or a phone has no cookie and correctly returns 401. Test from the logged-in browser instead.

---

## Media Uploads (camera footage)

Two failure modes when a video task shows a blank player:

1. **Task data key mismatch.** The task JSON key must match the template variable (`value="$video"` → key `video`). A broken import produced `{"$undefined$": "/data/upload/1/<file>.mp4"}`, which renders nothing. Check with:

   ```bash
   kubectl exec label-studio-postgresql-0 -n label-studio -- \
     env PGPASSWORD=<PGPASSWORD> psql -h 127.0.0.1 -U labelstudio -d labelstudio \
     -c "select id, data from task;"
   ```

   Fix per task:

   ```sql
   UPDATE task SET data = jsonb_set(data, '{video}', data->'$undefined$') - '$undefined$' WHERE id = <TASK_ID>;
   ```

2. **Unsupported codec.** IP-camera footage is commonly HEVC (`hvc1`) with G.711 (`pcm_alaw`) audio — browsers cannot decode either. Label Studio does not transcode. Convert before uploading:

   ```bash
   ffmpeg -i <INPUT.mp4> -c:v libx264 -preset veryfast -crf 23 -threads 2 \
     -pix_fmt yuv420p -c:a aac -b:a 128k -movflags +faststart <OUTPUT.mp4>
   ```

   `-threads 2` matters when transcoding 4K inside a memory-limited pod: default thread counts OOM-killed the encoder at a 1Gi limit (2Gi survived; a 40s 4K clip took ~50s). `-movflags +faststart` puts `moov` before `mdat` so playback starts without downloading the whole file. Verify the result: `ffprobe` must report `h264` + `aac`.

To replace an already-uploaded file in place (keeps the task URL valid): copy the transcoded file over `/label-studio/data/media/upload/<project>/<filename>.mp4` in the app pod — the directory is the writable `csi-s3-block` PVC.