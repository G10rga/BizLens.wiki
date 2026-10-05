<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Getting Started</h1>
<h2>Prerequisites</h2>

Tool | Version | Notes
-- | -- | --
Python | 3.11 | 3.12+ often breaks Prophet / RapidOCR wheels
Node.js | 18 + | For the React/Vite frontend
npm | 9 + | Bundled with Node
Git | any |  


<hr>
<h2>First-run onboarding</h2>
<p>After registering a new account you will be taken through a four-step wizard:</p>
<ol>
<li><strong>Business profile</strong> — name, type (bakery / restaurant / retail / pharmacy / salon / other), city</li>
<li><strong>Fixed expenses</strong> — rent, salaries, utilities, and other monthly costs with their due day</li>
<li><strong>Suppliers</strong> — recurring payments with amount, frequency (every N days), and next due date</li>
<li><strong>Cash on hand</strong> — your starting balance; this is the baseline for all projections</li>
</ol>
<p>You cannot access the dashboard until onboarding is complete.</p>
<hr>
<h2>Next steps</h2>
<ul>
<li><a href="https://claude.ai/chat/wiki-Sales-Entry">Sales Entry</a> — add your first sales via POS, Lens, or CSV</li>
<li><a href="https://claude.ai/chat/wiki-Dashboard-and-Forecast">Dashboard &amp; Forecast</a> — read the 30/60/90-day cash picture</li>
<li><a href="https://claude.ai/chat/wiki-Deployment">Deployment</a> — go live on Render or a VPS</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Getting Started

## Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| Python | **3.11** | 3.12+ often breaks Prophet / RapidOCR wheels |
| Node.js | 18 + | For the React/Vite frontend |
| npm | 9 + | Bundled with Node |
| Git | any | |

---

## Local installation

```bash
# 1. Clone
git clone https://github.com/G10rga/BizLens.git
cd BizLens

# 2. Python environment
python3.11 -m venv .venv
source .venv/bin/activate          # Windows: .\.venv\Scripts\Activate.ps1

# 3. Backend dependencies
pip install -r backend/requirements.txt

# 4. (Optional) OCR support for Lens Mode
pip install rapidocr-onnxruntime onnxruntime Pillow

# 5. Build the frontend
cd web && npm install && npm run build && cd ..

# 6. Configure environment
cp .env.example .env               # edit as needed

# 7. Start the server
cd backend && python run.py
```

Open **http://127.0.0.1:5000/**

### Dev mode (hot-reload UI)

Run two terminals:

```bash
# Terminal 1 — API
cd backend && python run.py

# Terminal 2 — Vite dev server
cd web && npm run dev
```

Open **http://127.0.0.1:5173/** — Vite proxies `/api` to Flask.

---

## Demo account

When `DEMO_SEED=true` is set in `.env`, the server auto-seeds **Mziuri Bakery**:

| Field | Value |
|-------|-------|
| Email | `demo@bizlens.ge` |
| Password | `demo1234` |

The demo business includes a full sales history, expenses, and supplier payments so you can explore the dashboard and forecast immediately.

---

## Environment variables

Copy `.env.example` to `.env` and adjust:

| Key | Required | Description |
|-----|----------|-------------|
| `SECRET_KEY` | ✅ | Flask session secret |
| `JWT_SECRET_KEY` | ✅ | JWT signing key |
| `DATABASE_URL` | — | Postgres URL; defaults to local SQLite |
| `DEMO_SEED` | — | `true` to seed Mziuri Bakery on first run |
| `OPENAI_API_KEY` | — | Optional cloud OCR fallback for Lens Mode |
| `PYTHON_VERSION` | — | Pin to `3.11.11` on Render |

---

## First-run onboarding

After registering a new account you will be taken through a four-step wizard:

1. **Business profile** — name, type (bakery / restaurant / retail / pharmacy / salon / other), city
2. **Fixed expenses** — rent, salaries, utilities, and other monthly costs with their due day
3. **Suppliers** — recurring payments with amount, frequency (every N days), and next due date
4. **Cash on hand** — your starting balance; this is the baseline for all projections

You cannot access the dashboard until onboarding is complete.

---

## Next steps

- [[Sales Entry](https://claude.ai/chat/wiki-Sales-Entry)](wiki-Sales-Entry) — add your first sales via POS, Lens, or CSV
- [[Dashboard & Forecast](https://claude.ai/chat/wiki-Dashboard-and-Forecast)](wiki-Dashboard-and-Forecast) — read the 30/60/90-day cash picture
- [[Deployment](https://claude.ai/chat/wiki-Deployment)](wiki-Deployment) — go live on Render or a VPS