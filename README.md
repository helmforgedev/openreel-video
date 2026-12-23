# OpenReel Video

HelmForge container image for OpenReel Video, a browser-based video editor.

## Image

- `docker.io/helmforge/openreel-video:v2.0.1`

The image builds the upstream `Augani/openreel-video` release and serves the
Vite static output with an unprivileged NGINX runtime on port `8080`.

## Runtime Defaults

- Non-root runtime image.
- SPA fallback to `index.html`.
- `/healthz` endpoint for probes.
- COOP/COEP headers enabled for browser APIs used by video/WASM workflows.

## Upgrading to OpenReel 2

OpenReel 2 adds browser-based visual editing with an optional AI provider,
including requested preview frame inspection and editable visual effects.
Standard editing remains local to the browser. When using AI editing, requested
frames may be sent to the configured provider. The AI connection dialog allows
users to disable frame sharing. Export or back up existing browser projects
before upgrading. The image serves the desktop-browser web editor, while native
desktop and mobile applications are distributed by upstream.

See the [upstream 2.0 release notes](https://github.com/Augani/openreel-video/blob/v2.0.1/docs/releases/v2.0.0.md)
and [2.0.1 patch release](https://github.com/Augani/openreel-video/releases/tag/v2.0.1).

## Build Locally

```bash
docker build \
  --build-arg OPENREEL_VERSION=v2.0.1 \
  -t helmforge/openreel-video:v2.0.1 .
docker run --rm -p 8080:8080 helmforge/openreel-video:v2.0.1
curl -fsS http://127.0.0.1:8080/healthz
```

## Source

- Upstream: [Augani/openreel-video](https://github.com/Augani/openreel-video)
- Image: [helmforgedev/openreel-video](https://github.com/helmforgedev/openreel-video)
