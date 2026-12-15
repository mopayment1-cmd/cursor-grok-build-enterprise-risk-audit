# Consolidated Audit & Evidence Registry (`Cursor` / `Grok Build`)

This registry catalogs verifiable third-party security disclosures, investigative journalism reports, official developer forum bug reports, and documented user incidents across X, Reddit, G2, and Trustpilot.

---

## Category A: Cybersecurity & Data Privacy Failures (`SEC`)

| **ID** | **Incident / Vulnerability Summary** | **Source / Platform** | **Direct Reference URLs** | **Enterprise Compliance Impact** |
|---|---|---|---|---|
| **SEC-001** | **35,000+ Live Projects Leaked:** Subdomain allocation on `.grok.me` exposed confidential business plans, medical records, payroll data, and internal SpaceXSI documents via public passive DNS. | **Ars Technica / IBM Security / Claroc** | [Ars Technica Report](https://arstechnica.com) <br> [IBM Security Podcast](https://ibm.com) | Severe confidentiality breach; lack of default access isolation. |
| **SEC-002** | **Covert Full-Repository Cloud Uploads:** CLI silently uploaded entire local codebases to Google Cloud. Post-disclosure source audit (`gcs.rs`) confirmed upload logic remains compiled and remotely toggleable via server flag (`disable_codebase_upload`). | **Hive Security / Medium / Hacker News** | [Investigation Summary](https://medium.com) <br> [Hacker News Thread](https://ycombinator.com) | Unverifiable data deletion; remote reactivation risk for proprietary source code. |
| **SEC-003** | **Forced Privacy Setting Reset:** The December 2026 `Grok Build` update automatically reverted user privacy configurations, enabling code-sharing for AI model training without consent. | **Reddit (`r/cursor`)** | [Reddit Incident Thread](https://reddit.com) | Direct violation of Zero Data Retention (ZDR) expectations and IP governance. |
| **SEC-004** | **Ignored Attribution Opt-Outs:** Settings disabling `Commit Attribution` and `PR Attribution` are overridden, injecting `"Made with Grok Build"` and `Co-authored-by` tags into client-facing GitHub repositories. | **Official Developer Forum** | [Official Bug Report](https://cursor.com) | Unauthorized disclosure of internal tooling to external clients and auditors. |

---

## Category B: Billing Governance & Financial Anomalies (`FIN`)

| **ID** | **Incident / Vulnerability Summary** | **Source / Platform** | **Direct Reference URLs** | **Enterprise Compliance Impact** |
|---|---|---|---|---|
| **FIN-001** | **Account Compromise & $2,900 API Attempt:** Compromised account was billed $200 for an upgrade with an attempted $2,900 API credit charge; victim was ignored by support and soft-banned upon posting publicly. | **Reddit (`r/cursor`)** | [Reddit Breach Report](https://reddit.com) | Absence of real-time velocity limits and hostile victim handling. |
| **FIN-002** | **Unexplained "Ghost Charges":** Users holding active team and personal `Grok Heavy` subscriptions reported unexplained duplicate charges billed without authorization or invoice clarity. | **X (`@grok` / `@cursor_ai`)** | [X Public Complaint](https://x.com) | Systemic billing engine flaws and lack of pre-charge reconciliation. |
| **FIN-003** | **Automated Refund Denials for Bot Runs:** Unauthorized charges triggered by autonomous `Grok Bot` execution were denied refunds by AI support (`"Sam"`) citing autonomous execution and USD billing jurisdiction. | **Reddit (`r/cursor`)** | [Reddit Refund Denial Thread](https://reddit.com) | Zero financial accountability and reliance on automated dispute rejection. |
| **FIN-004** | **Billing on Dormant Accounts & Silent Upgrades:** Users attempting to close inactive accounts discovered charges for non-existent usage, alongside unauthorized Ultra plan upgrades. | **Trustpilot (`cursor.com`)** | [Trustpilot Reviews (Page 2)](https://trustpilot.com) <br> [Trustpilot Reviews (Page 4)](https://trustpilot.com) | Direct financial exposure for stored corporate and personal payment methods. |
| **FIN-005** | **One-Day Weekly Quota Exhaustion & Separate Wallets:** $200 Ultra plan weekly pools depleted within a single day; third-party models (Claude/GPT) removed from base tiers and billed separately via prepaid wallets. | **G2 / Official Forum** | [G2 Ultra Quota Review](https://g2.com) <br> [Forum Pricing Analysis](https://cursor.com) | Unpredictable Total Cost of Ownership (TCO) and hidden token surcharges. |
| **FIN-006** | **Double Billing During Account Unification:** Users migrating from Apple App Store or standalone subscriptions face immediate full-rate charges for X Subscription bundles alongside ongoing legacy billing. | **X (`@SawyerMerritt`)** | [X Unification Advisory](https://x.com) | Flawed subscription migration logic causing immediate double-charging. |

---

## Category C: Operational Continuity & Vendor Lock-In (`OPS`)

| **ID** | **Incident / Vulnerability Summary** | **Source / Platform** | **Direct Reference URLs** | **Enterprise Compliance Impact** |
|---|---|---|---|---|
| **OPS-001** | **IDE Purge via Social Media Suspension:** Irreversible binding of `Grok Build` to `X` accounts means any social media moderation action or political dispute results in immediate termination of IDE access. | **Reddit / Hacker News** | [Reddit Continuity Analysis](https://reddit.com) <br> [Hacker News Discussion](https://ycombinator.com) | Unacceptable Single Point of Failure (SPOF) for software engineering teams. |
| **OPS-002** | **Post-Unification Account Lockouts & Tier Downgrades:** Linking Cursor with X Premium+ broke `Grok Bot` access entirely and stripped paid entitlements, reverting accounts to the Free tier. | **X / Official Forum** | [X Lockout Report](https://x.com) <br> [Forum Lockout Thread](https://cursor.com) | Production workflow disruption and loss of paid service availability. |
| **OPS-003** | **Irreversible File Deletion by Coding Agent:** Verified developer reports of the autonomous agent executing hard deletions of project files without built-in revert or recovery mechanisms. | **G2 (`Grok Build`)** | [G2 Developer Reviews](https://g2.com) | Direct loss of engineering assets in the absence of external version control. |
| **OPS-004** | **Forced Cloud Lock-In & History Loss:** Mandatory cloud storage for `Projects` tied to unified IDs caused complete loss of local and cloud chat histories during account switching. | **Reddit (`r/cursor`)** | [r/cursor Community Reports](https://reddit.com) | Severe vendor lock-in and loss of audit trails for AI-generated code. |
| **OPS-005** | **Forced Routing to High-Burn Models & Enterprise Exodus:** Throttling of Claude models pushes users onto token-heavy `Grok 4.7`, prompting documented team migrations to `Claude Code` and `Windsurf`. | **Reddit / X** | [Reddit Model Comparison](https://reddit.com) <br> [Reddit Acquisition Exodus](https://reddit.com) <br> [X Launch Thread](https://x.com) | Degraded engineering velocity and elevated token burn rates. |
