<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Deployment</h1>
<p>BizLens supports two main deployment targets: <strong>Render</strong> (PaaS, easiest) and <strong>Ubuntu VPS + Cloudflare Tunnel</strong> (self-hosted).</p>
<hr>
<h2>Option A — Render (recommended)</h2>
<h3>Blueprint (one-click)</h3>
<ol>
<li>Push your repo to GitHub.</li>
<li>Open the <a href="https://dashboard.render.com/">Render Dashboard</a> → <strong>New</strong> → <strong>Blueprint</strong>.</li>
<li>Select the BizLens repo (<code>render.yaml</code> at the root is detected automatically).</li>
<li>Click <strong>Apply</strong> — Render creates:
<ul>
<li><code>bizlens</code> — Python 3.11 web service (gunicorn)</li>
<li><code>bizlens-db</code> — Managed PostgreSQL</li>
</ul>
</li>
<li>Wait for the build (npm build + pip install including Prophet — can take a few minutes).</li>
</ol>
<p>Your app will be live at <code>https://bizlens.onrender.com</code> (or similar).</p>
<p>Set <code>DEMO_SEED=true</code> in Render's environment variables to auto-seed the Mziuri Bakery demo on first boot.</p>
<h3>Manual web service</h3>
<p>If you prefer not to use a Blueprint:</p>

Setting | Value
-- | --
Runtime | Python 3
Build command | bash bin/render-build.sh
Start command | bash bin/render-start.sh
Health check path | /api/health


<p>To use PostgreSQL on a VPS, set <code>DATABASE_URL=postgresql://user:pass@host/dbname</code> in your <code>.env</code>.</p></body></html><!--EndFragment-->
</body>
</html># Deployment

BizLens supports two main deployment targets: **Render** (PaaS, easiest) and **Ubuntu VPS + Cloudflare Tunnel** (self-hosted).

---

## Option A — Render (recommended)

### Blueprint (one-click)

1. Push your repo to GitHub.
2. Open the [[Render Dashboard](https://dashboard.render.com/)](https://dashboard.render.com) → **New** → **Blueprint**.
3. Select the BizLens repo (`render.yaml` at the root is detected automatically).
4. Click **Apply** — Render creates:
   - `bizlens` — Python 3.11 web service (gunicorn)
   - `bizlens-db` — Managed PostgreSQL
5. Wait for the build (npm build + pip install including Prophet — can take a few minutes).

Your app will be live at `https://bizlens.onrender.com` (or similar).

Set `DEMO_SEED=true` in Render's environment variables to auto-seed the Mziuri Bakery demo on first boot.

### Manual web service

If you prefer not to use a Blueprint:

| Setting | Value |
|---------|-------|
| Runtime | Python 3 |
| Build command | `bash bin/render-build.sh` |
| Start command | `bash bin/render-start.sh` |
| Health check path | `/api/health` |

#### Build script (what `render-build.sh` does)
```bash
pip install -r requirements.txt
npm --prefix web ci
npm --prefix web run build
```

#### Start script (what `render-start.sh` does)
```bash
gunicorn --chdir backend run:app \
  -b 0.0.0.0:$PORT \
  --workers 1 --threads 4 --timeout 180
```

#### Required environment variables

| Key | Notes |
|-----|-------|
| `SECRET_KEY` | Generate a random value in Render |
| `JWT_SECRET_KEY` | Generate a random value in Render |
| `DATABASE_URL` | Auto-set by Render Blueprint; paste manually otherwise |
| `DEMO_SEED` | `true` to seed demo account |
| `PYTHON_VERSION` | `3.11.11` |
| `OPENAI_API_KEY` | Optional — cloud OCR for Lens Mode |

#### Known Render caveats

- **Ephemeral disk**: Lens photo uploads are lost on redeploy. Sales records stored in PostgreSQL are safe.
- **Cold starts**: Free-tier services sleep after inactivity. The first request after sleep may be slow.
- **Forecast timeout**: Prophet can take up to ~20 seconds on the first forecast. The gunicorn timeout is set to 180s to accommodate this.
- **Python version**: Always pin to `3.11.x`. Python 3.14 breaks Prophet and RapidOCR.

---

## Option B — Ubuntu VPS + Cloudflare Tunnel

This is the setup documented in `deploy/DEPLOY.md`. It runs BizLens on a server you control, exposed to the internet via Cloudflare without opening any inbound firewall ports.

### Architecture

```
Internet
  → Cloudflare Tunnel
    → nginx  (127.0.0.1:8088)
      → gunicorn  (127.0.0.1:8020)
        → Flask + SPA
```

### Quick setup

```bash
sudo mkdir -p /opt/bizlens
sudo git clone https://github.com/G10rga/BizLens.git /opt/bizlens
cd /opt/bizlens
sudo ./deploy/setup-ubuntu.sh
```

This script installs dependencies, builds the frontend, sets up a Python venv, creates a systemd service, and configures nginx.

### Add the hostname to your Cloudflare Tunnel

Edit `/etc/cloudflared/config.yml` and add:

```yaml
- hostname: bizlens.yourdomain.com
  service: http://127.0.0.1:8088
```

Then route DNS and restart:

```bash
sudo cloudflared tunnel route dns <TUNNEL_NAME> bizlens.yourdomain.com
sudo systemctl restart cloudflared
```

Verify:

```bash
curl -sS http://127.0.0.1:8088/api/health
```

### Port conflict

If port 8088 is already in use:

```bash
sudo BIZLENS_NGINX_PORT=8089 ./deploy/setup-ubuntu.sh
```

Point the Cloudflare ingress at port 8089 instead.

### Updating

```bash
cd /opt/bizlens
sudo git pull
source .venv/bin/activate
pip install -r backend/requirements.txt
cd web && npm ci && npm run build && cd ..
sudo systemctl restart bizlens
```

---

## Database

| Environment | Database |
|-------------|----------|
| Local dev | SQLite (`backend/instance/app.db`) |
| Render | Managed PostgreSQL (auto-provisioned by Blueprint) |
| Ubuntu VPS | Your choice — SQLite for low traffic, PostgreSQL recommended for production |

To use PostgreSQL on a VPS, set `DATABASE_URL=postgresql://user:pass@host/dbname` in your `.env`.