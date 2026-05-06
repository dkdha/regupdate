# Asset Taxonomy — Classification by Jurisdiction

This file maps asset types to their legal/regulatory classification under each jurisdiction's framework. Use this during the ANALYZE phase to determine how a given asset is treated before researching its regulatory obligations.

Classifications marked `[PENDING]` reflect draft legislation or consultation positions, not yet in force. Classifications marked `[CONTESTED]` reflect active regulatory or legal dispute.

---

## Classification Framework Summary

| Jurisdiction | Primary Framework | Key Test |
|---|---|---|
| US | Securities Act 1933, Commodity Exchange Act, FinCEN guidance | Howey test (security), CFTC position (commodity), FinCEN guidance (money transmission) |
| EU | MiCA (Reg 2023/1114), MiFID II (for financial instruments) | MiCA Title II (crypto-assets), Title III (ART), Title IV (EMT); or MiFID financial instrument |
| UAE/VARA | Virtual Assets and Related Activities Regulation 2023 | VARA Virtual Asset definition; DFSA Crypto Token regime; ADGM Virtual Asset definition |
| Singapore | Payment Services Act 2019 (as amended), Securities and Futures Act | MAS: Digital Payment Token, e-money, capital markets product |
| Australia | Corporations Act 2001, AML/CTF Act (AUSTRAC) | Financial product test (ASIC), DCE (AUSTRAC) |
| Japan | Payment Services Act (PSA), Financial Instruments and Exchange Act (FIEA) | Crypto Asset (PSA), Security Token (FIEA) |
| Hong Kong | Securities and Futures Ordinance (SFO), AMLO | Virtual Asset (SFO amendment), VATP regime (SFC) |
| FATF | FATF Recommendations R.15/R.16 | Virtual Asset, Virtual Asset Service Provider (VASP) |

---

## Asset-by-Asset Classification

### Bitcoin (BTC) and PoW/PoS Layer 1 Tokens (ETH, SOL, etc.)

| Jurisdiction | Classification | Regulator | Notes |
|---|---|---|---|
| US | Commodity (BTC, ETH post-merge) [CONTESTED for ETH by SEC] | CFTC primary; SEC contested ETH | Howey test: BTC/ETH not securities per SEC Hinman (2018), but under ongoing review post-Ripple |
| EU | Crypto-asset (MiCA Title II — neither ART nor EMT) | ESMA/national NCAs | Exempt from MiCA if utility-only; BTC/ETH covered under Title II white paper requirements |
| UAE | Virtual Asset | VARA | VARA Virtual Asset Regulation covers all VAs; DFSA: "Crypto Token" category |
| Singapore | Digital Payment Token (DPT) | MAS | Schedule 2, PSA; not a capital markets product unless investment contract characteristics |
| Australia | Not a financial product (currently); "digital currency" for GST | ASIC / ATO | ATO: treated as property for CGT purposes |
| Japan | Crypto Asset (暗号資産) | FSA / JVCEA | PSA Article 2(14); exchange operators must register with FSA |
| Hong Kong | Virtual Asset | SFC | SFC VATP regime; exchange operators require VATP licence |
| FATF | Virtual Asset | — | Covered under R.15 VASP definition |

---

### Stablecoin — Fiat-Backed, Single Currency (e.g., USDC, EURC, USDT)

| Jurisdiction | Classification | Regulator | Notes |
|---|---|---|---|
| US | Payment stablecoin [PENDING — GENIUS Act] | Fed/OCC/FDIC/state regulators | GENIUS Act (2025): "payment stablecoin" issued only by approved issuers; state MTL may apply currently |
| EU | E-Money Token (EMT) — MiCA Title IV | EBA (significant) / national NCAs | Single fiat peg = EMT; must hold 1:1 reserve in eligible assets; significant EMT (>5M txns/day) supervised by EBA |
| UAE | Fiat-Referenced Virtual Asset | VARA; CBUAE (payment stablecoins) | VARA payment token rules; CBUAE: AED-backed stablecoins require CBUAE approval |
| Singapore | Stablecoin under MAS framework (SCS rules, 2023) | MAS | Single-currency stablecoins (SCS) pegged to SGD or G10 currencies: reserve, capital, redemption rules apply |
| Australia | May be e-money / stored value facility [PENDING] | ASIC / RBA | 2023 consultation proposes stored value facility regulation for fiat-backed stablecoins |
| Japan | Crypto Asset OR Electronic Payment Instrument | FSA | PSA amendment (2023): fiat-backed stablecoins = "Electronic Payment Instruments"; banks/trust companies only |
| Hong Kong | Regulated stablecoin [PENDING] | HKMA | HKMA consultation (2023/2024): fiat-referenced stablecoins will require HKMA licence; AML rules apply now |
| FATF | Virtual Asset (if transferable) or e-money | — | Covered under VASP definition if freely transferred; may also be e-money under national law |

---

### Stablecoin — Multi-Asset Backed or Algorithmic

| Jurisdiction | Classification | Notes |
|---|---|---|
| US | Security [HIGH RISK] or payment stablecoin [CONTESTED] | SEC has taken action; algorithmic stablecoins (e.g., UST-type) likely securities |
| EU | Asset-Referenced Token (ART) — MiCA Title III | Multi-asset basket or non-fiat peg = ART; significant ARTs supervised by EBA directly |
| UAE | Virtual Asset | VARA case-by-case assessment; algorithmic mechanisms require specific VARA approval |
| Singapore | Capital markets product if investment characteristics | MAS would likely classify as CMP if it has investment return features |
| Others | Case-by-case | Significant regulatory uncertainty across all jurisdictions for algorithmic stablecoins post-UST collapse |

