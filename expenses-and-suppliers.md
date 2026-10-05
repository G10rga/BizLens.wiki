<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Expenses &amp; Suppliers</h1>
<p>Knowing your outflows is just as important as recording your sales. BizLens maps both fixed monthly costs and recurring supplier payments onto the calendar so the cash-flow forecast knows exactly when money leaves your account.</p>
<hr>
<h2>Fixed Expenses</h2>
<p>Fixed expenses are costs that recur every month on a predictable day — rent, salaries, utilities, and similar items.</p>
<h3>Adding a fixed expense</h3>
<p>Go to <strong>Expenses → Fixed</strong> and enter:</p>

Field | Description
-- | --
Name | e.g. "Rent", "Staff salaries", "Electricity"
Amount (₾) | Monthly amount
Due day | Day of month the payment is due (1–31)


<h3>How they appear in the forecast</h3>
<p>BizLens walks the next-due date forward (and backward if needed) by the interval across the forecast window. Each landing date becomes an expense marker on the cash timeline.</p>
<hr>
<h2>How expenses drive the cash projection</h2>
<p>The forecasting engine combines:</p>
<ol>
<li><strong>Daily revenue forecast</strong> (from sales history + seasonality)</li>
<li><strong>Fixed expense calendar</strong> (expanded monthly due days)</li>
<li><strong>Supplier payment schedule</strong> (N-day walk from next-due date)</li>
</ol>
<p>For each day in the projection window:</p>
<pre><code>cash[day] = cash[day-1] + revenue_forecast[day] − expenses[day]
</code></pre>
<p>Three paths are computed — <strong>best</strong>, <strong>likely</strong>, <strong>worst</strong> — based on the upper/lower forecast bands. When cash drops below ₾500 the zone turns yellow; below ₾500 is a danger-zone alert.</p>
<hr>
<h2>Tips</h2>
<ul>
<li>Enter <strong>all</strong> your regular outflows, even small ones. Missing a supplier causes the forecast to look rosier than reality.</li>
<li>Use a realistic <strong>cash on hand</strong> baseline (set in onboarding / Settings). The projection starts from that number.</li>
<li>If a one-off large payment is coming (equipment, renovation), add it as a supplier with <code>every_n_days</code> set far in the future.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>