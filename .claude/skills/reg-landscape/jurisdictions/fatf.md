# FATF — Global Standards Reference

## Overview

The Financial Action Task Force (FATF) sets international AML/CFT standards. FATF Recommendations are not directly legally binding but are adopted into national law by 200+ jurisdictions. Non-compliant jurisdictions face FATF grey-listing or black-listing, resulting in de-risking by correspondent banks.

**FATF URL**: https://www.fatf-gafi.org
**Virtual Assets page**: https://www.fatf-gafi.org/en/topics/virtual-assets.html

---

## Key Bodies

| Body | Role |
|------|------|
| FATF Plenary | Decision-making body; adopts recommendations and guidance |
| FATF Secretariat | Paris-based; coordinates typologies, mutual evaluations |
| FATF-Style Regional Bodies (FSRBs) | Regional implementation: APG (Asia Pacific), MONEYVAL (Europe), GIABA (W. Africa), ESAAMLG (E/S Africa), GAFILAT (Latin America), MENAFATF (MENA) |
| Egmont Group | Network of 166 FIUs; intelligence sharing |

---

## Core Standards Relevant to Virtual Assets

### Recommendation 15 (R.15) — New Technologies / Virtual Assets

**Adopted**: Revised June 2019 to explicitly include virtual assets

**Key requirements:**
1. Countries must identify, assess, and understand money laundering (ML) and terrorist financing (TF) risks emerging from virtual asset (VA) activities
2. Countries must apply a risk-based approach to supervise/monitor virtual asset service providers (VASPs)
3. VASPs must be **licensed or registered** in the jurisdiction where they are created (legal person) or, if natural person, where business is conducted
4. Prohibit VASPs from operating in jurisdictions where they have no licence/registration
5. Countries must identify and sanction unlicensed/unregistered VASPs
6. Countries must apply appropriate sanctions for non-compliance

**VASP definition (FATF)**: Any natural or legal person who conducts one or more of the following activities or operations for/on behalf of another person:
- Exchange between virtual assets and fiat currencies
- Exchange between one or more forms of virtual assets
- Transfer of virtual assets
- Safekeeping and/or administration of virtual assets or instruments enabling control over virtual assets
- Participation in and provision of financial services related to an issuer's offer and/or sale of a virtual asset

---

### Recommendation 16 (R.16) — Wire Transfer / Travel Rule

**Applies to VASPs as of June 2019 revision**

**Threshold**: USD/EUR 1,000 (or local currency equivalent). Below threshold, only account number or unique transaction identifier required.

**At or above threshold — originating VASP must obtain and transmit:**
- Originator's name
- Originator's account number (wallet address) used for the transaction
- Originator's address (or national ID number, or customer identification number, or date and place of birth)
- Beneficiary's name
- Beneficiary's account number (wallet address)

**Intermediary VASPs** must ensure the above information accompanies the transfer.

**Beneficiary VASP** must take reasonable measures to identify transfers lacking required information.

**Unhosted/self-custodied wallets**: FATF guidance (2021) — VASPs should apply risk-based enhanced due diligence for transfers involving unhosted wallets. No specific transaction limit but should consider whether to freeze/reject.

---

### Recommendation 10 (R.10) — Customer Due Diligence

All VASPs must conduct CDD equivalent to financial institutions:

**Standard CDD:**
- Identity verification (full name, date of birth, ID number or address)
- Beneficial ownership verification for legal entities (typically 25% threshold)
- Understanding the purpose and intended nature of the business relationship
- Ongoing monitoring of transactions

**Simplified CDD**: For lower-risk customers/transactions (FATF allows jurisdictions to define)

**Enhanced Due Diligence (EDD)**: Required for:
- Politically Exposed Persons (PEPs) and their family members
- Correspondent relationships with other VASPs
- High-risk jurisdictions (FATF grey and black list)
- Transactions that appear unusual or without apparent lawful purpose

---

### Recommendation 6 (R.6) — Targeted Financial Sanctions

**VASPs must:**
- Implement targeted financial sanctions (TFS) related to proliferation financing, terrorism, and related designations
- Screen against UN Security Council consolidated list
- Screen against national designations
- Freeze assets of designated persons/entities immediately
- Report to national authorities

