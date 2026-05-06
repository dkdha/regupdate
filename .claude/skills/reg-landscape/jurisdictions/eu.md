# European Union — Regulatory Profile

## Regulatory Bodies

| Body | Acronym | URL | Role |
|------|---------|-----|------|
| European Securities and Markets Authority | ESMA | https://www.esma.europa.eu | Coordinates MiCA implementation; supervises significant CASPs directly in some cases; technical standards |
| European Banking Authority | EBA | https://www.eba.europa.eu | Supervises significant EMT and ART issuers directly; AML/CFT guidelines for crypto |
| European Insurance and Occupational Pensions Authority | EIOPA | https://www.eiopa.europa.eu | DORA technical standards (jointly with ESMA/EBA) |
| European Central Bank | ECB | https://www.ecb.europa.eu | Digital Euro research; systemic payment oversight; prudential supervision of EU banks holding crypto |
| National Competent Authorities (NCAs) | NCAs | Varies by member state | Licence CASP applications; supervise non-significant EMT/ART issuers; enforce MiCA nationally |
| EU Anti-Money Laundering Authority | AMLA | https://www.amla.europa.eu | New EU AML supervisor (from 2025/2026); will directly supervise highest-risk obliged entities including CASPs |
| European Commission | EC | https://finance.ec.europa.eu/digital-finance/crypto-assets_en | Proposed legislation; MiCA author; Brussels consultations |
| Financial Intelligence Units (FIUs) | FIUs | Per member state | Receive SARs from CASPs; coordinate with AMLA |

**Primary regulators**: ESMA + national NCAs (MiCA), EBA (EMT/ART)
**AML supervisor**: AMLA (from 2026), national FIUs + AML supervisors

---

## In-Force Framework

### MiCA (Markets in Crypto-Assets Regulation, EU 2023/1114)
- **In force**: 30 June 2024 (CASP authorisation); 30 December 2024 (full application for EMT/ART)
- **Title II**: Crypto-assets (not ART or EMT) — white paper requirements for public offers > EUR 1M
- **Title III**: Asset-Referenced Tokens (ART) — reserve requirements, EBA supervision for significant ARTs, governance rules
- **Title IV**: E-Money Tokens (EMT) — must be issued by authorised credit institution or e-money institution; 1:1 reserve; EBA supervision for significant EMTs
- **Title V**: Crypto-Asset Service Providers (CASPs) — authorisation, conduct of business, disclosure, client asset protection, complaint handling
- **CASP services covered**: custody, exchange, trading platform, portfolio management, advice, transfer, placing of crypto-assets, reception/transmission of orders

### DORA (Digital Operational Resilience Act, EU 2022/2554)
- **In force**: 17 January 2025
- Applies to: all financial entities (banks, insurers, investment firms, payment institutions, e-money institutions, CASPs)
- Requirements: ICT risk management, incident reporting, digital operational resilience testing, third-party ICT provider management, information sharing
- **Critical ICT providers**: ESMA/EBA may designate as "critical" and directly oversee

### Transfer of Funds Regulation (EU 2023/1113)
- Extended travel rule to crypto transfers from 30 December 2024
- Threshold: EUR 0 (no de minimis — all crypto transfers require originator/beneficiary data)
- Applies to: all CASPs transferring crypto on behalf of customers
- Unhosted wallet: CASPs must collect beneficiary/originator info; risk-based enhanced measures for self-custodied wallet transfers

### EU AML Package (6AMLD + AMLA Regulation)
- **6AMLD**: expanded predicate offences, corporate criminal liability for AML
- **AMLA Regulation (2024)**: establishes AMLA; CASPs are obliged entities; highest-risk CASPs directly supervised by AMLA from 2026
- **AML Regulation (replacing 5AMLD/6AMLD)**: comprehensive AML rules for all obliged entities including CASPs

---

## Pending

| Instrument | Status | Expected |
|---|---|---|
| MiCA Level 2 technical standards (RTS/ITS) | Being finalised by ESMA/EBA | 2024–2025 |
| AMLA direct supervision of CASPs | AMLA operational 2025/2026 | 2026 |
| Digital Euro Regulation | Legislative process ongoing | 2026+ |
| MiCA review (DeFi, NFT, lending) | Commission to report by 2025 | TBD |

---

## Licence Catalogue

### MiCA — Crypto-Asset Service Provider (CASP) Authorisation

| Service | Activities Covered | Relevant Business Types | Notes |
|---------|-------------------|------------------------|-------|
| Custody of crypto-assets | Safekeeping and administration of crypto on behalf of clients | Custodians, prime brokers | Client asset segregation required; insolvency protection |
| Operation of trading platform | Multilateral or bilateral system matching orders | CEX, DEX wrappers, OTC matching | Market integrity rules; pre/post-trade transparency |
| Exchange of crypto for fiat | Buying/selling crypto against fiat | Exchanges, payment apps | Best execution obligation |
| Exchange of crypto for crypto | Swap services | DEX aggregators, swapping services | Best execution obligation |
| Execution of orders | Executing client orders on their behalf | Broker services | Best execution, conflict of interest rules |
| Placing of crypto-assets | Acting as underwriter or placement agent | Token issuers, placement agents | Disclosure obligations |
| Reception and transmission of orders | Receiving client orders and transmitting to venue | Introducing brokers | RTO rules |
| Providing advice on crypto | Portfolio-level or single-asset advice | Financial advisers, robo-advisers | Suitability requirements |
| Portfolio management | Discretionary management of crypto portfolios | Fund managers, structured product issuers | Suitability + conflicts |
| Crypto transfer services | Providing transfer services for VA | Payment processors, remittance firms | Transfer of Funds Regulation applies |

