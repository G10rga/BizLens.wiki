<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Architecture</h1>
<h2>Repository layout</h2>
<pre><code>BizLens/
├── backend/
│   ├── run.py                  # App entry point
│   ├── requirements.txt
│   ├── app/
│   │   ├── models.py           # SQLAlchemy models
│   │   ├── routes/             # Flask blueprints (/api/*)
│   │   └── services/
│   │       ├── forecast.py     # Sales forecast + cash projection
│   │       ├── cashflow.py     # Cash timeline builder
│   │       ├── alerts.py       # Alert generation
│   │       ├── ocr.py          # RapidOCR / Tesseract / cloud OCR
│   │       ├── csv_import.py   # CSV / Excel parser
│   │       └── georgian_calendar.py  # Seasonality + holidays
│   ├── seed.py                 # Demo Mziuri Bakery dataset
│   ├── sample_data/            # Example CSVs and receipt text
│   └── instance/               # SQLite DB + Lens uploads (local only)
├── web/
│   ├── src/
│   │   ├── pages/              # React pages (Landing, Auth, Onboarding, POS, Lens, …)
│   │   └── i18n/               # ka.js + en.js translation dictionaries
│   └── dist/                   # Production build served by Flask
├── deploy/                     # Ubuntu + nginx + Cloudflare Tunnel scripts
├── bin/                        # Render build / start scripts
├── render.yaml                 # Render Blueprint
└── .env.example
</code></pre>
<hr>
<h2>Request flow</h2>
<pre><code>Browser
  │
  ├── Static assets &amp; SPA  ──→  Flask serves web/dist for / and client routes
  │
  └── /api/*  ──→  Flask blueprints
                      │
                      ├── SQLAlchemy  ──→  SQLite (dev) or PostgreSQL (prod)
                      │
                      └── Services
                            ├── forecast  (Prophet or seasonal baseline)
                            ├── OCR       (RapidOCR → Tesseract → cloud)
                            ├── cashflow
                            └── alerts
</code></pre>
<hr>
<h2>Data model</h2>

Entity | Role
-- | --
User | Account, language preference
Business | Profile, cash on hand baseline, Lens expected receipts/day
Product | Till catalog items
Sale | Individual transaction (source: pos \| lens \| csv)
SaleItem | Line items within a POS sale
DailySale | Normalized daily revenue — the single input to forecasting
FixedExpense | Monthly costs with due day of month
SupplierPayment | Recurring outflows (every N days from next due date)
Alert | Generated warnings with English + Georgian text fields
CsvImport | Import audit log
ReceiptCapture | Lens photo, OCR text, parse result, link to Sale


<p>Python <strong>3.11</strong> is the supported production version. Newer interpreters often break Prophet and RapidOCR binary wheels.</p></body></html><!--EndFragment-->
</body>
</html>