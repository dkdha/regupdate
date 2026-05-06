# Japan — Regulatory Profile

## Regulatory Bodies

| Body | Acronym | URL | Role |
|------|---------|-----|------|
| Financial Services Agency | FSA | https://www.fsa.go.jp | Primary financial services regulator; crypto asset exchange service providers, security tokens |
| Japan Virtual and Crypto Assets Exchange Association | JVCEA | https://jvcea.or.jp | Self-regulatory organisation (SRO) for registered crypto exchanges; delegated authority from FSA |
| Japan Security Token Offering Association | JSTOA | https://jstoa.or.jp | SRO for security token issuers and dealers |
| National Tax Agency | NTA | https://www.nta.go.jp | Tax authority; crypto tax guidance |
| Financial Intelligence Centre (JAFIC) | JAFIC | https://www.npa.go.jp/bureau/security/jafic | Receives STRs; AML intelligence |

**Primary regulator**: FSA
**AML supervisor**: FSA (for registered entities); JAFIC for STRs

---

## In-Force Framework

- **Payment Services Act (PSA) 2009, as amended 2020** — crypto assets (暗号資産, "kigou shisan") are "Crypto Assets" under PSA; exchange service providers must register with FSA; includes custody, transfer, exchange
- **Financial Instruments and Exchange Act (FIEA) 2006** — "electronically recorded transferable rights" = security tokens; Type I Financial Instruments Business registration required
- **Act on Prevention of Transfer of Criminal Proceeds (APTCP)** — AML/CFT for registered crypto exchange service providers; travel rule compliance
- **JVCEA Self-Regulatory Rules** — operational requirements for member exchanges; listing standards; customer protection rules
- **FSA Guidelines for Crypto Asset Exchange Service Providers** — detailed operational guidance
- **PSA Amendment 2022** — added "electronic payment instruments" category covering fiat-backed stablecoins; bank/trust company issuance only

---

## Pending

| Instrument | Status | Expected |
|---|---|---|
| Web3 / DAO regulatory framework | FSA study group; consultation | 2025/2026 |
| DeFi regulation | FSA discussion paper | TBD |
| FSA crypto asset investment fund rules | Under review | 2025 |

---

## Licence Catalogue

### Payment Services Act — Crypto Asset Exchange Service Provider

| Registration | Activities Covered | Relevant Business Types | Fee (JPY) | Structure | Timeline |
|-------------|-------------------|------------------------|-----------|-----------|----------|
| Crypto Asset Exchange Service Provider (CAESP) registration | Buying/selling crypto assets; exchanging one crypto for another; managing crypto on behalf of customers (custody); intermediating crypto transactions | CEX, OTC desk, crypto custody providers, wallet service providers handling customer assets | No fee (registration) | Japanese legal entity (KK, GK, etc.) | 6–12 months |

*JVCEA membership required after registration.*

### Payment Services Act — Electronic Payment Instruments Service Provider

| Registration | Activities Covered | Relevant Business Types | Notes |
|-------------|-------------------|------------------------|-------|
| Electronic Payment Instruments Service Provider | Issuing, selling, or managing electronic payment instruments (fiat-backed stablecoins) | Stablecoin issuers, distributors | Issuance only by banks or trust companies; others can register as "Electronic Payment Instruments Service Provider" for distribution |

**Stablecoin issuance**: Only banks, trust companies, and licensed money transfer service providers may issue fiat-backed stablecoins in Japan (PSA Amendment 2022).

### FIEA — Security Token Registration

| Registration | Activities Covered | Relevant Business Types | Notes |
|-------------|--------------------|------------------------|-------|
| Type I Financial Instruments Business | Dealing in electronically recorded transferable rights (security tokens); operating electronic trading platforms for security tokens | Security token issuers, dealers, exchanges | Must join JSTOA; full FIEA compliance |
| Type II Financial Instruments Business | Managing and operating investment trusts including tokenised funds | Tokenised fund operators | Lighter registration than Type I |
| Investment Advisory and Agency Business | Advising on security tokens | Crypto investment advisers offering STOs |  |

