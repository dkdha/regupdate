# Singapore — Regulatory Profile

## Regulatory Bodies

| Body | Acronym | URL | Role |
|------|---------|-----|------|
| Monetary Authority of Singapore | MAS | https://www.mas.gov.sg | Integrated financial regulator; primary regulator for all financial services including crypto/VAs |
| Inland Revenue Authority of Singapore | IRAS | https://www.iras.gov.sg | Tax authority; crypto tax guidance |
| Singapore Police Force (Commercial Affairs Department) | SPF/CAD | https://www.police.gov.sg/about-us/organisational-structure/spf-departments/commercial-affairs-department | Financial crime investigation; AML enforcement |

**Primary regulator**: MAS
**AML supervisor**: MAS (for licensed entities)

---

## In-Force Framework

- **Payment Services Act 2019 (PSA)** — primary legislation for digital payment token (DPT) services and e-money services; as amended by Payment Services (Amendment) Act 2021
- **Securities and Futures Act (SFA) 2001** — applies to capital markets products (CMPs), including security tokens and tokenised securities
- **Financial Advisers Act (FAA)** — licensing for financial advisers dealing in crypto CMPs
- **MAS Notice PSN01 / PSN02** — AML/CFT requirements for MAS-licensed payment service providers (DPT services)
- **MAS Guidelines on Provision of Digital Payment Token Services (DPTSG)** — consumer protection, risk disclosures
- **MAS Stablecoin Regulatory Framework (2023)** — single-currency stablecoin (SCS) rules; in force from 2024
- **MAS Notice on Prevention of Money Laundering — Digital Payment Token Services (MAS Notice PSN01)** — comprehensive AML/CFT for DPT licensees
- **MAS-TRM Guidelines** — technology risk management requirements; applies to all MAS-regulated entities

---

## Pending

| Instrument | Status | Expected |
|---|---|---|
| MAS Digital Asset Taxonomy (expanded) | Consultation ongoing | 2025 |
| Project Guardian expanded framework | Industry pilots | Ongoing |
| DPT custody rules (enhanced) | Post-FTX enhanced consultation | 2025 |
| Travel rule full enforcement | Transitional period ended | In force 2024 |

---

## Licence Catalogue

### Payment Services Act — Digital Payment Token (DPT) Licences

| Licence | Activities Covered | Relevant Business Types | Fee (SGD) | Structure | Timeline |
|---------|-------------------|------------------------|-----------|-----------|----------|
| Standard Payment Institution (SPI) — DPT | DPT exchange (up to SGD 3M monthly transactions), DPT transfer, DPT custody | Small exchanges, DPT payment processors | 1,000 application fee | Singapore-incorporated entity | 6–12 months |
| Major Payment Institution (MPI) — DPT | DPT exchange (>SGD 3M monthly), DPT transfer, DPT custody | Large exchanges (Coinbase, Gemini, OKX SG), crypto banks | 1,000 application fee | Singapore-incorporated entity | 12–18 months |
| Money-Changing Licence | Crypto/fiat exchange at physical locations | Crypto ATM operators | 300 | Sole proprietor or company | 3–6 months |

**Key DPT activities covered under PSA:**
1. Buying and selling DPTs (exchange)
2. Providing a platform to facilitate exchange of DPTs (matching platform)
3. DPT transfer services
4. DPT custody services (added 2022 amendment — safeguarding client DPTs)

**Consumer protection rules (MPI-DPT, from 2024):**
- Prohibition on lending/staking client assets without consent
- Must hold client assets with licensed custodian or MAS-approved arrangement
- Daily reconciliation of client assets
- Business continuity and wind-down plans

### Securities and Futures Act — Capital Markets Products (Security Tokens)

| Licence | Activities | Notes |
|---------|-----------|-------|
| Capital Markets Services (CMS) Licence — dealing | Dealing in security tokens | Broker-dealers for tokenised securities |
| CMS Licence — fund management | Managing portfolios including security tokens | Fund managers, robo-advisers |
| CMS Licence — REIT management | Managing tokenised REITs | REIT managers |
| Recognised Market Operator (RMO) / Approved Exchange | Operating a tokenised securities exchange | ATS/venue operators |

---

## Capital Requirements

| Licence | Minimum Capital |
|---------|----------------|
| SPI (DPT) | SGD 100,000 |
| MPI (DPT) | SGD 250,000 |
| CMS Licence — dealing | SGD 1,000,000 (or 10× monthly expenses, whichever is higher) |
| CMS Licence — fund management | SGD 250,000 (base); up to SGD 1,000,000 for larger managers |
| DPT custodian (MPI) | SGD 250,000 + segregation of client assets in independent custody |

