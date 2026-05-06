# United States — Regulatory Profile

## Regulatory Bodies

| Body | Acronym | URL | Role |
|------|---------|-----|------|
| Securities and Exchange Commission | SEC | https://www.sec.gov | Primary securities regulator; jurisdiction over crypto assets that are securities |
| Commodity Futures Trading Commission | CFTC | https://www.cftc.gov | Commodity derivatives and spot crypto (BTC, ETH) oversight; anti-fraud jurisdiction |
| Financial Crimes Enforcement Network | FinCEN | https://www.fincen.gov | AML/CFT — BSA compliance, VASP registration (MSB), travel rule, SAR oversight |
| Office of Foreign Assets Control | OFAC | https://ofac.treasury.gov | Sanctions enforcement; SDN list; crypto-specific enforcement |
| Office of the Comptroller of the Currency | OCC | https://www.occ.gov | National bank charters; crypto custody guidance for national banks |
| Federal Reserve | Fed | https://www.federalreserve.gov | Systemically important payment systems; CBDC research; Fed master accounts for crypto firms |
| Federal Deposit Insurance Corporation | FDIC | https://www.fdic.gov | State bank regulation; crypto activity guidance for insured banks |
| Consumer Financial Protection Bureau | CFPB | https://www.cfpb.gov | Consumer protection for digital payment products |
| Financial Stability Oversight Council | FSOC | https://home.treasury.gov/policy-issues/financial-markets-financial-institutions-and-fiscal-service/fsoc | Systemic risk oversight; stablecoin/DeFi reports |
| State regulators (e.g., NYDFS) | NYDFS | https://www.dfs.ny.gov | State-level BitLicense; New York virtual currency regulation |
| Department of Justice | DOJ | https://www.justice.gov/criminal/criminal-ccips | Criminal enforcement; crypto fraud, money laundering prosecutions |

**Primary regulators**: SEC (securities tokens), CFTC (commodity tokens/futures), FinCEN (AML/MSB)
**AML supervisor**: FinCEN (primary), state regulators (MSB licensing)

---

## In-Force Framework

- **Securities Act 1933** + **Exchange Act 1934** — securities registration and broker-dealer rules; apply to crypto assets meeting Howey test
- **Commodity Exchange Act (CEA)** — CFTC jurisdiction over crypto derivatives and spot commodities (BTC, ETH)
- **Bank Secrecy Act (BSA) / Anti-Money Laundering Act 2020** — AML/CFT obligations; crypto exchanges = Money Services Businesses (MSBs)
- **FinCEN 2013/2019 guidance on convertible virtual currency** — virtual currency exchangers and administrators = MSBs; travel rule applies
- **OFAC sanctions programs** — SDN list with crypto addresses; 50% rule applies to entities owned by SDN entities
- **IRS Notice 2014-21 + Revenue Ruling 2023-14** — crypto as property for federal tax; staking rewards = ordinary income
- **OCC Interpretive Letters (1170, 1172, 1174, 1179, 1183)** — national banks can provide crypto custody, stablecoin reserve, node services
- **SEC digital assets framework (2019, Hinman speech framework)** — investment contract analysis for digital assets
- **New York BitLicense** (NYDFS Part 200) — virtual currency business activity licence for NY-connected entities

---

## Pending Legislation

| Instrument | Status | Expected Impact |
|---|---|---|
| **GENIUS Act** (Guiding and Establishing National Innovation for US Stablecoins) | Passed Senate (2025); House consideration | Creates federal payment stablecoin regime; approved issuers only (banks, insured depositories, state-licensed non-banks); 1:1 reserve; Fed oversight for large issuers |
| **CLARITY Act** (Digital Asset Market Structure and Investor Protection Act) | Under consideration | Clarifies SEC vs CFTC jurisdiction; defines "digital commodity" vs "digital security"; maturity threshold for networks |
| **FIT21** (Financial Innovation and Technology for the 21st Century Act) | Passed House (2024); Senate consideration | Similar SEC/CFTC jurisdiction clarity; decentralisation test |
| **CBDC Anti-Surveillance State Act** | Under consideration | Would prohibit Fed from issuing retail CBDC |

---

## Licence Catalogue

### Federal — Money Services Business (FinCEN)

| Licence | Activities Covered | Relevant Business Types | Fee | Structure | Timeline |
|---------|-------------------|------------------------|-----|-----------|----------|
| MSB Registration (FinCEN) | Money transmission, currency exchange, crypto exchange, crypto ATM | All entities transmitting value in crypto; exchangers, administrators | No fee (registration only) | US-connected legal entity | 180 days from starting activity |

*Note: FinCEN registration is a federal AML registration, not a market conduct licence. State MTLs are separate.*

### State — Money Transmitter Licence (MTL)

| State | Relevant Regulator | Notes |
|-------|-------------------|-------|
| New York | NYDFS — BitLicense (Part 200) | Separate from MTL; comprehensive crypto-specific licence; annual renewal |
| All other states | State banking/financial regulators | MTL required in most states for money transmission including crypto |
| Multi-state | Conference of State Bank Supervisors (CSBS) | Nationwide Multistate Licensing System (NMLS); effort to harmonise |

### SEC — Securities Registration / Exemptions

| Category | Relevant Businesses | Key Conditions |
|---|---|---|
| Registered broker-dealer | Intermediaries dealing in security tokens | Must register; FINRA membership; AML programme |
| Alternative Trading System (ATS) | Platforms matching buyers/sellers of security tokens | Broker-dealer + Form ATS filing with SEC |
| Transfer agent | Tokenised securities record-keeping | Must register with SEC as transfer agent |
| Investment adviser | Managing crypto investment portfolios | RIA registration (SEC if >$110M AUM; state otherwise) |
| Regulation D (Reg D) | Private placement exemption for security tokens | Accredited investors only; no general solicitation (Rule 506(b)) or with solicitation (506(c)) |
| Regulation S | Offshore offering exemption | Sales outside US only; US persons restricted for holding period |
| Regulation A+ | Mini-IPO for token offerings | Up to $75M per 12 months; Tier 1 ($20M, state review) or Tier 2 ($75M, SEC review) |

