# Forensic Evidence Dossier: `CASE-001` (Master Chronology & Artifact Analysis)

> **Case Classification:** Critical Account Compromise, Sub-Second Server Loop Exploitation & Billing Governance Breakdown  
> **Target Entity:** Anysphere, Inc. (DBA Cursor / Grok Build | EIN: 87-4436547) — Wholly Owned Subsidiary of Space Exploration Technologies Corp. (SEC CIK: 0001181412)  
> **Audit Window:** October 25, 2026 – November 23, 2026 (UTC Normalized)  
> **Evidentiary Tier:** Tier 1 (Deterministic Server Logs, Official Invoices, Payment Processor Determination & Vendor Admission)

---

## 1. Executive Summary of Findings (`CASE-001`)
This dossier consolidates raw server telemetry, official PDF invoices, payment processor determinations (**Stripe**), internal vendor admissions (**Cursor Trust & Safety**), and multi-agency federal regulatory filings documenting an uncontained security and billing governance failure:

1. **Unauthorized Post-Cancellation Extraction ($278.25 USD):** Despite explicit cancellation of automatic renewal prior to October 25, 2026, six unauthorized invoices (`ZSAWB6DQ-0016` through `ZSAWB6DQ-0021`) were processed via Stripe, including a non-consensual tier escalation to **Cursor Ultra ($200/month)**.
2. **Sub-Second Internal Loop Exploitation (91.75M Tokens / 1 Second):** Raw CSV usage logs confirm automated server-side execution at sub-second intervals (10ms–32ms) and a single-second spike consuming **91,751,986 tokens ($41.56/sec)** tied to an unmapped internal process (`source: internal | Loop ID: bc-0712291-3258-5724-9036-7308938ad114`).
3. **Ghost Consumption & Post-Closure Charge Attempts ($80.34 USD):** Nineteen days after formal cancellation and complete cessation of use, the backend logged **36.7M unauthorized On-Demand tokens** on `claude-opus-5-5` (November 13, 2026) and triggered repeated failed debit attempts for **$80.34 USD** against a permanently frozen card.
4. **Corroborated Vendor & Processor Liability:**
   * **November 19, 2026:** **Stripe Support** formally ruled in favor of the customer and covered refunds directly from Stripe's own funds as a one-time courtesy after reviewing the forensic logs.
   * **November 23, 2026:** **Cursor Trust & Safety (`Nathan`)** formally admitted in writing that *"Our systems detected suspicious activity on your account before it was deleted,"* issuing a partial **$40.24** refund while refusing direct reimbursement of the remaining **$218.01** associated with the same breach.
5. **Catastrophic Intellectual Property Loss ($108,000+):** To halt ongoing exposure of proprietary code caused by the uncontained breach, the founder was forced to permanently purge a production-ready software platform (*BlackDark*) from Cursor and GitHub, resulting in total capital and operational losses exceeding **$108,000** (including over **$27,000** in direct platform spend).

---

## 2. Master Forensic Timeline (UTC Normalized)

| Timestamp (UTC / Date) | Event Category | Verified Forensic Artifact & Key Metrics |
| :--- | :--- | :--- |
| **`2026-10-25` (Pre-Breach)** | **User Control** | Explicit cancellation of auto-renewal and spending cap lock prior to billing cycle. |
| **`2026-10-25T16:00:40.759Z`** | **Server Exploit** | Sub-second spike on `gemini-4-argon-high` consuming **91,751,986 tokens ($41.56 in 1 second)**; sub-40ms automated request intervals logged across 99 rows. |
| **`2026-10-25` – `2026-10-27`** | **Unauthorized Billing** | Six invoices issued (`ZSAWB6DQ-0016` to `0021`) totaling **$278.25 USD** (`$20.00`, `$20.03`, `$40.24`, `$95.65` Ultra upgrade, `$60.21`, `$42.12`). |
| **`2026-10-25` – `2026-10-28`** | **Support Deadlock** | Immediate breach notices (`Ticket #T-138194`) repeatedly auto-closed as "duplicates" (`T-154467`, `T-155882`) by AI bot `"Sam"` with zero human review. |
| **`2026-11-13T06:10Z` – `06:50Z`** | **Ghost Consumption** | **36.7M On-Demand tokens** logged on `claude-opus-5-5` 19 days post-cancellation; failed **$80.34 USD** debit attempt on frozen card; public forum report unlisted and redirected to `support@x.ai`. |
| **`2026-11-13` – `2026-11-19`** | **Regulatory Escalation** | Formal complaints filed with **FBI IC3**, **U.S. SEC (TCR)**, **FTC**, **CFPB**, **California AG**, **San Francisco DA**, **Delaware DOJ**, **CPPA**, and **BBB**. |
| **`2026-11-19T19:50Z`** | **Processor Ruling** | **Stripe Support** issues direct courtesy refunds covering disputed transactions upon forensic review. |
| **`2026-11-23T23:35Z`** | **Vendor Admission** | **Cursor Trust & Safety (`Nathan`)** confirms *"suspicious activity"* on account, refunds **$40.24**, and deflects remaining **$218.01** to card issuer. |

---

## 3. Verified Regulatory & Law Enforcement Reference Index

| Oversight Body / Institution | Filing Date | Official Reference / Case Identifier |
| :--- | :--- | :--- |
| **FBI Internet Crime Complaint Center (IC3)** | Nov 19, 2026 | Submission ID: `cf47156626fc4e19b9618875a441593b` (`18 U.S.C. § 1030`) |
| **U.S. Securities and Exchange Commission (SEC)** | Nov 19, 2026 | TCR Filing re: SpaceX (`CIK: 0001181412`) / Anysphere (`EIN: 87-4436547`) |
| **Federal Trade Commission (FTC)** | Nov 13, 2026 | Report Number: `#210004921` |
| **Consumer Financial Protection Bureau (CFPB)** | Nov 16, 2026 | Complaint ID: `#261116-41345957` (re: Stripe processing) |
| **Stripe Merchant Risk & Compliance** | Nov 19, 2026 | Investigation Case: `sco_Vemc7zclIkbIY7` |
| **California Office of the Attorney General** | Nov 13, 2026 | Consumer Protection Filing (`sid=1185191`) |
| **Better Business Bureau (BBB)** | Nov 14–17, 2026 | Complaint `#25516469` & BBB Scam Tracker Report |
| **Delaware DOJ / San Francisco DA / CPPA** | Nov 16–19, 2026 | State Consumer Fraud & Data Breach Filings |

---

## 4. Artifact Inventory in `/evidence/CASE-001/`
* **Raw Server Telemetry (`CSV`):** Timestamped usage logs proving sub-second execution intervals (`2026-10-25`) and post-closure ghost consumption (`2026-11-13`).
* **Official Billing Records (`PDF`):** Invoices `ZSAWB6DQ-0016` through `ZSAWB6DQ-0021` and Stripe transaction manifest (sanitized for PII).
* **Vendor & Processor Correspondence (`PNG/PDF`):** Automated AI bot closures (`Sam`), forum censorship notice (`support@x.ai`), Stripe refund determination, and Trust & Safety breach admission (`Nathan`).
* **Regulatory Filing Receipts (`PDF`):** Timestamped submission confirmations across federal and state agencies (sanitized for personal contact details).
