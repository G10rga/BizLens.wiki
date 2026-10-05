<html>
<body>
<!--StartFragment--><html><head></head><body><h1>BizLens Wiki</h1>
<p><strong>BizLens</strong> is a cash-flow forecasting and sales-capture tool built for Georgian small businesses — bakeries, cafés, retail shops, pharmacies, salons, and similar operations.</p>
<p>It answers one question: <em>"Will I have enough cash for rent, salaries, and suppliers — and when might I run short?"</em></p>
<hr>
<h2>Contents</h2>

Page | What it covers
-- | --
Getting Started | Installation, first login, demo account
Sales Entry | POS till, Lens Mode, CSV import
Expenses & Suppliers | Fixed costs, recurring payments
Dashboard & Forecast | Charts, 30/60/90-day cards, alerts
Architecture | Project structure, data model, API map
Deployment | Render, Ubuntu + Cloudflare Tunnel
Contributing | How to submit changes


<hr>
<h2>What BizLens does</h2>
<p>Traditional accounting looks backward. BizLens looks <strong>forward</strong>.</p>
<pre><code>Today's sales  +  known expenses  +  Georgian seasonality
        ↓
  Daily revenue series
        ↓
  Sales forecast (30–90 days)
        ↓
  Cash-flow projection (best / likely / worst)
        ↓
  Alerts when cash is about to hit the danger zone
</code></pre>
<p>Every sale — whether from the POS, a photographed receipt, or a CSV row — updates the same daily revenue table. That table is the single input to the forecasting engine. Expenses and supplier payments are spread across the calendar. The result is a day-by-day cash balance the owner can act on.</p>
<hr>
<h2>Primary audience</h2>
<p>Georgian small businesses that:</p>
<ul>
<li>Already take payments at a till or fiscal terminal</li>
<li>Know their rent / salary / supplier rhythm roughly, but not how sales and outflows collide over the next months</li>
<li>Do <strong>not</strong> need a full ERP — they need a clear forward cash view and early warnings</li>
</ul>
<p>Primary UI language is <strong>Georgian</strong> (<code>ka</code>), with a full <strong>English</strong> switch. Currency is <strong>₾ GEL</strong>.</p></body></html><!--EndFragment-->
</body>
</html># BizLens Wiki

**BizLens** is a cash-flow forecasting and sales-capture tool built for Georgian small businesses — bakeries, cafés, retail shops, pharmacies, salons, and similar operations.

It answers one question: *"Will I have enough cash for rent, salaries, and suppliers — and when might I run short?"*

---

## Contents

| Page | What it covers |
|------|----------------|
| [[Getting Started](https://claude.ai/chat/wiki-Getting-Started)](wiki-Getting-Started) | Installation, first login, demo account |
| [[Sales Entry](https://claude.ai/chat/wiki-Sales-Entry)](wiki-Sales-Entry) | POS till, Lens Mode, CSV import |
| [[Expenses & Suppliers](https://claude.ai/chat/wiki-Expenses-and-Suppliers)](wiki-Expenses-and-Suppliers) | Fixed costs, recurring payments |
| [[Dashboard & Forecast](https://claude.ai/chat/wiki-Dashboard-and-Forecast)](wiki-Dashboard-and-Forecast) | Charts, 30/60/90-day cards, alerts |
| [[Architecture](https://claude.ai/chat/wiki-Architecture)](wiki-Architecture) | Project structure, data model, API map |
| [[Deployment](https://claude.ai/chat/wiki-Deployment)](wiki-Deployment) | Render, Ubuntu + Cloudflare Tunnel |
| [[Contributing](https://claude.ai/CONTRIBUTING.md)](../CONTRIBUTING.md) | How to submit changes |

---

## What BizLens does

Traditional accounting looks backward. BizLens looks **forward**.

```
Today's sales  +  known expenses  +  Georgian seasonality
        ↓
  Daily revenue series
        ↓
  Sales forecast (30–90 days)
        ↓
  Cash-flow projection (best / likely / worst)
        ↓
  Alerts when cash is about to hit the danger zone
```

Every sale — whether from the POS, a photographed receipt, or a CSV row — updates the same daily revenue table. That table is the single input to the forecasting engine. Expenses and supplier payments are spread across the calendar. The result is a day-by-day cash balance the owner can act on.

---

## Primary audience

Georgian small businesses that:

- Already take payments at a till or fiscal terminal
- Know their rent / salary / supplier rhythm roughly, but not how sales and outflows collide over the next months
- Do **not** need a full ERP — they need a clear forward cash view and early warnings

Primary UI language is **Georgian** (`ka`), with a full **English** switch. Currency is **₾ GEL**.