# APISIX API Gateway — Railway Template

Deploy **Apache APISIX** (API Gateway) + **APISIX Dashboard** (Admin Panel) + **etcd** (Config Store) on Railway.

## Architecture

```
Internet
   │
   ▼
[APISIX Gateway]  :9080  ← proxy traffic
   │              :9180  ← Admin REST API
   │
   ├── [etcd]     :2379  ← shared config store (internal only)
   │
   └── [APISIX Dashboard] :9000 ← web UI (admin panel)
```

All three services communicate over Railway's **private network** (`*.railway.internal`).
Only APISIX (:9080) and the Dashboard (:9000) are exposed publicly.

---

## Deployment Steps

### 1. Create a New Railway Project

Go to [railway.app](https://railway.app) → **New Project** → **Empty Project**.

---

### 2. Deploy etcd (Config Store)

1. Click **+ New** → **Docker Image**
2. Image: `bitnami/etcd:3.5`
3. Set these environment variables:

```
ALLOW_NONE_AUTHENTICATION=yes
ETCD_ADVERTISE_CLIENT_URLS=http://0.0.0.0:2379
ETCD_LISTEN_CLIENT_URLS=http://0.0.0.0:2379
ETCD_DATA_DIR=/bitnami/etcd/data
```

4. Go to **Settings** → mount a volume at `/bitnami/etcd/data`
5. Set the service name to `etcd`

> Railway's private DNS will resolve this as `etcd.railway.internal`

---

### 3. Deploy APISIX Gateway

1. Push this repository to GitHub
2. Click **+ New** → **GitHub Repo** → select this repo
3. Set the **Root Directory** to `apisix/`
4. Railway will use `apisix/railway.toml` automatically
5. Set these environment variables:

```
APISIX_ADMIN_KEY=your-strong-admin-key-here
APISIX_VIEWER_KEY=your-viewer-key-here
ETCD_HOST=etcd.railway.internal
ETCD_PORT=2379
```

6. Expose port **9080** (proxy) publicly
7. Keep port **9180** (Admin API) internal only

---

### 4. Deploy APISIX Dashboard

1. Click **+ New** → **GitHub Repo** → select this repo again
2. Set the **Root Directory** to `dashboard/`
3. Railway will use `dashboard/railway.toml` automatically
4. Set these environment variables:

```
ETCD_HOST=etcd.railway.internal
ETCD_PORT=2379
DASHBOARD_SECRET=your-jwt-secret-here-change-me
DASHBOARD_USERNAME=admin
DASHBOARD_PASSWORD=your-dashboard-password
```

5. Expose port **9000** publicly (or keep private if you prefer)

---

## Environment Variables Reference

### APISIX Service

| Variable | Description | Example |
|---|---|---|
| `APISIX_ADMIN_KEY` | Admin API key for full access | `edd1c9f034...` |
| `APISIX_VIEWER_KEY` | Viewer-only API key | `4054f7cf07...` |
| `ETCD_HOST` | etcd internal hostname | `etcd.railway.internal` |
| `ETCD_PORT` | etcd port | `2379` |

### Dashboard Service

| Variable | Description | Example |
|---|---|---|
| `ETCD_HOST` | etcd internal hostname | `etcd.railway.internal` |
| `ETCD_PORT` | etcd port | `2379` |
| `DASHBOARD_SECRET` | JWT signing secret | `your-random-secret` |
| `DASHBOARD_USERNAME` | Dashboard login username | `admin` |
| `DASHBOARD_PASSWORD` | Dashboard login password | `securepass` |

---

## Verify the Deployment

### Check APISIX is running

```bash
curl https://<your-apisix-domain>/apisix/status
```

### Hit the Admin API

```bash
curl -H "X-API-KEY: your-admin-key" \
  https://<your-apisix-domain>:9180/apisix/admin/routes
```

> Note: The Admin API (9180) should ideally not be publicly exposed.
> Use Railway's private networking or protect it behind IP restriction.

### Open the Dashboard

Navigate to `https://<your-dashboard-domain>` and log in with your `DASHBOARD_USERNAME` / `DASHBOARD_PASSWORD`.

---

## File Structure

```
apisix-railway/
├── apisix/
│   ├── Dockerfile           # APISIX gateway image
│   ├── railway.toml         # Railway build/deploy config
│   └── conf/
│       └── config.yaml      # APISIX configuration (uses ${{VAR}} Railway syntax)
├── dashboard/
│   ├── Dockerfile           # APISIX Dashboard image
│   ├── railway.toml         # Railway build/deploy config
│   └── conf.yaml            # Dashboard configuration
├── etcd/
│   └── README.md            # etcd setup instructions
└── README.md                # This file
```

---

## Security Notes

- **Change all default keys and passwords** before deploying to production.
- The Admin API (port 9180) should not be public — consider adding the `ip-restriction` plugin or keeping it internal-only.
- The Dashboard should be behind authentication — it is, via `DASHBOARD_USERNAME`/`DASHBOARD_PASSWORD`.
- Use HTTPS (Railway provides this automatically via its public domains).
- For production, enable etcd authentication (`ETCD_ROOT_PASSWORD`) and update `config.yaml` accordingly.

---

## Updating APISIX Version

Update the image tag in `apisix/Dockerfile`:

```dockerfile
FROM apache/apisix:3.11.0-debian   # change version here
```

Dashboard version in `dashboard/Dockerfile`:

```dockerfile
FROM apache/apisix-dashboard:3.0.1-centos   # change version here
```
