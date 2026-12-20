# Same-origin production deployment (M5 / FE-019)

The browser only talks to the same origin and never calls the backend host
directly, because the backend has no explicit CORS configuration. In production
nginx serves the static Vite bundle and proxies `/api/*` to the backend:

```
browser -> http(s)://<web-host>/          -> nginx -> /usr/share/nginx/html
         -> http(s)://<web-host>/api/*    -> nginx -> BACKEND_UPSTREAM/*
```

`/api/v1.0/admin/*` is rejected by nginx with `404` even if dataset export is
enabled on the backend. No backend secret (`X-Dataset-Export-Key`) is present in
the image or browser bundle.

## Image

`Dockerfile` is a two-stage build:

1. `node:24-alpine` runs `npm ci` and `npm run build` with
   `VITE_API_BASE_URL=/api` (default build arg, visible in the browser bundle).
2. `nginx:stable-alpine` serves `dist/`.

Runtime settings:

| Setting | Default | Notes |
| --- | --- | --- |
| `BACKEND_UPSTREAM` | `http://backend:8080` | nginx runtime only, no trailing slash, not exposed to the browser |
| container port | `80` | publish only behind your TLS reverse proxy or on localhost for a demo |

`nginx/default.conf.template` provides:

- SPA fallback (`try_files $uri $uri/ /index.html`) so `/offers/123` deep links work;
- `/api/*` reverse proxy with the `/api/` prefix stripped;
- `404` for `/api/v1.0/admin/*`;
- long-lived caching for content-hashed `/assets/*`, `no-cache` for `index.html`;
- `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` headers;
- `GET /healthz` health endpoint used by the container `HEALTHCHECK`.

## Build and run

```powershell
docker build -t easyoffer/offer-web:local .
docker run --rm -p 127.0.0.1:8088:80 `
  -e BACKEND_UPSTREAM=http://host.docker.internal:8080 `
  easyoffer/offer-web:local
```

Set `BACKEND_UPSTREAM` to the backend service URL reachable from the nginx
container (for example `http://app:8080` on the same Compose network or
`http://backend:8080` in your orchestrator). For any public hostname terminate
TLS in front of this container and forward HTTP to port `80`.

The build arg stays same-origin in production:

```powershell
docker build --build-arg VITE_API_BASE_URL=/api -t easyoffer/offer-web:local .
```

Do not pass secrets as build args or `VITE_*` variables; everything `VITE_*`
ends up in the browser bundle.

## Local M5 demo stack

`compose.demo.yaml` joins the local backend network created by
`offer-service/compose.backend-local.yaml` and exposes the production-mode
frontend on `http://127.0.0.1:8088`:

```powershell
# terminal / directory: offer-service
docker compose -f compose.backend-local.yaml up -d

# terminal / directory: offer-web
docker compose -f compose.demo.yaml up -d --build
```

Useful checks:

```powershell
curl.exe -i http://127.0.0.1:8088/healthz
curl.exe -i http://127.0.0.1:8088/offers/17
curl.exe -s "http://127.0.0.1:8088/api/offers?size=1"
curl.exe -i http://127.0.0.1:8088/api/v1.0/admin/datasets
```

Stop the demo stack with `docker compose -f compose.demo.yaml down` (the local
backend keeps running until stopped separately).

## Environment summary

| Variable | Where | Browser-visible | Purpose |
| --- | --- | --- | --- |
| `VITE_API_BASE_URL` | build arg / env | yes | public API base path, `/api` in production |
| `API_PROXY_TARGET` | Vite dev server only | no | local dev proxy target |
| `BACKEND_UPSTREAM` | nginx runtime container | no | same-origin proxy target, no trailing slash |
