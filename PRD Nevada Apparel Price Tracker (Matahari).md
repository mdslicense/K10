# PRD: Nevada Apparel Price Tracker (Matahari)

Dec 1, 2026 · @fransiskussa

## 1. Overview

The Nevada Apparel Price Tracker watches Nevada-brand clothing on Matahari.com and reports how far prices sit below the original price and how they moved since the previous run. It turns a manual price check into a repeatable run that updates a dashboard and sends a short analysis by email.

**Problem.** MDS Retailing has no routine view of Nevada markdown depth or of price changes between days. Checking Matahari.com by hand is slow, inconsistent and leaves no history.

**Product.** A scheduled routine that collects Nevada apparel prices, computes two measures (markdown vs. original price, and change vs. the previous run), stores a snapshot history, updates a hosted dashboard and emails the result to the owner.

## 2. Goals, non-goals and success metrics

**Goals**

- Give a consistent, repeatable view of Nevada apparel pricing on Matahari.com.
- Quantify markdowns (current vs. struck-through price) and run-over-run price movement, split into increases and decreases.
- Keep a rolling history so every run can be compared with the last one.
- Deliver the result to the owner without manual effort.

**Non-goals**

- Other brands, other Matahari private labels, footwear, bags and accessories.
- Other marketplaces (Tokopedia, Shopee) and competitor pricing.
- Bypassing CAPTCHAs, logins or bot checks.

| Metric | Target |
| --- | --- |
| Run completes on schedule | 95% of scheduled runs |
| Catalogue coverage | At least 95% of listed Nevada apparel items |
| Price accuracy | Spot-checked items match the site |
| Delivery | Analysis emailed within 30 minutes of the run |

## 3. Users and use cases

The primary user is a merchandising or e-commerce analyst at MDS Retailing; the owner of the routine receives the emailed analysis.

- See which Nevada lines (Men, Ladies, Kids) and categories are most heavily discounted.
- Spot price changes since the last run, ordered by the biggest drop.
- Notice items newly listed or removed from the site.
- Open one dashboard that always shows the latest state and history.

## 4. Scope

| Dimension | In scope | Out of scope |
| --- | --- | --- |
| Site | www.matahari.com | Tokopedia, Shopee and other channels |
| Brand | Nevada (Men, Ladies, Kids) | Details, Little M, Connexion, Cole, Pipiniko |
| Category | Tops, bottoms, dresses, outerwear, sets, sleepwear and innerwear; unclear items tagged "Other apparel" | Footwear, bags, wallets, belts, hats, watches, eyewear, other accessories |

## 5. Functional requirements

| ID | Requirement | Detail |
| --- | --- | --- |
| FR-1 | Collect prices | Read Matahari.com through a browser: search or brand-filter Nevada, page through all listings, read name, current price and struck-through price. Fallback is web search and fetch with partial coverage, stated in the output. |
| FR-2 | Item record | Per item: id (9-digit Matahari code, else URL), name, line, category, price, original\_price (equal to price if no strikethrough), url. Prices are integer Rupiah. De-duplicate by id. |
| FR-3 | Previous snapshot | Load the last snapshot from the dashboard's stored history. If none exists, treat the run as a baseline and never invent previous prices. |
| FR-4 | Markdown metrics | Items tracked; items on markdown (count and %); average, median and max depth; buckets 0–20%, 20–40%, 40–60%, 60%+; splits by line and category. |
| FR-5 | Run-over-run metrics | Items changed; increases vs. decreases; average depth of change in % and Rp, reported separately for increases and decreases; new items; removed items; full changed-item list. Depth = (new − old) / old. |
| FR-6 | Deterministic maths | Metrics come from a bundled script so numbers are consistent between runs. |
| FR-7 | Dashboard | KPI cards, markdown-bucket chart, markdown-by-line chart, increases vs. decreases chart, tables for price changes, deepest 20 markdowns, new and removed items, footer with WIB timestamp, source, method and coverage gaps. |
| FR-8 | History | Append each snapshot; keep the last 26. Update the same dashboard URL in place. |
| FR-9 | Chat summary | 3–5 sentences: run date, items tracked, markdown share and depth, changes with up/down split, notable moves. Rupiah formatted as Rp135.000. |
| FR-10 | Email delivery | Send the analysis to the owner's email after each run. |
| FR-11 | Failure alert | If the run cannot collect data or send email, notify the owner immediately with the cause. |

## 6. Constraints, dependencies and non-functional requirements

- **Browser access.** The cloud shell cannot reach matahari.com, so collection needs a browser tool (Claude in Chrome or the built-in browser). Scheduled cloud runs have no access to the owner's computer.
- **Bot protection.** On a CAPTCHA, login wall or bot check the run stops and reports; it never works around it.
- **Email connector.** Delivery needs a connected email connector (Gmail or Microsoft 365).
- **Dashboard store.** History lives in the Dashboard artifact, so the run needs read and write access to it.
- **Time zone.** Timestamps are shown in WIB (UTC+7).
- **Size.** History is capped at 26 snapshots.
- **Reproducibility.** The same input must give the same metrics.

## 7. Risks, open questions and learnings

The 30 November 2026 scheduled run did not complete: it had no browser tool to read Matahari.com and no connected email connector, so no new prices were collected and no email was sent. The dashboard still shows its 27 November update.

| Risk | Impact | Mitigation |
| --- | --- | --- |
| No browser in scheduled cloud runs | No data collected | Run the routine where a browser tool is available, or require the owner's computer |
| Email connector not connected | Result not delivered | Connect Gmail before enabling the schedule; alert on failure |
| Site layout or bot checks change | Missing or wrong prices | Spot-check each run; stop and report on bot checks |
| Partial coverage from search fallback | Misleading metrics | Label coverage gaps in the dashboard and email |

**Open questions**

- Which email address and format (inline summary or attached report) should receive results?
- What schedule fits: daily or weekly?
- Should markdown depth be flagged against a threshold, for example items above 60%?

## 8. Release plan

1. **Unblock inputs.** Connect an email connector and make a browser tool available to the scheduled run.
2. **Baseline run.** Collect the full Nevada catalogue, publish the first snapshot and confirm coverage against the site.
3. **Comparison runs.** Enable run-over-run metrics from the second run onward and verify changed-item lists.
4. **Automated delivery.** Turn on the schedule with email delivery and failure alerts.
5. **Review.** After four runs, review coverage, accuracy and whether thresholds or extra brands are wanted.