**Crypto-specific**: FATF typologies report confirms VASPs must screen wallet addresses against sanctions lists. OFAC has designated specific crypto addresses (see OFAC SDN list).

---

## FATF Typologies Reports (Red Flag Indicators)

### Key typologies for VAs (from 2020 Virtual Assets Red Flag Indicators report):

**Transactional red flags:**
- Multiple small transactions just below reporting thresholds (structuring)
- Use of multiple wallets to rapidly move funds (layering)
- Rapid conversion of fiat to VA to fiat (velocity)
- Large round-number transactions
- Transactions involving known darknet market addresses
- Mixers/tumblers/privacy coin usage

**Customer red flags:**
- Customer unable to explain source of VA funds
- Customer unwilling to provide CDD information
- Customer uses multiple email addresses or phones for single account
- Customer accessing from high-risk jurisdictions

**Business model red flags:**
- VASP with no apparent AML programme
- VASP offers anonymous accounts or privacy features without restriction
- VASP operating without registration in any jurisdiction

### Key typology reports (fetch live for latest):
- 2020: "Virtual Assets — Red Flag Indicators"
- 2021: "Virtual Assets — Guidance for a Risk-Based Approach"
- 2022: "Money Laundering and Terrorist Financing in the Metaverse"
- 2023: "Targeted Update on Implementation of FATF Standards on VAs and VASPs"

---

## FATF Grey List / Black List (current status — verify live)

**Fetch current lists at**: https://www.fatf-gafi.org/en/countries/black-and-grey-lists.html

**Grey list (Jurisdictions Under Increased Monitoring)**: Countries working with FATF to address deficiencies. Enhanced due diligence required by VASPs for customers from grey-listed jurisdictions.

**Black list (High-Risk Jurisdictions Subject to a Call for Action)**: FATF calls on all members to apply countermeasures. VASPs should apply EDD or consider blocking transactions involving these jurisdictions.

*Currently black-listed as of mid-2024: Iran, North Korea, Myanmar (verify for updates)*

---

## Travel Rule Implementation Protocols

FATF does not specify a technical protocol; jurisdictions and industry have developed several:

| Protocol | Description | Adoption |
|----------|-------------|----------|
| TRISA | Travel Rule Information Sharing Architecture; open-source; peer-to-peer | Global, growing |
| Sygna Bridge | Cloud-based inter-VASP messaging; enterprise focused | Asia-Pacific focus |
| OpenVASP | Open-source; Ethereum-based whisper protocol | Niche |
| VerifyVASP | Verification protocol; Korea-developed | APAC |
| TRUST | US-centric; TRISA-compatible | North America |

---

## Mutual Evaluation Relevance

FATF conducts mutual evaluations of each country's AML/CFT regime, including VA regulation. A low score on VA/VASP supervision can lead to grey-listing. Key VA evaluation criteria:

- Are VASPs required to register or obtain a licence?
- Do authorities supervise/monitor VASPs effectively?
- Do VASPs implement the travel rule?
- Are AML/CFT sanctions applied to non-compliant VASPs?
- Are suspicious transactions reported?

---

## Seed Search Queries

| Dimension | Queries |
|---|---|
| Travel rule | `FATF Recommendation 16 travel rule virtual assets implementation 2024`, `FATF VASP travel rule 1000 threshold originator beneficiary`, `TRISA SYGNA travel rule protocol adoption` |
| VASP standards | `FATF Recommendation 15 virtual asset service provider VASP definition`, `FATF R.15 VASP licensing registration requirements`, `FATF virtual assets guidance 2021 2023` |
| Red flags | `FATF virtual assets red flag indicators money laundering 2024`, `FATF typologies crypto mixer darknet VA`, `FATF targeted update VASP implementation 2023` |
| Sanctions | `FATF targeted financial sanctions virtual assets VASP`, `FATF grey list black list 2024 jurisdictions`, `FATF VASP sanctions screening requirements R.6` |
| CDD | `FATF Recommendation 10 CDD EDD virtual assets`, `FATF unhosted wallet due diligence risk-based approach`, `FATF guidance VASP beneficial ownership` |
