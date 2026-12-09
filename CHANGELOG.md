# Changelog

## 1.1.1

- Fix: metrics were unreachable (tileserver-gl binds the metrics endpoint to 127.0.0.1, so the Service and `ServiceMonitor` hit a closed port). With `metrics.enabled` a `metrics-proxy` sidecar now forwards `metrics.port` to `metrics.internalPort`. New values: `metrics.internalPort`, `metrics.proxy.resources`.
- CI scrapes the metrics through the Service from another pod instead of a port-forward.

## 1.1.0

- Optional Prometheus metrics (`metrics.*`, `ServiceMonitor`) for tileserver-gl >= 5.7.0
- Optional NetworkPolicy (`networkPolicy.*`)
- 26 unit tests with helm-unittest; kubeconform now validates HTTPRoute and ServiceMonitor against CRD schemas
- CI installs the chart with an existing PVC, an existing ConfigMap and metrics enabled
- Releases are signed with cosign (keyless); the release workflow runs lint and unit tests first
- Renovate configuration for `appVersion`, Dependabot for GitHub Actions

## 1.0.0

Rewrite of the chart (see "Upgrading from 0.x" in the README).

- tileserver-gl v5.7.0 (was v4.5.1); chart directory is now `charts/tileserver-gl`
- Hardened defaults: non-root uid 999, read-only root filesystem, no capabilities, seccomp RuntimeDefault, no service account token
- `config.json`, styles and tile data (PVC, NFS, hostPath, read-only by default) declared through values
- `tileserver.publicUrl` and `tileserver.allowedHosts` against Host header poisoning, `/health` probes
- `values.schema.json`, PodDisruptionBudget, corrected HTTPRoute defaults, pinned `helm test` image
- CI (lint, kubeconform, kind install) and OCI release to GHCR; GitHub Pages release removed
- Removed the `enabled` flag; `args` is now `tileserver.extraArgs`

## 0.2.0

Initial chart with a global `enabled` flag.
