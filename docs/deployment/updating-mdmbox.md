---
description: Update MDMbox images or stop the local Docker Compose environment.
---

# Updating MDMbox

Before upgrading from `2610` to `2611.0`, let Model builder jobs finish and finish or pause active Bulk jobs on the previous version. Start new jobs after all replicas run the updated version. Subsequent restarts of that version automatically resume unfinished background jobs.

Version `2611.0` uses format 3 for saved JavaScript models. Check the [model migration instructions](../matching-models.md#automatic-training-and-javascript-extensions) before upgrading if you use these models for online, Bulk, or Continuous matching.

Choose image tags using [Versions and compatibility](versions-and-compatibility.md), and check [Release notes](../release-notes.md) for changes affecting your integration.

When upgrading from `2608` to `2609`, pass the same public Aidbox `BOX_WEB_BASE_URL` to both services and set `MDMBOX_AIDBOX_APP_ENDPOINT_URL` to the MDMbox address reachable from Aidbox. Open the Admin UI through Aidbox at `/mdmbox`; direct UI access is no longer available. Grant UI access through Aidbox AccessPolicies, or set `MDMBOX_ADMIN_ID` and `MDMBOX_ADMIN_PASSWORD` to seed an initial administrator. See [Authentication](../authentication.md#admin-ui-through-aidbox) for setup.

## Docker Compose

The Model builder release uses a Wolfi/glibc container base. If you derive your own image, use `apk` to install system packages and restore the non-root `app` user (UID/GID 999) after installation. Custom health probes should send GET to `/healthz`; GNU Wget's `--spider` sends HEAD, which this endpoint does not support.

From the directory containing the `docker-compose.yml` used in [Getting started](../getting-started.md), run:

```bash
docker compose pull
docker compose up -d
```

With `latest`, this updates both services to their latest releases. With a monthly tag, it updates within that series. To change monthly versions, edit the services' `image` values before running these commands. Keep Aidbox within MDMbox's supported range.

To stop the local environment:

```bash
docker compose down
```

This keeps the database volume, including your records, matching models, and operation history.

## Kubernetes

Use the chart's default `RollingUpdate` for routine upgrades. Choose `Recreate` only when every old pod must stop before the new version starts and you can schedule downtime. Even with multiple replicas, the MDMbox API and Admin UI are unavailable until the first replacement pod is ready.

- **Continuous matching.** An active process resumes automatically on its saved model version when a pod can take over. If the process was still building, the replacement restarts the build. While all MDMbox pods are down, PostgreSQL continues to capture source changes for processes whose capture trigger is installed. See [Continuous matching upgrades](../continuous-matching.md#deployment-and-upgrades).
- **Bulk matching on `2610.0`.** An active job interrupted when its pod stops becomes `failed` and requires a new **Start**. This can happen with either update strategy. Before rollout, let the job finish or use **Stop** and wait for `paused`. After rollout, use **Continue** if the job has prepared batches and its snapshot is still available. See [Resume a stopped job](../bulk-match.md#resume-a-stopped-job).

Update the image configuration in `values.yaml` and apply it with the same Helm command used for [installation](kubernetes.md#install-mdmbox):

```bash
helm upgrade --install mdmbox healthsamurai/mdmbox \
  --namespace aidbox \
  --values values.yaml
```

If you keep `latest` or the same monthly tag, publishing a new image does not trigger a Helm rollout. To pick up that image with the installation example's `image.pullPolicy: Always`, restart the deployment:

```bash
kubectl rollout restart deployment/mdmbox --namespace aidbox
kubectl rollout status deployment/mdmbox --namespace aidbox
```
