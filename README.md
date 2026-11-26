# Telecom Customer Churn & Revenue Retention Analysis

Diagnostic audit, segment churn drivers, interactive Excel dashboard, and retention action plan built in **Excel 2021**.

![Dashboard Preview](Dashboard_Preview.png)

## Executive Snapshot
- **Processed Customers:** 3,000 unique accounts (cleaned from 3,045 raw records; 45 duplicates removed)
- **Active vs. Churned:** 2,102 active (70.1%) | 898 churned (29.9% churn rate)
- **Monthly Revenue Impact:** $67,366.23 lost per month out of $224,821.96 total monthly revenue (30.0%)

## Key Churn Drivers
1. **Contract Type:** **Month-to-Month** accounts show a **43.5%** churn rate (**717** churned) and drive **$54,352.05/month** (**80.7%** of total revenue lost), compared to **13.1%** (1-Year) and **13.8%** (2-Year).
2. **Payment Method:** **Electronic Check** users have a **34.1%** churn rate (**346** churned) and **$26,786.64/month** loss (**39.8%** of total revenue lost).
3. **Support Calls:** Churn stays around **23.7%–27.7%** for `0–3` calls, but jumps to **51.6%** at **4 support calls** (`149` churned vs. `140` active) and stays elevated across `4–6` calls (**45.2%–51.6%**).

## Recommended Actions
- **Annual Plan Incentives:** Offer early Month-to-Month customers a 10% discount or add-on perk to move to 1-year plans.
- **Auto-Pay Nudge:** Offer a small one-time bill credit ($10–$15) and billing reminders to shift Electronic Check users to Auto-Pay.
- **3-Call Escalation Rule:** Flag accounts hitting 3 support calls for senior support / retention follow-up before the 4-call drop-off point.

## Files in This Repository
- `Telecom_Customer_Churn_Case_Study.pdf` (or full case study report) — Detailed diagnostic audit, findings, and recommendations
- `Customer_Churn_Executive_Dashboard_Final.xlsx` — `Raw-Data` → `Data-Audit-Log` → `Clean-Data` → `Pivot Analysis` → `Dashboard`
- `Dashboard_Preview.png` & `Dashboard_demo.mp4` — Visual preview and dashboard walkthrough
