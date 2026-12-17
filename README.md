# immich-chart

Builds the upstream Immich Helm chart with its values schema bundled (immich-app/immich-charts#428) and publishes it as `oci://ghcr.io/spyrospsarras/charts/immich`. Its history comes from [SpyrosPsarras/epaflix](https://github.com/SpyrosPsarras/epaflix), the homelab GitOps repo, which deploys it by pinned digest or version. Nothing here deploys anything.

The workflow in `.github/workflows/` tests every change and publishes only from `main`. Renovate keeps the dependencies current (`renovate.json`).
