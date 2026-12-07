# Dev guide

## Publishing a new release

```
docker build --tag sentry_tunnel:latest . # Build docker image
#docker image ls | grep sentry # Find image ID
# Images are built and pushed by CI (.github/workflows/docker-publish.yml) to ghcr.io/datenlotse/sentry-tunnel
```

## Building for a different architecture

```
docker build --tag sentry_tunnel:latest --build-arg ARCH=aarch64 .
```