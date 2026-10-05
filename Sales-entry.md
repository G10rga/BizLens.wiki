<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sales Entry</h1>
<p>BizLens offers three ways to record sales. All three write to the same <code>DailySale</code> table, so the forecast always sees one consistent history regardless of which method you use.</p>
<hr>
<h2>A. POS Till (<code>/pos</code>)</h2>
<p>The built-in point-of-sale is best for shops that want to ring every transaction through BizLens.</p>
<ol>
<li>Browse your active product catalog on the till screen.</li>
<li>Tap products to build a cart.</li>
<li>Choose <strong>Cash</strong> or <strong>Card</strong> at checkout.</li>
<li>Confirm the sale.</li>
</ol>
<p>What happens in the background:</p>
<ul>
<li>A <code>Sale</code> record is created with <code>source=pos</code> and individual <code>SaleItem</code> lines.</li>
<li>The <code>DailySale</code> for today is upserted (created or updated).</li>
<li>Cash payments bump <code>business.cash_on_hand</code> so your running till balance stays accurate.</li>
</ul>
<h3>Managing products</h3>
<p>Go to <strong>Products</strong> to add, edit, or deactivate items in the till catalog (name, price, category, active flag). Only active products appear on the POS screen.</p>
<hr>
<h2>B. Lens Mode (<code>/lens</code>)</h2>
<p>Lens Mode is for shops that already print fiscal receipts but do not want to ring every item individually. Photograph the receipt; BizLens extracts the total.</p>
<h3>Steps</h3>
<ol>
<li>Navigate to <strong>Lens</strong>.</li>
<li>Tap <strong>Photograph receipt</strong> (or <strong>Demo receipt</strong> for testing).</li>
<li>BizLens runs OCR and extracts: date, time, total, payment method, optional TIN, optional line items, and a confidence score.</li>
<li>Review and correct the extracted fields if needed.</li>
<li>Tap <strong>Confirm</strong> to save the sale.</li>
</ol>
<h3>OCR engine priority</h3>

Priority | Engine | Notes
-- | -- | --
1 | RapidOCR (rapidocr-onnxruntime) | Local; works offline after first model load
2 | Tesseract | Optional OS-level install
3 | OCR.space / OpenAI Vision | Only if API keys are configured
— | Demo receipt | Always works; use for walkthroughs


<ul>
<li>Files: <code>.csv</code> or <code>.xlsx</code> / <code>.xls</code></li>
<li>Dates like <code>6/25/2023 (Sun)</code> (weekday suffix) are normalized automatically.</li>
</ul>
<h3>Steps</h3>
<ol>
<li>Go to <strong>CSV Import</strong>.</li>
<li>Upload your file.</li>
<li>Preview the parsed rows.</li>
<li>Choose <strong>Merge</strong> (add to existing history) or <strong>Replace</strong> (clear and start fresh).</li>
<li>The dashboard forecast runs immediately on the imported data.</li>
</ol>
<p>Sample CSV files are included in <code>backend/sample_data/</code>.</p>
<hr>
<h2>Checking today's sales</h2>
<p>The <strong>Today's Sales</strong> screen shows:</p>
<ul>
<li>Daily total</li>
<li>Breakdown by source: POS vs Lens vs CSV</li>
<li>Cash / card split</li>
</ul>
<p>This is useful for a quick end-of-day reconciliation before the till closes.</p></body></html><!--EndFragment-->
</body>
</html>