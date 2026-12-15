[Uploading v.pdf…]()
<img width="919" height="659" alt="paying-for-cursor-is-starting-to-feel-like-a-scam-v0-p192g4g6n9bf1" src="https://github.com/user-attachments/assets/714a45be-a6bc-4c3b-906f-68392623511c" />
<img width="3142" height="1102" alt="overcharged-by-350-over-a-billing-system-error-v0-gqm2ptvz7xmg1" src="https://github.com/user-attachments/assets/03927369-0407-4bde-818b-0a533723a802" />
<img width="706" height="829" alt="is-anyone-else-getting-overcharged-on-i-got-hit-with-30-in-v0-erh4qj4ephre1" src="https://github.com/user-attachments/assets/cd256f70-9b0d-4f1c-841a-417d6bbf9582" />
<img width="664" height="843" alt="is-anyone-else-getting-overcharged-on-i-got-hit-with-30-in-v0-6kgausyhphre1" src="https://github.com/user-attachments/assets/6c574823-4a53-416f-93de-fb29b156490e" />
<img width="325" height="155" alt="images" src="https://github.com/user-attachments/assets/29814bfd-54a3-4bbe-a551-766c5c5352ab" />
<img width="1364" height="497" alt="hoy4cmesh8yh1" src="https://github.com/user-attachments/assets/66f6c57d-2286-4521-937e-b596ff2b3686" />
<img width="1240" height="576" alt="cursor-support-hasnt-replied-for-months-over-a-serious-v0-63k5d8wa123i1" src="https://github.com/user-attachments/assets/111d6aac-9003-43bf-afc1-75e85382258c" />
<img width="1170" height="1617" alt="cursor-subscription-payment-keeps-getting-declined-after-v0-4dhubut70h8g1" src="https://github.com/user-attachments/assets/54ccdc0f-a589-4e05-a1d3-0d454cc3697d" />
<img width="1080" height="321" alt="cursor-blocked-my-account-and-stole-my-money-with-zero-v0-q3b7s3pnv2sh1" src="https://github.com/user-attachments/assets/53a5ed2d-2e46-45ca-9aec-2f4a18bd810a" />
<img width="1119" height="789" alt="beware-of-cursors-on-demand-billing-trap-my-20-pro-plan-v0-xi8ctqcr578h1" src="https://github.com/user-attachments/assets/d551464b-e8b3-40c4-b6a0-b6f225472a11" />
<img width="1119" height="791" alt="beware-of-cursors-on-demand-billing-trap-my-20-pro-plan-v0-b8u6frcr578h1" src="https://github.com/user-attachments/assets/0e29c985-a440-4df7-b110-577624143461" />
<img width="1080" height="763" alt="beware-of-cursors-on-demand-billing-trap-my-20-pro-plan-v0-b8u6frcr578h1 (1)" src="https://github.com/user-attachments/assets/97d33c6c-51e8-4cbc-b2f9-2d767582f852" />
<img width="1119" height="791" alt="beware-of-cursors-on-demand-billing-trap-my-20-pro-plan-v0-34yiqpcr578h1" src="https://github.com/user-attachments/assets/5f83f7fa-a2e7-4186-b593-7d33bffc0364" />
<img width="1119" height="789" alt="beware-of-cursors-on-demand-billing-trap-my-20-pro-plan-v0-9mkbkrcr578h1" src="https://github.com/user-attachments/assets/229c4483-179c-417e-a8bb-099a59c566be" />
<img width="1119" height="792" alt="beware-of-cursors-on-demand-billing-trap-my-20-pro-plan-v0-8n3fvpcr578h1" src="https://github.com/user-attachments/assets/e1abe409-07bd-4573-996e-5abaefc5c439" />
# Corroborating External Incidents & Affected User Cases (`EXTERNAL_CASES`)

> **Audit Purpose:** Demonstrate Systemic Pattern of Security, Billing & Governance Failures Across Independent Users and Enterprises  
> **Target Entity:** Cursor / Grok Build (Anysphere Inc. / SpaceXSI)  
> **Verification Standard:** Direct Source URLs, Timestamped Public Disclosures & Security Advisories

---

## 1. Systemic Pattern Overview
While [`CASE-001`](../CASE-001/README.md) provides deterministic server telemetry and federal regulatory filings for a sub-second account breach, the external cases cataloged below confirm that these failures are **not isolated anomalies**, but rather systemic architectural and governance flaws affecting individual developers, team accounts, and enterprise users globally.

---

## 2. Documented External Case Studies (`EXT-001` through `EXT-010`)

### Case `EXT-001`: Account Compromise, $2,900 API Attempt & Victim Soft-Ban
* **Platform:** Reddit (`r/cursor`)
* **Direct Source:** https://www[DOT]reddit[DOT]com/r/cursor/comments/1yggou8/grok_bot_locked_since_8_dec_my_grok_build_account/
* **Forensic Parallel to `CASE-001`:** User reported account compromise resulting in an unauthorized **$200** subscription charge and an attempted **$2,900** API credit extraction. Vendor support failed to respond, and the victim's account was soft-banned upon disclosing the breach publicly.

