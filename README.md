<!--
Copyright 2026 Exordos marketplace contributors.
Licensed under the Apache License, Version 2.0.
-->

# Exordos Snipe-IT

Exordos element wrapper for Snipe-IT.

- Element name: `snipe-it`
- Element version: `8.8.6-rc+20261217012009.4eb39845`
- Upstream archive: `https://github.com/grokability/snipe-it/archive/refs/tags/v8.8.5.tar.gz`

The pinned source and Elementizer build plan are recorded in
`exordos/elementizer.json`. The repository contains the Exordos wrapping;
the build fetches the upstream application source.

## Build locally

Run from the repository root with the Exordos CLI and a public SSH key:

```sh
exordos build -i ~/.ssh/id_rsa.pub -f
```

The generated artifacts go under `output/`. The `-f` option rebuilds existing
output.

## Versioning and releases

The Exordos CLI derives the element version from Git. A release tag on `HEAD`
sets the element version; without a tag, it generates a development version.
For a release, tag the intended commit with the corresponding element
version (without any upstream prefix such as `v`) and push it.

## GitHub Actions

`.github/workflows/exordos-element.yml` uses the shared Exordos CI workflow.
It runs on pushes to branches other than `master`, on tags, and by manual
dispatch. Tag builds are marked as `latest`. Configure the repository secret
`PUSH_CFG` for publishing.
