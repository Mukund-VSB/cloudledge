# CloudLedge ☁
A local-first FinOps prototype for exploring cloud billing, monitoring budgets and identifying unusual spending.

## Run
Open index.html in a modern browser. No installation, account, network or paid API is required.

## Features
- Interactive daily spending and service breakdown charts
- CSV billing import, validation, month selector and search
- Monthly budgets stored in browser local storage
- Rule-based spending anomaly detection
- Optional utilization-based hypothetical savings estimates
- Billing and service summary CSV export

## CSV format
date,service,department,cost,utilization

Dates must use YYYY-MM-DD, cost is a non-negative number in USD, utilization is optional (0–100). Imported billing records are held in memory for the session. Sample data is synthetic; suggested savings are estimates, not verified cloud recommendations.

## Test
Run `node test.js`.

## Stack
HTML, CSS, JavaScript, SVG, localStorage. No third-party dependencies.

## Repository topics
finops, cloud-computing, cost-optimization, data-analytics, javascript, dashboard

The application starts empty. Import a billing CSV to activate analytics; the sample CSV is available as an optional download only.