**Authorisation process**: Apply to national NCA; NCA has 40 working days to decide; passport across EU once authorised in one member state.

**Fees**: Vary by member state NCA (typically EUR 5,000–50,000 depending on country and service scope).

### MiCA — ART Issuer Authorisation (Title III)

- Must be legal entity established in EU
- Require NCA authorisation (white paper approval)
- Significant ARTs (>10M holders, or >EUR 5B market cap, or >500 txns/day, or >100M EUR/day): EBA takes over direct supervision
- Reserve assets: diversified, segregated, independently custodied; daily valuation
- Recovery and redemption plan required

### MiCA — EMT Issuer Authorisation (Title IV)

- Must be authorised as credit institution (bank) or e-money institution (EMI)
- No separate MiCA licence — EMT issuance is a new activity under existing bank/EMI licence
- 1:1 reserve in EUR (or pegged currency) at all times
- Significant EMTs (>10M holders or >EUR 5B outstanding): EBA takes over; EBA may impose volume limits
- Redemption at par on demand; no interest to token holders permitted
- Monthly reserve reports; annual audit

---

## Capital Requirements

| Entity | Requirement |
|---|---|
| CASP (custody, trading platform) | EUR 150,000 minimum own funds |
| CASP (exchange services) | EUR 125,000 minimum own funds |
| CASP (other services) | EUR 50,000 minimum own funds |
| ART issuer | 2% of average reserve assets; minimum EUR 350,000 |
| EMT issuer (bank) | Standard bank capital (CRR); EMT reserve treated as liability |
| EMT issuer (EMI) | Standard EMI own funds (Payment Services Directive) |
| Significant EMT / ART | Higher capital requirements set by EBA |

---

## Reporting and Audit Requirements

| Requirement | Frequency | Regulator | Notes |
|---|---|---|---|
| CASP annual report (financial + regulatory) | Annual | NCA | IFRS; includes crypto assets held |
| ART/EMT reserve report | Monthly | EBA / NCA | Reserve composition, valuation |
| DORA ICT incident report | Trigger | ESMA/EBA/EIOPA joint committee | Initial notification within 4 hours; intermediate within 72 hours; final within 1 month |
| DORA TLPT (threat-led pen testing) | Every 3 years | NCA | Advanced testing for significant firms |
| SAR / STR | Trigger | National FIU | No standard threshold; suspicion-based |
| Transfer of Funds record-keeping | Per transaction | Available on request | Originator/beneficiary data for all transfers |
| MiCA white paper | Before public offer | NCA notified; ESMA database | For non-ART/EMT crypto-asset offers |
| ART/EMT white paper | Before issuance | NCA approval | Full approval required |
| Significant EMT volume report | Daily (if close to cap) | EBA | Triggered when approaching supervisory limits |

---

## AML/KYC Rules

- **Travel rule**: EUR 0 threshold — all crypto transfers require originator and beneficiary data regardless of amount (Transfer of Funds Regulation, Art. 14)
- **CDD**: Full AMLD requirements apply; CASPs are obliged entities
- **EDD**: For PEPs, correspondent relationships, high-risk third countries
- **Sanctions screening**: EU Consolidated Sanctions list; OFAC (for USD transactions); UN Security Council lists
- **Unhosted wallets**: Must collect info on self-custodied wallet counterparty; risk-based enhanced measures; EUR 1,000 threshold for enhanced verification
- **SAR**: Suspicion-based; no threshold; must report to national FIU; no tipping-off
- **Record retention**: 5 years post-relationship end
- **Beneficial ownership**: Must identify UBOs at 25% threshold; cross-reference with EU BO register

---

## Seed Search Queries

| Dimension | Queries |
|---|---|
| Licensing | `MiCA CASP authorisation requirements 2024 2025`, `EU crypto asset service provider licence application`, `MiCA EMT ART issuer requirements EBA ESMA` |
| Reporting | `DORA ICT incident report crypto ESMA 2025`, `MiCA CASP reporting obligations NCA`, `EU Transfer Funds Regulation crypto travel rule reporting` |
| Taxation | `EU cryptocurrency capital gains tax member state`, `MiCA VAT treatment crypto-assets 2024`, `EU DeFi staking tax` |
| Asset classification | `MiCA crypto-asset ART EMT classification definition`, `EU security token MiFID II financial instrument tokenised`, `MiCA NFT exclusion exception` |
| Capital | `MiCA CASP own funds minimum capital requirements 150000`, `EBA EMT ART issuer capital reserve requirements`, `MiCA significant token EBA supervision threshold` |
| AML/KYC | `EU Transfer of Funds Regulation crypto travel rule zero threshold`, `AMLA crypto CASPs obliged entities 2025`, `EU 6AMLD crypto unhosted wallet rules` |
| Stakeholders | `ESMA EBA MiCA enforcement powers penalties CASP`, `EU AMLA direct supervision CASPs 2026`, `MiCA NCA enforcement national regulator` |
