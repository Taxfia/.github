# TaxFia (טקספיה)

**AI-native bookkeeping and tax compliance software for Israeli self-employed businesses (*Osek Patur* & *Osek Murshe*).**

TaxFia is a B2B SaaS platform that automates expense bookkeeping, receipt validation, and regulatory tax reporting for Israeli sole proprietors and small businesses.

## What We Build

- **Automated Receipt Parsing & Deterministic Validation:** Combines document OCR with strict arithmetic, VAT-window, and 9-digit Israeli tax-ID checksum verification (`Decimal`-exact, zero floating-point rounding).
- **Multi-Stage Classification & Statutory Grounding:** Pairs PII-minimized AI classification with hybrid legal retrieval over Israeli tax statutes, returning concrete section citations and human-confirmed recommendations.
- **Audit-Ready Tax Exports & Reporting Architecture:** Designed around Israeli bookkeeping standards (`BKMVDATA`, Form `874`, and annual Form `1301` data preparation) and Israel Tax Authority (ITA / Sha'am) allocation-number APIs (`מספר הקצאה`).
- **Security & Privacy First:** Built with strict tenant isolation, hardware-backed MFA (`aal2`), regional encryption/audit logging, and zero-training commercial AI endpoints.

## Links & Contact

- **Website:** https://taxfia.com
- **General & Privacy Contact:** contact@taxfia.com

---

*TaxFia is independent bookkeeping and tax-compliance software. It is not affiliated with, endorsed by, or acting on behalf of the Israel Tax Authority (ITA / Sha'am), and does not replace a licensed CPA or tax advisor.*
