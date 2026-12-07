---
description: Choose compatible MDMbox and Aidbox versions and Docker image tags.
---

# Versions and compatibility

MDMbox is compatible with Aidbox from the current LTS through the latest release, including LTS. Every MDMbox release is tested with each Aidbox monthly version in that range. MDMbox and Aidbox version numbers do not need to match.

Compatible Aidbox versions for each MDMbox monthly version are listed in [Release notes](../release-notes.md).

## Aidbox App integration

**Available from:** `2609.0` for MDMbox UI and API access through Aidbox.

MDMbox supports serving its Admin UI and API through Aidbox. Clients use the Aidbox address: `/mdmbox` for the UI and `/api/*` for API operations. Aidbox authenticates requests, evaluates AccessPolicies, and forwards permitted requests through `App/mdmbox`, which MDMbox registers at startup.

With authentication enabled, the Admin UI is available only through Aidbox. For local development, see [direct Admin UI access](../authentication.md#admin-ui-through-aidbox). To require the Aidbox route for all protected API operations, set `MDMBOX_API_AIDBOX_APP_ONLY=true`. Direct requests to those operations then return HTTP 403, so clients cannot bypass the AccessPolicies configured in Aidbox. Health checks and API documentation remain public. See [Authentication](../authentication.md) for access setup and [Configuration reference](../config-reference.md#authentication) for the required settings.

{% hint style="warning" %}
**Available from:** MDMbox `2610.0` with Aidbox `2610.0` or later for response streaming. We recommend Aidbox `2610.0` or later for App integration; see [Release notes](../release-notes.md) for the tested versions. Earlier supported Aidbox versions buffer each App response before sending it to the client. The UI and completed downloads still work, but intermediate UI updates arrive at the end of the request and large or concurrent bulk and continuous matching exports require enough Aidbox memory to hold their complete response bodies.
{% endhint %}

## Docker image tags

**Available from:** `2611.0` for the Admin UI version label. The bottom of the left navigation, above API Docs, shows the running version, such as `2611.0`, or `edge:<short SHA>` for a development image. Hover over the label to see the full commit SHA when available.

[Published MDMbox images](https://hub.docker.com/r/healthsamurai/mdmbox/tags) support Linux amd64 and arm64:

| Tag | What it selects |
| --- | --- |
| `latest` | The newest published version, including its updates. Moves forward as new versions are released. |
| `YYMM`, for example `2609` | A selected monthly version, including its updates. |
| `YYMM.N`, for example `2609.0` | An exact published release. This tag does not move. |
| `edge` | A development build. Use a released monthly version for production. |

For a local trial, use `healthsamurai/mdmbox:latest` together with `healthsamurai/aidboxone:latest`, as in [Getting started](../getting-started.md). To stay on selected monthly versions, replace `latest` in each service's `image` value with its monthly tag, keeping Aidbox within the supported range. Use exact `YYMM.N` tags when you want to select each update explicitly.

## Software bill of materials

**Available from:** `2611.0` for numbered releases. The first signed `edge` image had index digest `sha256:c1d8a81793926660bb1ad88e01fb68c8ee1f7606b016b56927fc10833c33f805`.

MDMbox signs a CycloneDX JSON inventory and attaches it to the Docker image in Docker Hub. The inventory identifies the multi-platform image by its SHA-256 digest and groups components by Linux architecture (amd64 and arm64).

Download the MDMbox public signing key.

{% file src="/docs/mdmbox/assets/mdmbox-cosign.pub?v=5d6f9c429568be09" %}
mdmbox-cosign.pub
{% endfile %}

Set `IMAGE_DIGEST` to the multi-platform index digest of the image you deployed. For example, look up the digest of the exact `2611.0` release with Docker Buildx:

```sh
IMAGE_DIGEST=$(docker buildx imagetools inspect healthsamurai/mdmbox:2611.0 --format '{{.Manifest.Digest}}')
```

From the directory containing the key, verify the attestation and extract its CycloneDX inventory to `mdmbox-sbom.json`.

```sh
cosign verify-attestation --key mdmbox-cosign.pub --type cyclonedx \
  "healthsamurai/mdmbox@${IMAGE_DIGEST}" > attestation.json &&
  jq -es 'first(.[] | .payload | @base64d | fromjson | .predicate)' attestation.json > mdmbox-sbom.json
```

The signed inventory is publicly available from Docker Hub. The Google Cloud Storage copy requires authentication.

## Shared configuration

MDMbox and Aidbox run as separate services connected to the same PostgreSQL database. Use PostgreSQL 14 or later and pass the same `BOX_DB_*` and relevant `BOX_FHIR_*` settings to both services.

Set the same `BOX_WEB_BASE_URL` in both services to the public Aidbox address reachable by users and API clients. The local Docker Compose example uses `http://localhost:8888`. See [Configuration reference](../config-reference.md) for MDMbox settings and [Aidbox's settings reference](https://www.health-samurai.io/docs/aidbox/reference/all-settings) for the shared settings.

## Next steps

- [Getting started](../getting-started.md) — run a local trial.
- [Kubernetes deployment](kubernetes.md) — configure the MDMbox Helm chart for your Aidbox deployment.
- [Updating MDMbox](updating-mdmbox.md) — update images or stop the local environment.
