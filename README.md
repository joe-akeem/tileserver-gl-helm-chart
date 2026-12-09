# tileserver-gl Helm chart

A Helm chart for [tileserver-gl](https://github.com/maptiler/tileserver-gl): vector tiles from MBTiles/PMTiles, raster tiles rendered from MapLibre GL styles, TileJSON, WMTS and static maps.

- Hardened by default: non-root (uid 999), read-only root filesystem, no capabilities, seccomp `RuntimeDefault`, no service account token
- Tile data is mounted **read-only** from an existing PVC, an NFS export or a node path
- `config.json` and style files are declared in values (rendered to ConfigMaps) or come from your own ConfigMap
- Optional Ingress, Gateway API `HTTPRoute`, HPA, PodDisruptionBudget, NetworkPolicy
- Optional Prometheus metrics (tileserver-gl >= 5.7.0) with a `ServiceMonitor`
- Unit tests (helm-unittest), manifest validation incl. CRDs (kubeconform), `helm test` hook, and a CI that installs the chart in kind and renders a raster tile
- Published as a cosign-signed OCI artifact, no Helm repository needed

| Chart | tileserver-gl | Kubernetes |
|---|---|---|
| 1.1.0 | v5.7.0 | >= 1.27 |

## Install

```sh
helm install tiles oci://ghcr.io/joe-akeem/charts/tileserver-gl --version 1.1.0 \
  --set tileserver.extraArgs='{--file,/data/tiles.mbtiles}' \
  --set data.existingClaim=my-tiles-pvc
kubectl port-forward svc/tiles-tileserver-gl 8080:8080
```

Without any config, tileserver-gl creates a basic preview style for the given `--file`. Open http://localhost:8080.

## Providing tile data

The chart ships no data. Mount it with **one** of the following (read-only unless `data.readOnly: false`):

```yaml
data:
  mountPath: /data
  existingClaim: my-tiles-pvc        # a PersistentVolumeClaim
  # nfs: {server: 10.0.0.1, path: /export/tiles}   # an NFS export, no PV needed
  # hostPath: /tmp/tiles                          # for kind/minikube tests
  # subPath: maps                                 # optional sub-directory
```

Anything else (secrets, additional PVCs, init containers that download files) goes through `volumes`, `volumeMounts` and `initContainers`.

## Configuration and styles

```yaml
config:
  inline:                      # rendered to config.json, mounted at /config/config.json
    options:
      paths: {root: "", styles: /styles, mbtiles: /data}
    styles:
      mymap: {style: mymap.json}
    data:
      tiles: {mbtiles: tiles.mbtiles}

styles:                        # mounted at /styles (stylesMountPath)
  mymap.json: {version: 8, name: mymap, sources: {}, layers: []}
```

Large or generated configs can come from an existing ConfigMap with a `config.json` key (`config.existingConfigMap`). Pods restart automatically when inline config or styles change. A ConfigMap is limited to about 1 MiB in total; for more styles use `volumes`/`volumeMounts`.

## Metrics and network policy

```yaml
metrics:
  enabled: true            # --metrics, scrapable on port 9090 (not exposed via Ingress/HTTPRoute)
  serviceMonitor:
    enabled: true          # needs the Prometheus Operator CRDs

networkPolicy:
  enabled: true
  allowFrom:               # who may reach the HTTP port; empty list = everybody
    - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: traefik}}
  metricsFrom:             # who may reach the metrics port
    - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: monitoring}}
```

tileserver-gl itself serves metrics on `127.0.0.1` only (`metrics.internalPort`, default 19090). With `metrics.enabled` the chart adds a small `metrics-proxy` sidecar (same image, a few lines of Node, resources via `metrics.proxy.resources`) that forwards `metrics.port` to it. Remove it once upstream offers a bind address.

## Running behind a proxy (important)

tileserver-gl builds URLs in TileJSON and style responses from request headers unless it is told otherwise (Host header poisoning). For anything reachable from outside, set one or both:

```yaml
tileserver:
  publicUrl: https://tiles.example.com/
  allowedHosts: [tiles.example.com]
```

## Exposing the service

```yaml
ingress:
  enabled: true
  className: traefik
  hosts:
    - host: tiles.example.com
      paths: [{path: /, pathType: Prefix}]
  tls:
    - secretName: tiles-tls
      hosts: [tiles.example.com]
```

or, with the Gateway API:

```yaml
httpRoute:
  enabled: true
  parentRefs: [{name: gateway, sectionName: https}]
  hostnames: [tiles.example.com]
```

## Main values

| Value | Default | Description |
|---|---|---|
| `image.repository` / `tag` / `digest` | `maptiler/tileserver-gl` / appVersion / `""` | A digest overrides the tag; pin one in production |
| `tileserver.publicUrl`, `allowedHosts`, `verbose`, `extraArgs` | `""`, `[]`, `false`, `[]` | tileserver-gl options (`--public_url`, `TILESERVER_GL_ALLOWED_HOSTS`, ...) |
| `config.inline`, `config.existingConfigMap` | `{}`, `""` | `config.json` |
| `styles`, `stylesMountPath` | `{}`, `/styles` | Style files |
| `data.*` | read-only, `/data` | Tile data source |
| `resources` | 100m / 512Mi, memory limit 2Gi | Raster rendering needs memory; adjust to your styles |
| `replicaCount`, `autoscaling.*`, `podDisruptionBudget.*` | 1, off, off | Scaling (the server is stateless, `readOnly` data can be shared by all replicas on NFS/RWX) |
| `metrics.*`, `networkPolicy.*` | off | Prometheus metrics, ingress network policy |
| `podSecurityContext`, `securityContext` | hardened | See `values.yaml` |

See [`charts/tileserver-gl/values.yaml`](charts/tileserver-gl/values.yaml) for all values.

## Verifying the chart signature

Releases are signed keylessly with [cosign](https://github.com/sigstore/cosign) from the release workflow:

```sh
cosign verify ghcr.io/joe-akeem/charts/tileserver-gl:1.1.0 \
  --certificate-identity-regexp '^https://github.com/joe-akeem/tileserver-gl-helm-chart/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Upgrading from 0.x

Chart 1.0.0 is a rewrite:
- The chart directory and name are now `charts/tileserver-gl`; templates use the `tileserver-gl.*` helpers.
- The `enabled` flag is gone (use your own conditional in a parent chart/Application).
- `args` is now `tileserver.extraArgs`; `--config` is added automatically when a config is set.
- The default image tag is `v5.7.0` (was `v4.5.1`). Check the tileserver-gl changelog for the 4.x to 5.x changes. The maplibre-gl-js 6 viewer needs WebGL2 in the browser.
- The root filesystem is read-only and the container runs as uid 999; files on data volumes must be readable by that user.
- Releases are published as OCI artifacts instead of a GitHub Pages repository.

## Development

```sh
helm plugin install https://github.com/helm-unittest/helm-unittest --verify=false   # needs Helm 4
helm unittest charts/tileserver-gl
helm lint charts/tileserver-gl -f charts/tileserver-gl/ci/full-values.yaml
helm template t charts/tileserver-gl -f charts/tileserver-gl/ci/full-values.yaml
```

CI (`.github/workflows/ci.yaml`) lints and renders on Helm 3 and Helm 4, runs the unit tests (Helm 4),  validates the manifests with kubeconform (including Gateway API and Prometheus Operator CRDs) and installs the chart in a kind cluster with a small sample tileset: plain `--file` start, `config.json` with styles and a rendered PNG tile, existing PVC and ConfigMap with metrics, plus `helm test`. The NFS volume source, Ingress and HTTPRoute are covered by unit tests and schema validation only, not by a live install. To try it locally, copy a `.mbtiles` file to `/tmp/tiles` on a kind node and install with `ci/kind-values.yaml`.

### Releasing

1. Bump `version` (and `appVersion` when upgrading tileserver-gl) in `charts/tileserver-gl/Chart.yaml` and merge.
2. Tag the commit `v<version>` and push the tag. The `Release` workflow checks that the tag matches the chart version, runs lint and unit tests, pushes `oci://ghcr.io/<owner>/charts/tileserver-gl`, signs it with cosign and creates a GitHub release.

New tileserver-gl versions are proposed by Renovate (`renovate.json`, requires the Renovate GitHub app); GitHub Actions are updated by Dependabot. A bumped `appVersion` still needs a chart version bump and a changelog entry.

## License

The chart is licensed under the Apache License 2.0 (see [LICENSE](LICENSE)). tileserver-gl itself is licensed under the BSD 2-Clause License (see its [LICENSE.md](https://github.com/maptiler/tileserver-gl/blob/master/LICENSE.md)); the chart only references its container image.