### CFTC — Commodity Licences

| Category | Activities | Businesses |
|---|---|---|
| Registered Commodity Pool Operator (CPO) | Managing pooled investment vehicles trading crypto futures/derivatives | Crypto hedge funds, structured products |
| Registered Commodity Trading Adviser (CTA) | Advising on crypto futures/derivatives trades | Investment advisers with crypto derivatives exposure |
| Designated Contract Market (DCM) | Running regulated futures exchange | Regulated exchanges (CME, CBOE) — Bitcoin futures |
| Swap Execution Facility (SEF) | Swap trading platform | Derivatives platforms |

---

## Capital Requirements

| Entity Type | Requirement | Regulator |
|---|---|---|
| Broker-dealer (crypto securities) | Net capital rule — minimum $250,000; or 2% of aggregate debit items | SEC/FINRA |
| Investment adviser (RIA) | No minimum capital; must maintain surety bond in many states | SEC / state |
| MSB | No federal minimum capital; states vary (NY: $500K–$1M bond requirement) | FinCEN + state |
| GENIUS Act — non-bank stablecoin issuer | 1:1 reserve in approved assets; no fractional reserve permitted | Fed / OCC / state (under GENIUS Act) |
| GENIUS Act — bank stablecoin issuer | 1:1 reserve; subject to bank capital rules | OCC / Fed |

---

## Reporting and Audit Requirements

| Requirement | Frequency | Regulator | Deadline |
|---|---|---|---|
| Suspicious Activity Report (SAR) | Trigger | FinCEN | 30 calendar days from detection |
| Currency Transaction Report (CTR) | Trigger (≥ $10,000 in a day) | FinCEN | 15 calendar days |
| Form 8300 (cash transactions) | Trigger (≥ $10,000 cash received) | IRS/FinCEN | 15 days |
| OFAC compliance report | Annual / as required | OFAC | On request |
| SEC FOCUS Report | Monthly/quarterly | SEC/FINRA | Broker-dealers |
| SEC Form ADV | Annual | SEC | Investment advisers |
| CFTC Form CPO-PQR | Quarterly | CFTC | Commodity pool operators |
| IRS Form 1099-DA (Digital Asset) | Annual (effective 2025) | IRS | By January 31 |
| GENIUS Act reserve attestation | Monthly (proposed) | Fed / OCC | Stablecoin issuers |

---

## AML/KYC Rules

- **Travel rule**: FinCEN rule (31 CFR §103.33) — MSBs must transmit originator and beneficiary information for transfers ≥ $3,000. FATF-aligned at $1,000 for international transfers.
- **CDD Rule (2018)**: Must identify beneficial owners of legal entity customers; 25% threshold for ownership prong; control prong (1 person).
- **Enhanced due diligence (EDD)**: For PEPs, correspondent accounts, high-risk jurisdictions.
- **OFAC screening**: All US persons (and globally for USD transactions) must screen against SDN list, sectoral sanctions, and country-based programmes. Crypto-specific: OFAC has designated crypto addresses.
- **Unhosted wallets**: FinCEN 2020 proposed rule (not yet final): would require CDD for transfers ≥ $3,000 to/from unhosted wallets; FinCEN 2024 proposed rule updates pending.
- **SAR threshold**: $5,000 for broker-dealers; $2,000 for MSBs (FinCEN guidance).
- **Record retention**: 5 years for BSA records.
- **OFAC blocking**: If counterparty is SDN or blocked person, transaction must be blocked and reported to OFAC within 10 business days.

---

## Key Enforcement Actions (for context)

- **Binance** (2023): FinCEN/DOJ — $4.3B settlement; AML/BSA/OFAC violations
- **Coinbase** (2024): SEC — securities registration; CFTC
- **Ripple** (SEC v. Ripple, 2023): XRP = not a security when sold to retail on exchanges; = security in institutional sales
- **Kraken** (2023): SEC staking-as-a-service action; settled
- **Tornado Cash** (2022/2023): OFAC designated smart contract addresses; DOJ indictments

---

## Seed Search Queries

| Dimension | Queries |
|---|---|
| Licensing | `SEC virtual asset crypto licence registration broker-dealer ATS 2024 2025`, `FinCEN MSB registration crypto exchange`, `GENIUS Act payment stablecoin issuer requirements` |
| Reporting | `FinCEN SAR CTR crypto threshold reporting requirements`, `SEC CFTC crypto reporting obligations 2024`, `IRS 1099-DA digital asset reporting` |
| Taxation | `IRS cryptocurrency tax property capital gains 2024`, `US crypto staking airdrop tax treatment`, `DeFi yield tax United States` |
| Asset classification | `SEC Howey test digital asset security analysis`, `CFTC bitcoin ether commodity classification`, `GENIUS Act payment stablecoin definition` |
| Capital | `FinCEN MSB capital requirements`, `GENIUS Act stablecoin reserve 1:1 requirement`, `SEC broker-dealer net capital rule crypto` |
| AML/KYC | `FinCEN travel rule crypto threshold 3000`, `OFAC crypto sanctions SDN list screening`, `US unhosted wallet rules FinCEN 2024` |
| Stakeholders | `SEC CFTC enforcement crypto penalties 2024 2025`, `DOJ crypto prosecution money laundering`, `OFAC enforcement virtual assets penalties` |
