# SAADAA — NPD Post-Launch Reporting

Standard and reference templates for the post-launch performance report published by the NPD team after every product launch.

## Contents

- `standard/SAADAA-Post-Launch-Report-Standard.docx` — the reporting standard (v1.7): 9 report sections, cadence (Day-14 Pulse / Day-45 Full), canonical metric definitions & formulas, data sources, verdict framework, publishing checklist.
- `sample-report/SAMPLE-launch-report-pure-linen.html` — interactive reference report (open in any browser). Follows the standard end-to-end using the June 2026 Pure Linen launch. Sections tagged REAL use live Shopify data; SAMPLE figures are placeholders. Includes the channel filter (All / Website / Amazon / Myntra / Store).
- `sample-report/pure-linen-exploration-dashboard.html` — the original exploration dashboard for the Pure Linen launch (real data).

## Key definitions

- STR = units sold ÷ (units sold + on-hand inventory), since launch
- DOH = on-hand inventory ÷ items sold per day
- Return rate is measured on **delivered** units; RTO rate on **dispatched** units — RTO is never a return.
- Realized price ratio (net ASP ÷ MRP vs plan) replaces full-price STR, given the standing Buy-3-Get-1.

Data sources: Shopify, GA4, Return Prime, Robylon, Meta Ads, Shipping/3PL, Amazon Seller Central, Myntra Partner Portal, Store POS, finance sheet.
