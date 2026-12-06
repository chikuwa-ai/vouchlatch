# VouchLatch — Citation-Locked Security Questionnaire Templates & Verification Guide

[![Web Workbench](https://img.shields.io/badge/Web_Workbench-vouchlatch.cairnkithq.com-161615)](https://vouchlatch.cairnkithq.com/)
[![Chrome Web Store](https://img.shields.io/badge/Chrome_Web_Store-Live_MV3_Extension-D94E28)](https://chromewebstore.google.com/detail/pfaacdohimllainmcikgnkflcieeemdn)
[![42 Security Controls](https://img.shields.io/badge/Controls_Library-42_Controls-246A4E)](https://vouchlatch.cairnkithq.com/controls)

**VouchLatch** (by [CairnKit](https://cairnkithq.com/)) helps B2B SaaS security, engineering, and sales-engineering teams draft citation-locked responses for **SIG Lite**, **CSA CAIQ v4.0.3**, **HECVAT**, **SOC 2**, **ISO/IEC 27001**, **GDPR**, **HIPAA**, and custom enterprise Excel RFPs strictly from their own **Verified Policy Vault**.

This public companion repository contains sanitized starter templates and our auditor verification checklist—no proprietary application source code, credentials, or internal data are hosted here.

---

## Live Links & Resources

- **Web Workbench (No Signup Required for Free 25 Questions):** https://vouchlatch.cairnkithq.com/
- **Chrome Web Store Extension (Side Panel Portal Autofill):** https://chromewebstore.google.com/detail/pfaacdohimllainmcikgnkflcieeemdn
- **42 Enterprise Security Controls Library:** https://vouchlatch.cairnkithq.com/controls
- **CSA CAIQ v4.0.3 Autofill Playbook:** https://vouchlatch.cairnkithq.com/caiq-v4-autofill
- **SIG Lite & SIG Core Autofill Playbook:** https://vouchlatch.cairnkithq.com/sig-lite-autofill
- **SOC 2 Security Questionnaire Playbook:** https://vouchlatch.cairnkithq.com/soc-2-security-questionnaire
- **Vanta, Drata & Secureframe Portal Autofill:** https://vouchlatch.cairnkithq.com/vanta-trust-portal-autofill
- **Sample Answered SIG-Lite `.xlsx` (Downloadable):** https://vouchlatch.cairnkithq.com/samples/vouchlatch-sample-sig-lite.xlsx

---

## Citation-Locked Workflow

1. **Populate Your Verified Policy Vault Once** — Upload Markdown, TXT, JSON, or extracted PDF policies. Each section is fingerprinted with deterministic SHA-256 chunk IDs.
2. **Import Spreadsheets or Open a Vendor Trust Portal** — Upload `.xlsx` or `.csv` workbooks into the [Web Workbench](https://vouchlatch.cairnkithq.com/#workbench) or scan an active Vanta, Drata, Secureframe, OneTrust, or Whistic tab on demand using the [Chrome Side Panel extension](https://chromewebstore.google.com/detail/pfaacdohimllainmcikgnkflcieeemdn).
3. **Deterministic Substring Verification & Refusal Guard** — Every drafted answer must bind to an exact `doc_id`, section heading, and verbatim quote from your Policy Vault. Unsupported compliance assertions (such as SOC 2 Type II, ISO/IEC 27001, FedRAMP, or physical biometric controls absent from your Vault) are automatically halted as `NEEDS_HUMAN_REVIEW`.
4. **Human Review & Formula-Safe Export** — Edit and approve rows, then export format-preserving `.xlsx` (keeping `COUNTA` / `COUNTIF` formulas, column widths, merged headers, and styles intact) or CWE-1236 formula-neutralized `.csv`.

---

## Included Companion Templates

- [`templates/sample-caiq-sig-lite-questionnaire.csv`](templates/sample-caiq-sig-lite-questionnaire.csv) — 20 realistic, sanitized CSA CAIQ v4 / SIG Lite vendor security questions ready to import into the VouchLatch Web Workbench.
- [`templates/citation-verification-checklist.md`](templates/citation-verification-checklist.md) — Practical auditor evidence-mapping and `NEEDS_HUMAN_REVIEW` resolution checklist covering cryptography, IAM, SOC 2/ISO assurance, AppSec, BCP/DR, GDPR, and AI governance.

---

## Pricing & Official Merchant of Record

| Tier | Price | Entitlements |
| :--- | :--- | :--- |
| **Free** | `$0` forever | Up to 25 drafted questions, 1 questionnaire pack, 1 seat, verbatim citation verification, `.xlsx` / `.csv` export |
| **Starter 3-Pack** | `$49` one-time | 3 questionnaire packs (up to 300 questions/pack, 900 total), 1 seat, no auto-renewal |
| **Pro Annual** | `$149 / year` | Unlimited questions & packs, Chrome Side Panel 1-click portal autofill, up to 5 seats |

Secure checkout & 14-day money-back guarantee handled by Freemius, Inc. (Official Merchant of Record). CairnKit never sees or stores your payment card details.

---

## Support & Non-Certification Disclaimer

- **Support Contact:** `support@cairnkithq.com`
- **Documentation & Troubleshooting:** https://vouchlatch.cairnkithq.com/support

> **Disclaimer:** VouchLatch organizes your uploaded security documentation to draft questionnaire responses. It is not legal or compliance advice and does not certify SOC 2, ISO 27001, or regulatory compliance. You remain responsible for reviewing and approving every answer before submission.

## License

The companion templates and documentation in this repository are released under the [MIT License](LICENSE).