---

## Capital Requirements

| Entity | Requirement |
|---|---|
| CAESP (crypto exchange) | JPY 10,000,000 minimum capital; must maintain net capital ≥ JPY 5,000,000 |
| Electronic Payment Instruments Service Provider | JPY 10,000,000 minimum; trust company: standard trust capital |
| Type I FIBD (security tokens) | JPY 50,000,000 minimum (dealing); JPY 30,000,000 (broker) |
| Type II FIBD (tokenised funds) | JPY 10,000,000 minimum |

**Customer asset protection:**
- CAESP must hold customer crypto assets in cold wallets (>95% required in cold storage)
- Fiat funds from customers held in trust account with trust company (segregated from firm assets)
- Net capital ratio maintained at all times (capital > required minimum)

---

## Reporting and Audit Requirements

| Requirement | Frequency | Regulator | Notes |
|---|---|---|---|
| Business report (事業報告書) | Annual | FSA / local financial bureau | Audited financials; customer asset statement |
| Customer asset reconciliation report | Annual (audited) | FSA | Crypto and fiat customer assets; independent auditor verification |
| Suspicious Transaction Report (STR) | Trigger | JAFIC | Within reasonable time after suspicion forms |
| Large transaction report | Trigger ≥ JPY 2,000,000 equivalent | JAFIC | APTCP requirement |
| Travel rule records | Per transaction | Available on FSA request | 7-year retention |
| System failure report | Trigger | FSA | Within 24 hours of major system failure |
| Annual external audit | Annual | FSA | All registered CAESPs |
| JVCEA compliance report | Annual | JVCEA | Self-regulatory compliance |

---

## AML/KYC Rules

- **Travel rule**: In force. Threshold: JPY 100,000 (approximately USD 700). Originator and beneficiary information required. JVCEA technical standards specify Sygna Bridge or equivalent protocol.
- **CDD**: Required for all customers. My Number (national ID) or equivalent for individual customers; full corporate KYC for legal entities.
- **EDD**: For PEPs, high-risk jurisdictions, transactions above JPY 2,000,000.
- **Sanctions screening**: Japanese Ministry of Finance sanction list; UN Security Council lists; OFAC for USD transactions.
- **Unhosted wallets**: FSA 2023 guidance: CAESPs must identify counterparty for transfers to unhosted wallets above JPY 100,000. Enhanced monitoring required.
- **STR deadline**: Promptly upon forming suspicion; JAFIC guidance suggests within 2 weeks.
- **Record retention**: 7 years.
- **Beneficial ownership**: Must verify UBO for legal entity customers.

---

## Seed Search Queries

| Dimension | Queries |
|---|---|
| Licensing | `FSA Japan crypto asset exchange service provider registration PSA 2024`, `JVCEA CAESP membership requirements Japan`, `Japan stablecoin electronic payment instruments PSA amendment 2022` |
| Reporting | `Japan CAESP annual business report FSA crypto assets`, `JAFIC suspicious transaction report crypto Japan`, `FSA crypto system failure report requirement` |
| Taxation | `NTA Japan cryptocurrency tax income 2024`, `Japan crypto asset tax comprehensive income rate`, `Japan DeFi yield staking tax treatment NTA` |
| Asset classification | `FSA Japan crypto asset security token classification PSA FIEA`, `Japan electronically recorded transferable rights FIEA security token`, `Japan stablecoin electronic payment instrument classification 2022` |
| Capital | `CAESP minimum capital JPY Japan 10 million`, `Japan Type I financial instruments business capital requirement`, `Japan crypto cold storage 95% requirement` |
| AML/KYC | `Japan travel rule CAESP JPY 100000 threshold APTCP`, `FSA unhosted wallet rules Japan crypto`, `Japan CAESP AML KYC JAFIC requirements` |
| Stakeholders | `FSA enforcement crypto Japan penalties registration revocation`, `JVCEA self-regulatory enforcement Japan crypto exchange`, `Japan crypto prosecution financial crime` |
