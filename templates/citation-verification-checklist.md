# Citation-Locked Security Questionnaire Verification Checklist

This checklist outlines how to prepare your **Verified Policy Vault** and resolve `NEEDS_HUMAN_REVIEW` flags before returning a completed **SIG Lite**, **CSA CAIQ v4.0.3**, **HECVAT**, **SOC 2**, **ISO/IEC 27001**, **GDPR**, or **HIPAA** questionnaire.

Full control-by-control reference (42 controls): https://vouchlatch.cairnkithq.com/controls

---

## 1. Minimum Policy Vault Document Pack

Before running autofill in the [VouchLatch Web Workbench](https://vouchlatch.cairnkithq.com/#workbench) or [Chrome Side Panel Extension](https://chromewebstore.google.com/detail/pfaacdohimllainmcikgnkflcieeemdn), assemble plain-text (`.md`, `.txt`, `.json`, or extracted `.pdf`) excerpts of these core documents with clear section headings (`## Section Name`):

1. **Information Security Policy** — Encryption at rest (AES-256), encryption in transit (TLS 1.2/1.3), KMS key rotation, WAF/DDoS, and multi-tenant isolation.
2. **Identity & Access Management (IAM) Standard** — Workforce vs. customer SSO (SAML 2.0 / OIDC), phishing-resistant MFA, RBAC, quarterly access reviews, and termination revocation SLAs.
3. **Secure SDLC & Change Management Policy** — Peer code review, branch protection, SAST/SCA/secret scanning, CVSS remediation SLAs, and environment segregation.
4. **Incident Response Plan (IRP) & BCP/DR Summary** — Breach notification SLA (for confirmed incidents), annual tabletop testing cadence, backup encryption, and tested RTO/RPO targets.
5. **Privacy Policy, DPA & Sub-Processor Register** — 2021 EU SCCs / Transfer Impact Assessment safeguards, post-termination data deletion SLA, sub-processor advance notice window, and AI/LLM zero-training terms.
6. **Assurance & Shared Responsibility Statement** — Exact SOC 2 Type II / ISO 27001 status (active dates or current readiness stage), annual pen-test attestation process, cloud provider physical security inheritance (SSRM), and Certificate of Insurance (COI) summary.

---

## 2. How to Resolve `NEEDS_HUMAN_REVIEW` Flags

VouchLatch intentionally halts a row as `NEEDS_HUMAN_REVIEW` whenever deterministic verification detects missing or contradictory Vault proof. Review flagged rows using this four-step triage:

| Flag Reason | Root Cause | Correct Resolution |
| :--- | :--- | :--- |
| **Ungrounded Certification Claim** | Question asks about SOC 2 Type II, ISO 27001, HIPAA, or FedRAMP not confirmed as active in your Vault. | State exact current status honestly (e.g., observation period, readiness roadmap, or N/A) and never claim unverified certification. |
| **Missing Numeric SLA or Metric** | Question asks for exact RTO/RPO hours, CVSS patch days, log retention days, or cyber insurance limits absent from your Vault. | Add the verified policy figure to your Policy Vault or confirm manually with your security/finance owner before exporting. |
| **Shared Responsibility Boundary (SSRM)** | Question asks about physical data center biometrics, CCTV, or drive shredding for a cloud-only SaaS product. | Clarify that production runs on managed cloud infrastructure and cite your cloud provider's audited physical controls rather than claiming on-premise server rooms. |
| **Product Scope Mismatch** | Question asks about SCIM 2.0, BYOK/CMEK, or on-premise air-gapped hosting that is not supported. | Answer accurately ("No" or "Not applicable to cloud SaaS architecture") with a brief compensating control explanation if relevant. |

---

## 3. Pre-Submission Quality & Safety Check

- [ ] Every `ANSWERED` row cites a valid `doc_id`, section heading, and verbatim quote matching your current approved policy edition.
- [ ] Zero `NEEDS_HUMAN_REVIEW` rows remain unreviewed prior to buyer submission.
- [ ] Exported `.xlsx` retains buyer summary formulas (`COUNTA`, `COUNTIF`), merged headers, and worksheet names.
- [ ] Exported `.csv` files are neutralized against spreadsheet formula injection (CWE-1236).
- [ ] No API keys, credentials, customer PII, or internal staging URLs appear in exported cells.
- [ ] A qualified security, engineering, or legal owner has signed off on all final answers.

---

> **Disclaimer:** VouchLatch organizes your uploaded security documentation to draft questionnaire responses. It is not legal or compliance advice and does not certify SOC 2, ISO 27001, or regulatory compliance. You remain responsible for reviewing and approving every answer before submission.
