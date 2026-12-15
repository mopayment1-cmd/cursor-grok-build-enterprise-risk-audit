# Global Coalition Contribution & Evidence Submission Guidelines

> **Audit Scope:** Cursor / Grok Build (Anysphere Inc. / SpaceXSI)  
> **Coalition Scale:** 370+ Affected Developers, Founders, Security Researchers & Enterprise Teams  
> **Standard:** ISO/IEC 27037 Digital Evidence Preservation & Strict PII Compliance

---

## 1. Purpose of This Open Audit Database
This repository operates as a **global, community-verified risk and governance registry**. We welcome documented billing anomalies, security disclosures, and operational continuity failures from affected users and enterprise IT teams worldwide.

---

## 2. How to Submit Your Evidence (3 Simple Channels)

### Channel A: Standard Victim Intake (Recommended for Affected Users)
1. Navigate to the [**Issues**](../../issues) tab.
2. Open the pinned **`[GLOBAL COALITION INTAKE]`** thread.
3. Reply using the standardized case format (Account Tier, Incident Category, Disputed USD Amount, Ticket/Regulatory IDs, and Timeline).

### Channel B: Technical & Security Disclosures (For Security Researchers & CISOs)
1. Open the pinned **`[SECURITY ADVISORY]`** issue or start a thread in [**Discussions**](../../discussions).
2. Provide reproducible technical observations, network/DNS logs, or compliance audit findings.

### Channel C: Direct Pull Request (For Verified PDF/CSV Artifacts)
1. Fork this repository and add sanitized artifacts under `/evidence/EXTERNAL_CASES/` using the naming convention `EXT-XXX_platform_summary.pdf`.
2. Submit a Pull Request referencing your Issue number.

---

## 3. Mandatory Privacy & PII Redaction Rules (Zero Tolerance)
To protect contributor privacy and comply with **GDPR, CCPA, and GitHub Terms of Service**, all submissions **MUST** adhere to the following rules before upload:

* **REDACT Personal Identifiers:** Permanently black out home addresses, phone numbers, personal IP addresses, and full legal names (unless already published on a public news/review outlet).
* **REDACT Financial & Auth Credentials:** Never upload full credit/debit card numbers, bank account numbers, API keys, or active session cookies.
* **NO Support Staff Doxxing:** Mask the personal names of individual customer support employees (retain only job titles or automated AI bot names such as `"Sam"`).
* **Factual & Objective Tone:** Submit verifiable facts, timestamps (UTC), and official records without abusive language.

---

## 4. Verification & Indexing Process
Every submitted case is reviewed for factual consistency, archived via tamper-evident web snapshots (`Wayback Machine` / `archive.today`), hashed (`SHA-256`), and indexed into [`EVIDENCE_REGISTRY.md`](./EVIDENCE_REGISTRY.md).