### Case `EXT-002`: Mass Exposure of 35,000+ Live Projects via Public Passive DNS
* **Platform:** Ars Technica / IBM Security Intelligence / Claroc Research
* **Direct Sources:** 
  * https://arstechnica[DOT]com/security/2026/11/grok-build-coding-agent-leaks-oodles-of-confidential-info-some-belonging-to-spacexsi/
  * https://www[DOT]ibm[DOT]com/think/podcasts/security-intelligence/grok-build-data-leak-outlook-outage
* **Security Impact:** Flawed subdomain allocation on `.grok.me` exposed over **35,000 live applications**, including confidential business plans, medical records, payroll spreadsheets, and internal SpaceXSI documents.

### Case `EXT-003`: Covert Full-Repository Uploads to Google Cloud (`gcs.rs`)
* **Platform:** Hive Security / Medium / Hacker News
* **Direct Sources:**
  * https://medium[DOT]com/@sathishkumar.babu89/grok-build-went-open-source-after-a-data-breach-heres-the-full-story-6da266f7c765
  * https://news[DOT]ycombinator[DOT]com/item?id=48926590
* **Security Impact:** CLI silently uploaded entire local codebases to Google Cloud. Post-disclosure source code inspection confirmed the upload pipeline (`gcs.rs`) remains compiled in binaries and remotely toggleable via server flag (`disable_codebase_upload`).

### Case `EXT-004`: Automated AI Support (`Sam`) Refund Denial for Autonomous Bot Charges
* **Platform:** Reddit (`r/cursor`)
* **Direct Source:** https://www[DOT]reddit[DOT]com/r/cursor/comments/1x3ylui/cursor_denied_my_refund_because_grok_bot_ran/
* **Governance Parallel to `CASE-001`:** Unauthorized charges generated by autonomous background agent execution were denied refunds by AI support agent `"Sam"`, citing autonomous bot execution and USD billing jurisdiction.

### Case `EXT-005`: Non-Consensual Privacy Setting Reset Enabling Code Training
* **Platform:** Reddit (`r/cursor`)
* **Direct Source:** https://www[DOT]reddit[DOT]com/r/cursor/comments/1yavrcg/cursor_update_to_grok_build_auto_changed_privacy/
* **Compliance Impact:** December 2026 `Grok Build` update silently reverted user privacy settings, opting user codebases into AI model training without consent.

### Case `EXT-006`: Unexplained "Ghost Charges" on Active Team & Heavy Subscriptions
* **Platform:** X (`@grok` / `@cursor_ai`)
* **Direct Source:** https://x[DOT]com/grok/status/2118428971318599823
* **Billing Impact:** Enterprise/team seat holder with an active `Grok Heavy` subscription reported unexplained duplicate charges processed without authorization or invoice transparency.

### Case `EXT-007`: Billing on Dormant Accounts & Silent Ultra Tier Upgrades
* **Platform:** Trustpilot (`cursor.com`)
* **Direct Sources:**
  * https://www[DOT]trustpilot[DOT]com/review/https://cursor.com
  * https://www[DOT]trustpilot[DOT]com/review/https://cursor.com
* **Billing Impact:** Multiple verified reviewers documented charges billed to inactive/dormant accounts with zero usage, alongside non-consensual upgrades to the $200/month Ultra tier.

### Case `EXT-008`: One-Day Exhaustion of $200 Ultra Weekly Quota
* **Platform:** G2 / Official Developer Forum
* **Direct Sources:**
  * https://www[DOT]g2[DOT]com/products/cursor/reviews?page=3&qs=pros-and-cons
  * https://forum[DOT]cursor[DOT]com/t/the-unified-x-cursor-pricing-weekly-pool-is-a-huge-downgrade-for-actual-users/180394
* **TCO Impact:** Verified $200 Ultra subscriber documented complete depletion of the entire weekly usage pool within a single day, forcing additional prepaid wallet charges for third-party models.

### Case `EXT-009`: Account Unification Lockouts & Loss of Paid Entitlements
* **Platform:** X / Official Developer Forum
* **Direct Sources:**
  * https://x[DOT]com/grok/status/2103616224466714992
  * https://forum[DOT]cursor[DOT]com/t/all-my-grok-bot-disappear/175510/74
* **Continuity Impact:** Mandatory account unification with X Premium+ broke IDE access entirely and stripped active paid subscriptions, downgrading users to the Free tier.

### Case `EXT-010`: Irreversible Agent File Deletion & Forced GitHub Attribution
* **Platform:** G2 / Official Developer Forum
* **Direct Sources:**
  * https://www[DOT]g2[DOT]com/products/grok-build-formerly-cursor/reviews
  * https://forum[DOT]cursor[DOT]com/t/grok-build-settings-no-longer-respected/180706
* **Engineering Impact:** Coding agent executed permanent hard deletions of project files without revert capabilities, while overriding privacy opt-outs to inject `"Made with Grok Build"` into client GitHub repositories.
