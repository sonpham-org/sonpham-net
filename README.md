# sonpham.net

Personal academic & machine learning portfolio for **Son Pham**.

Static HTML/CSS/JS site served via Caddy on Railway.

## Local Preview

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

## Deploy on Railway

Uses `Dockerfile` + `Caddyfile` + `railway.json` (zero build dependencies; serves gzip/zstd static files on `$PORT`).
