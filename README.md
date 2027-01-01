# Konekta 2026 - Official Website

[![Visit Live Site](https://img.shields.io/badge/Live%20Site-konekta.ch-blue)](https://konekta.ch)

THis repository builds the official website and app for Konekta 2026. Its source is based on
the [conveniat27 repository](https://github.com/cevi/conveniat-webpage/).

Every release of conveniat-webpage starts the workflow "Build Dev Deployment Image", which builds that
release and puts it on konekta.ch. Started by hand, it builds the latest release, or the branch or
tag entered as `ref`.

Build and publish the image from your own machine, with `BRANCH_NAME` as the branch or tag to build:

```bash
BRANCH_NAME=v1.85.0 docker compose -f docker-compose.dev.yml build  --no-cache \
  && docker push registry.cevi.tools/cevi/konekta-webpage:dev
```