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

## Try the Synthetic Sample First

Before loading production policies, try the built-in synthetic SIG Lite / CAIQ `.xlsx` sample (or download [`vouchlatch-sample-sig-lite.xlsx`](https://vouchlatch.cairnkithq.com/samples/vouchlatch-sample-sig-lite.xlsx)) in the Web Workbench to verify two core behaviors end to end:

1. **Non-destructive `.xlsx` export** — confirms Excel formulas (`COUNTA`, `COUNTIF`, etc.), data validation dropdowns, column widths, merged headers, and styles remain intact after round-tripping.
2. **Explicit `NEEDS_HUMAN_REVIEW` holdback** — confirms unsupported compliance claims absent from your Policy Vault are halted rather than fabricated.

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

## Data Handling & Data Paths

VouchLatch uses three distinct data paths depending on which surface and feature you use:

1. **Chrome Extension (Browser-Local Storage):** The MV3 Side Panel extension stores your Policy Vault and questionnaire state locally in your browser.
2. **Web Workbench (Cloudflare D1 Persistence):** The hosted web workbench persists workspace sessions in Cloudflare D1 so you can review, edit, and resume questionnaire sessions.
3. **Optional AI Answer Drafting (Gemini API):** When you trigger optional AI drafting, VouchLatch sends the questionnaire question text and matched Policy Vault excerpts to the Gemini API (when no keyword match is found, the Chrome extension falls back to the first six vault sections and the web workbench falls back to the first vault sections as context). On the web workbench, a bring-your-own (BYO) API key is forwarded per request in HTTP headers only and is never stored server-side; in the Chrome extension, your BYO key is saved in local browser storage.

---

## Scope & Limitations

- **Evidence-bound drafting only:** VouchLatch drafts responses strictly from excerpts present in your Verified Policy Vault and marks unsupported items as `NEEDS_HUMAN_REVIEW`. It cannot invent missing security controls or attest to certifications not backed by your documents.
- **Spreadsheet verification:** Complex custom workbooks with macros (`.xlsm`) or locked sheets may require manual review; validate formula and data-validation preservation on the synthetic sample and on a copy of your target RFP before submission.
- **Not legal or compliance certification:** VouchLatch is not legal or compliance advice and does not certify SOC 2, ISO/IEC 27001, GDPR, HIPAA, or other regulatory compliance. You remain responsible for reviewing and approving every answer before submission.

---

## Support

- **Support Contact:** `support@cairnkithq.com`
- **Documentation & Troubleshooting:** https://vouchlatch.cairnkithq.com/support

## License

The companion templates and documentation in this repository are released under the [MIT License](LICENSE).