---

### Security Token / Tokenised Equity / Tokenised Bond

| Jurisdiction | Classification | Regulator | Notes |
|---|---|---|---|
| US | Security | SEC | Howey test satisfied; must register or claim exemption (Reg D, Reg S, Reg A+); ATS licence for trading |
| EU | Financial instrument (MiFID II) + DLT Pilot Regime | ESMA/national NCAs | MiCA explicitly excludes financial instruments; DLT Pilot Regime (EU 2022/858) creates sandbox for tokenised securities |
| UAE/ADGM | Investment Token | ADGM FSRA | ADGM Investment Token framework; DFSA Investment Token category; must be "accepted investment token" |
| UAE/VARA | [Not in scope — securities remain SCA regulated] | SCA | Securities remain under SCA/DFSA; VARA covers VAs not securities |
| Singapore | Capital Markets Product | MAS/SFA | Subject to SFA; tokenised securities = same regulatory treatment as traditional securities; Project Guardian sandbox |
| Australia | Financial product | ASIC | Managed investment scheme or security; standard Corporations Act applies |
| Japan | Security Token (ST) / Type I Financial Instruments | FSA/FIEA | FIEA amendment (2019): tokenised securities = "electronically recorded transferable rights" (Type I FI) |
| Hong Kong | Security (SFO) | SFC | Tokenised securities subject to existing SFO; SFC circular (2023) on tokenised SFC-authorised products |

---

### NFT (Non-Fungible Token)

| Jurisdiction | Classification | Notes |
|---|---|---|
| US | Utility / collectible (generally); Security if fractionalized or profit expectation | SEC has brought enforcement actions on fractionalized NFTs; celebrity NFT cases under review |
| EU | Generally outside MiCA (if genuinely unique and not financial instrument) | MiCA Recital 6c: NFTs excluded unless fungible in practice; financial instrument test still applies to NFTs with investment characteristics |
| UAE/VARA | Virtual Asset if traded on VA exchange | VARA covers NFTs explicitly (unique offering within licence framework); DFSA/ADGM: case-by-case |
| Singapore | Utility token / digital asset; CMP if investment characteristics | MAS guidance: NFTs generally not DPTs; fractionalized NFTs may be CMP |
| Australia | Not a financial product (generally) | ASIC guidance: NFTs are not financial products unless they confer financial product rights |
| Japan | Outside PSA if not transferable as means of payment | JVCEA self-regulatory guidelines for NFTs; pure art NFTs excluded from PSA |
| Hong Kong | Not a VA if non-fungible; fractionalized = VA risk | SFC guidance (2023): fractionalized NFTs may constitute securities or VA |
| FATF | Not a VA if genuinely unique and non-fungible | FATF guidance (2021): NFTs excluded from VA definition unless used for investment/payment |

---

### Utility Token

| Jurisdiction | Classification | Notes |
|---|---|---|
| US | Security if issued before network launch or passive investment expectation [CONTESTED] | SEC "Howey meets crypto" framework; mature utility networks may escape securities classification |
| EU | Crypto-asset under MiCA Title II (white paper required for public offers > EUR 1M) | Exempt: tokens given for free, small offers < EUR 1M, B2B only |
| UAE/VARA | Virtual Asset | Utility token operators need VARA licence depending on activity |
| Singapore | Not a DPT if it is access to a service; CMP if investment expectation | MAS Guide to Digital Token Offerings (2017, updated) |
| Japan | Crypto Asset if exchangeable for payment; otherwise outside PSA | JVCEA classification guidelines |

---

### CBDC (Central Bank Digital Currency)

| Jurisdiction | Status | Notes |
|---|---|---|
| US | Not launched; research phase (Fed) | Fed: "no plans to issue CBDC" without Congressional authorisation; CBDC Anti-Surveillance Act proposed |
| EU | Digital Euro [PENDING] | ECB pilot phase; legislative proposal under review by EU Parliament |
| UAE | Project mBridge (cross-border pilot with BIS) | CBUAE participant; domestic retail CBDC under consideration |
| Singapore | Wholesale CBDC (Project Orchid, Project Dunbar) | MAS: no retail CBDC planned; wholesale settlement experimentation |
| China | e-CNY | Not directly in scope but affects cross-border flows into HK/SG/UAE |
| HK | e-HKD (pilot 2023/2024) | HKMA Phase 2 pilot ongoing |

---

## Cross-Border Classification Conflicts

These are the highest-priority conflicts for firms operating across jurisdictions:

| Asset | Jurisdictions | Conflict |
|---|---|---|
| Fiat-backed stablecoin | EU vs US | EU: EMT (bank/e-money institution must issue). US: no federal framework yet (GENIUS Act pending); state MTL may apply. Dual compliance required. |
| ETH (PoS) | US | SEC and CFTC both claim jurisdiction; SEC Ethereum 2.0 investigation (2024); CFTC considers commodity. |
| Security token | EU vs US | DLT Pilot Regime (EU) creates sandbox exemptions unavailable in US; US ATS + broker-dealer requirements add cost. |
| Algorithmic stablecoin | Global | Effectively prohibited in EU (ART rules make them unviable); high securities risk in US; most other jurisdictions: case-by-case with high bar. |
| NFT fractional | US vs EU | US: likely security (Howey); EU: MiCA exclusion may not apply to fractional NFTs; most firms avoid fractionalisation globally. |
