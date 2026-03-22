# aperture-test-app

Minimal hello-world app for testing the Aperture → GitHub → Dokploy deployment pipeline.

## Stack

- **nginx:alpine** serving a single static HTML page
- No build step, no dependencies, no surprises

## Files

| File | Purpose |
|------|---------|
| `index.html` | The app |
| `Dockerfile` | Builds an nginx:alpine image, copies index.html |
| `docker-compose.yml` | `build + restart: unless-stopped` — Dokploy manages ports and routing |

## Deploy

Dokploy handles domain routing and HTTPS via Traefik. No labels needed in the compose file.

```bash
# Peppy deploys this via:
just dokploy-compose-deploy <composeId>
```
