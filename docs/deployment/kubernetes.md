---
description: Add MDMbox to an Aidbox deployment using the Helm chart.
---

# Kubernetes deployment

The [MDMbox Helm chart](https://github.com/HealthSamurai/helm-charts/tree/main/mdmbox) adds MDMbox to your Aidbox deployment. Use the Aidbox database configuration and an Aidbox version within the [supported range](versions-and-compatibility.md).

## Configure the chart

Create `values.yaml` using the names of your existing Aidbox ConfigMap and Secret. The example uses resources created by the public Aidbox chart for a release named `aidbox`. The ConfigMap should contain `BOX_WEB_BASE_URL` with the public Aidbox base URL as well as the shared database settings.

The example follows the newest published MDMbox release with `latest`. With `pullPolicy: Always`, each new pod checks the registry when it starts. To control when you move to another release, choose a [monthly or exact release tag](versions-and-compatibility.md#docker-image-tags).

```yaml
image:
  tag: "latest"
  pullPolicy: Always

aidboxConfigMap: aidbox
aidboxSecret: aidbox
extraEnvFromSecrets:
  - mdmbox-secret # Contains MDMBOX_LICENSE

config:
  MDMBOX_AIDBOX_APP_ENDPOINT_URL: http://mdmbox:3000/api/aidbox-app-proxy

replicaCount: 1
autoscaling:
  enabled: false
```

Set `MDMBOX_AIDBOX_APP_ENDPOINT_URL` to the MDMbox Service URL that Aidbox can reach. Adjust the Service name and port to match your release. If Aidbox runs in another namespace, include the MDMbox namespace in the hostname, for example `mdmbox.records`. Open the UI at `/mdmbox` on the Aidbox public address.

The chart uses `RollingUpdate` by default. Kubernetes waits for a replacement pod to become ready before stopping an old pod. If you choose `Recreate`, plan for downtime even with multiple replicas. See [Updating MDMbox](updating-mdmbox.md#kubernetes).

With autoscaling disabled, `replicaCount` sets the number of pods. The chart defaults to one. If you run multiple pods, use the same PostgreSQL database for all of them. Automatic recovery for [Model builder jobs](../matching-models.md#training-data) and [Bulk matching jobs](../bulk-match.md#resume-a-stopped-job) is available from `2611.0`.

Put non-secret MDMbox settings, such as connection pool sizes, under `config:`. If `BOX_WEB_BASE_URL` is absent from your existing Aidbox ConfigMap, add it there or supply the same address as `config.BOX_WEB_BASE_URL`. The legacy `AIDBOX_BASE_URL` is also supported. Use `extraEnvFromSecrets` for the MDMbox license and credentials.

## Install MDMbox

Create `mdmbox-secret` with `MDMBOX_LICENSE` and install MDMbox in the same namespace as these ConfigMaps and Secrets. The example uses namespace `aidbox`; replace it with yours.

```bash
helm repo add healthsamurai https://healthsamurai.github.io/helm-charts
helm repo update

helm upgrade --install mdmbox healthsamurai/mdmbox \
  --namespace aidbox \
  --values values.yaml
```

The full list of values is in the [chart README](https://github.com/HealthSamurai/helm-charts/blob/main/mdmbox/README.md). See [Authentication](../authentication.md) to configure API and browser access, and [Updating MDMbox](updating-mdmbox.md#kubernetes) for upgrade behavior.