**Stablecoin (SCS) issuer capital:**
- Minimum base capital: SGD 1,000,000
- Reserve: 1:1 in cash or cash-equivalent assets denominated in pegged currency
- Reserve held with MAS-approved custodian or bank
- Redemption at par within 5 business days

---

## Reporting and Audit Requirements

| Requirement | Frequency | Regulator | Notes |
|---|---|---|---|
| MAS financial return (payment) | Annual | MAS | Audited financials |
| Client asset reconciliation | Daily | Internal; MAS on request | Segregated client account reconciliation |
| STR (Suspicious Transaction Report) | Trigger | SPF/CAD via STRO | Within 5 business days of suspicion |
| Cash Transaction Report (CTR) | Trigger ≥ SGD 20,000 | STRO | Within 15 business days |
| Travel rule data records | Per transaction | Available on MAS request | 5-year retention |
| MAS technology incident report | Trigger | MAS (ACES portal) | Initial notification within 1 hour; full report within 14 days |
| Stablecoin reserve attestation | Monthly | MAS | Independent auditor |
| Stablecoin disclosure | Monthly (public) | Published by issuer | Reserve composition, outstanding amount |
| Annual external audit | Annual | MAS | All licensed DPT service providers |

---

## AML/KYC Rules

- **Travel rule**: In force from November 2022 (transitional). Threshold: SGD 1,500 (approximately USD 1,100). CASPs must transmit originator and beneficiary information.
- **VASP registration/licensing**: Yes — DPT service providers must be licensed under PSA. No separate VASP registration; PSA licence = AML compliance framework.
- **CDD**: Required for all customers; identity verification (NRIC/passport), business purpose, source of funds for higher-risk transactions.
- **EDD**: For PEPs, high-risk jurisdictions, transactions above SGD 20,000.
- **Sanctions screening**: MAS Terrorist Financing Sanctions (TFSF); UN Security Council lists; OFAC for USD-related transactions.
- **Unhosted wallets**: MAS Notice PSN01 Amendment 2022 — enhanced due diligence for transfers to/from unhosted wallets > SGD 1,500.
- **SAR/STR**: Suspicion-based; no threshold; submit to Suspicious Transaction Reporting Office (STRO).
- **Record retention**: 5 years.
- **Beneficial ownership**: 25% threshold; verify UBOs for all legal entity customers.

---

## Project Guardian (Tokenisation Sandbox)

MAS-led industry initiative testing tokenisation of financial assets:
- Tokenised bonds (Project Guardian Phase 1 — DBS/JP Morgan/Marketnode)
- Tokenised funds (Franklin Templeton, Schroders)
- Tokenised foreign exchange (Standard Chartered, DBS, BNY Mellon)
- Infrastructure: open and interoperable networks; regulatory sandbox for settlement finality

MAS has confirmed intent to extend existing regulatory frameworks (SFA, PSA) to tokenised assets — no separate legislation proposed for tokenised securities.

---

## Seed Search Queries

| Dimension | Queries |
|---|---|
| Licensing | `MAS Payment Services Act DPT licence categories requirements 2024`, `Singapore crypto exchange MPI SPI licence application`, `MAS Major Payment Institution digital payment token` |
| Reporting | `MAS DPT service provider reporting requirements financial return`, `Singapore STR suspicious transaction crypto threshold`, `MAS technology risk incident report 1 hour` |
| Taxation | `IRAS Singapore cryptocurrency tax capital gains DPT 2024`, `Singapore crypto income tax property GST`, `IRAS digital payment token tax guidance` |
| Asset classification | `MAS digital payment token capital markets product classification`, `Singapore security token SFA CMS licence`, `MAS stablecoin SCS regulatory framework classification` |
| Capital | `MAS MPI SPI minimum capital DPT SGD 250000`, `Singapore stablecoin issuer reserve capital requirements`, `MAS DPT custody capital segregation` |
| AML/KYC | `MAS PSN01 travel rule DPT SGD 1500 threshold`, `Singapore VASP AML KYC requirements unhosted wallet`, `MAS sanctions screening DPT service provider` |
| Stakeholders | `MAS enforcement DPT licence revocation penalties`, `Singapore crypto enforcement SPF CAD prosecution`, `MAS supervisory expectations digital payment token` |
