# Deployment

cdx-view is deployed as a set of Docker containers. 
This page covers a single-server production setup using Apache2.

## Prerequisites

- Docker + Docker Compose
- [`just`](https://github.com/casey/just) (optional, use raw docker commands instead)
- Apache2 with `mod_proxy`, `mod_proxy_http`, and `mod_headers`

```bash
sudo a2enmod proxy proxy_http headers
sudo systemctl restart apache2
```

## 1. Clone and configure

```bash
git clone https://github.com/TokyoTechGUC/cdx-view.git
cd cdx-view
cp .env.example .env
```

Edit `.env` for your environment:

| Variable | Description | Example |
|---|---|---|
| `STORAGE_LOCATION` | Host path where dataset files are stored | `/nas/cdx-view/storage` |
| `DB_LOCATION` | Host directory holding the SQLite database file | `/var/lib/cdx-view/db` |
| `DB_NAME` | SQLite filename inside `DB_LOCATION` | `datasets.db` |
| `USER_ID` / `GROUP_ID` | UID/GID that owns the storage directory | `1000` / `1000` |
| `HOST_CLIENT_PORT` | Host port Docker maps the client container to | `3000` |
| `HOST_SERVER_PORT` | Host port Docker maps the server container to | `8000` |
| `PUBLIC_API_URL` | URL the browser uses to reach the API — use a relative path when Apache is in front | `/map-data` |
| `BASE_PATH` | URL path prefix the client is served under | `/map` |
| `CORS_ALLOW_ORIGINS` | Comma-separated origins the server accepts CORS requests from — only needed if the client isn't same-origin with the server (see below) | (empty) |
| `COMPOSE_PROJECT_NAME` | Prefix used for container names | `cdx-view` |

> `PUBLIC_API_URL` and `BASE_PATH` are baked into the client at build time for the prod container. Rebuild the containers after changing them.

### A note on CORS
- **Same origin as the client (this setup)** — Apache reverse-proxies both `/map` (client) and `/map-data` (server) under one hostname, so from the browser's perspective they're the same origin. `PUBLIC_API_URL` can stay a relative path, and `CORS_ALLOW_ORIGINS` can stay empty.
- **Different origin** — e.g. the client and server are deployed on separate domains/subdomains, or in local dev where they run on different ports. Set `PUBLIC_API_URL` to the server's full absolute URL, and set `CORS_ALLOW_ORIGINS` to the client's origin(s) (e.g. `CORS_ALLOW_ORIGINS=https://app.example.com`) — otherwise the browser blocks the response.

## 2. Apache configuration

Add the following to your VirtualHost (or a dedicated config file in `sites-available`). Adjust the path prefixes and ports to match your `.env`.

```apache
<VirtualHost *:80>
    ServerName your-server-ip-or-domain

    # Tile/API server
    <Location /map-data/>
        ProxyPreserveHost On
        ProxyPass http://localhost:8000/
        ProxyPassReverse http://localhost:8000/
        RequestHeader set X-Forwarded-Prefix "/map-data"
    </Location>

    # SvelteKit client
    <Location /map/>
        ProxyPass http://localhost:3000/map/
        ProxyPassReverse http://localhost:3000/map/
    </Location>
</VirtualHost>
```

`ProxyPreserveHost On` passes the public `Host` header through to FastAPI so tile URLs in TileJSON responses use the correct public hostname instead of `localhost`.
`X-Forwarded-Prefix` tells the server which path prefix Apache stripped, so titiler prepends it when building tile URLs.

Enable the site and reload:

```bash
sudo a2ensite cdx-view   # if saved as /etc/apache2/sites-available/cdx-view.conf
sudo systemctl reload apache2
```

## 3. Bind container ports to localhost (security)

The server and client containers should only be reachable through Apache, not directly from the internet.
In `docker-compose.yml`, prefix the port bindings with `127.0.0.1:`:

```yaml
services:
  client:
    ports:
      - "127.0.0.1:${HOST_CLIENT_PORT}:3000"
  server:
    ports:
      - "127.0.0.1:${HOST_SERVER_PORT}:8000"
```

## 4. Build and start

```bash
just up -d --build
```

To update after a `git pull`:

```bash
git pull
just up -d --build
```

## 5. Register datasets

```bash
just db-init
```

See **[Data Registration](Data-Registration)** for the full workflow: creating a project, registering datasets, and the requirements your source file must satisfy.
