
Enterprise Risk & Governance Audit: Cursor / Grok Build (Anysphere / SpaceXSI)


1. Executive Summary

This repository serves as an independent, evidence-backed technical and financial risk assessment of Cursor (rebranded as Grok Build on November 30, 2026, following acquisition by SpaceX/SpaceXSI and integration into The X Subscription ecosystem).
Intended for Enterprise Procurement Teams, Chief Information Security Officers (CISOs), Legal Counsel, and Regulatory Watchdogs, this audit documents systemic governance failures across three critical pillars:
1. Data Privacy & Intellectual Property Exposure (Unencrypted public DNS exposure, silent full-repository uploads, and forced privacy setting resets).
2. Uncontrolled Billing & Financial Anomalies (Sub-second anomalous token drains, unauthorized auto-upgrades, ghost charges, and automated refund denials).
3. Operational Continuity & Vendor Lock-in (Irreversible account unification tying mission-critical IDE access to social media account standing).

2. Enterprise Risk Matrix


Risk Domain	Severity	Documented Failure Modes	Primary Evidence IDs
Data Security & Privacy	CRITICAL	35,000+ live apps leaked via .grok.me passive DNS; remote-toggleable GCS codebase upload (gcs.rs); forced opt-in to model training.	SEC-001, SEC-002, SEC-003, SEC-004
Financial & Billing Controls	CRITICAL	Sub-second account drain spikes; unauthorized $200 Ultra plan upgrades; duplicate charges post-unification; AI-generated refund denials.	CASE-001, FIN-001, FIN-002, FIN-003, FIN-004, FIN-005
Business Continuity	HIGH	Social media suspension purging IDE access; hard-deleted local files without revert; cloud project lock-in and lost history.	OPS-001, OPS-002, OPS-003, OPS-004, OPS-005


3. Primary Case Study (CASE-001): Sub-Second Account Breach & Billing Governance Breakdown

• Incident Classification: Critical Security Breach & Uncontrolled Financial Drain
• Timeline: Ongoing since October 25, 2026
• Summary of Events:
	• Unauthorized Session & Sub-Second Spike: Following unauthorized desktop session persistence, the compromised account experienced a massive, anomalous usage spike executed within a single second, bypassing any rate-limiting or anomaly-detection circuit breakers.
	• Non-Consensual Subscription Escalation: Despite explicit cancellation of automatic renewal, the billing engine executed an unauthorized renewal and upgrade to the $200/month Ultra tier, followed by repeated automated charge attempts (including attempted demands for post-breach consumption).
	• Catastrophic Asset Loss: To mitigate ongoing intellectual property exposure caused by the persistent breach, the affected founder was forced to permanently purge a production-ready software project (BlackDark), resulting in direct development and operational losses exceeding $108,000 (including over $27,000 in direct platform spend).
	• Support & Escalation Deadlock: All formal dispute notices submitted since October 25 received exclusively rigid, automated boilerplate responses with zero human accountability or forensic log disclosure. Formal regulatory complaints have been filed with the California Attorney General and the BBB Scam Tracker.

4. Repository Structure

• README.md — Executive Risk Brief, Risk Matrix, and Primary Case Study (CASE-001).
• EVIDENCE_REGISTRY.md — Master catalog of verified external incidents, security advisories, and user reports across media, developer forums, X, and Reddit.
• VERIFICATION_METHODOLOGY.md — Standards for immutable link archiving and cryptographic integrity verification (SHA-256).

5. Procurement & Security Recommendations

Prior to approving or renewing any enterprise or team seats for Cursor / Grok Build, compliance teams should mandate:
1. Written cryptographic proof of deletion for any historical codebase uploads (gcs.rs pipeline).
2. Hard server-side spend caps ($0 overage tolerance) enforced prior to token execution rather than post-facto billing.
3. Decoupled authentication (SAML SSO / SCIM) independent of personal or corporate social media accounts (X).
4. Contractual SLA guarantees providing direct human escalation for security incidents and billing disputes within 24 hours.
