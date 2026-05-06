# Regulatory Dimensions Checklist

This file defines the 8 dimensions that must be researched for every jurisdiction. Each dimension includes research questions to guide WebSearch/WebFetch queries and the data points to capture in the output.

---

## Dimension 1 — Licensing Requirements

**What to find:**
- What licence categories exist for virtual asset / crypto activities in this jurisdiction?
- What activities are covered under each licence (broker-dealer, exchange, custody, advisory, issuance, stablecoin issuance, NFT marketplace, dealing as principal)?
- Which business types and institutions need which licence (retail exchange vs OTC desk vs hedge fund vs stablecoin issuer vs custodian vs VASP)?
- What are the initial application fees and annual/ongoing fees?
- What corporate structure is required (locally incorporated entity, branch, SPV, partnership)?
- What is the typical application timeline from submission to approval?
- Are there provisional or conditional licence categories (sandbox licence, restricted licence)?
- Is mutual recognition or passporting available from other jurisdictions?

**Data to capture:**
```json
{
  "licence_name": "",
  "licence_code": "",
  "activities_covered": [],
  "relevant_business_types": [],
  "initial_fee": "",
  "annual_fee": "",
  "corporate_structure": "",
  "approval_timeline": "",
  "restrictions": [],
  "passporting": ""
}
```

---

## Dimension 2 — Reporting Requirements

**What to find:**
- What periodic regulatory returns are required (daily, monthly, quarterly, annual)?
- What format/schema do reports use (XBRL, CSV, proprietary portal)?
- What is the submission channel (regulator portal, email, API)?
- What are trigger-based reporting events (large transaction, suspicious activity, material operational change, breach of capital threshold)?
- What are the reporting deadlines for each type?
- Are there public disclosure requirements (annual reports, reserve attestations)?

**Data to capture:**
```json
{
  "report_name": "",
  "frequency": "",
  "format": "",
  "submission_channel": "",
  "trigger_events": [],
  "deadline_from_trigger": "",
  "public_disclosure": false
}
```

---

## Dimension 3 — Taxation

**What to find:**
- How are virtual assets classified for tax purposes (property, currency, commodity, financial instrument)?
- What events trigger a taxable event (disposal, exchange, staking reward, mining, fork, airdrop)?
- What rates apply (capital gains, income tax, VAT/GST, stamp duty)?
- Are there exemptions (small transaction de minimis, specific asset types, holding period)?
- What records must be kept for tax purposes?
- Are there specific tax reporting obligations to the tax authority?
- How is DeFi activity (yield, liquidity provision, lending) taxed?

**Data to capture:**
```json
{
  "asset_classification_tax": "",
  "taxable_events": [],
  "rates": {},
  "exemptions": [],
  "record_keeping": "",
  "reporting_to_tax_authority": "",
  "defi_treatment": ""
}
```

---

## Dimension 4 — Asset Designation / Classification

**What to find:**
- Is the asset classified as a security, commodity, payment instrument, e-money, utility token, or unregulated asset?
- What test or framework determines classification (Howey test, MiCA categories, FSMA schedule)?
- Does tokenisation of a traditional asset change its regulatory classification?
- Are NFTs treated differently from fungible tokens?
- Is there a public list of accepted/recognised virtual assets?
- What happens to assets not on the list (prohibited, permitted but unregulated, reviewed case by case)?

**Data to capture:**
```json
{
  "classification_framework": "",
  "asset_type_map": {
    "bitcoin": "",
    "ether": "",
    "stablecoin_fiat": "",
    "stablecoin_algorithmic": "",
    "security_token": "",
    "nft": "",
    "utility_token": "",
    "cbdc": ""
  },
  "public_approved_list": false,
  "approved_list_url": "",
  "unclassified_treatment": ""
}
```

---

## Dimension 5 — Legal Rights of Ownership

**What to find:**
- Are virtual assets recognised as property at law?
- What legislation or case law establishes property rights in virtual assets?
- What are the rules for custody (segregation of client assets, legal title, sub-custody)?
- How are virtual assets treated in insolvency (proprietary claim, unsecured creditor, trust)?
- Are smart contract obligations legally enforceable?
- What is the legal status of tokenised traditional assets (do token holders have rights against the underlying)?
- Are there specific rules for collateral use of virtual assets (repo, pledge, lien)?

**Data to capture:**
```json
{
  "property_rights_recognised": false,
  "legal_basis": "",
  "custody_rules": "",
  "insolvency_treatment": "",
  "smart_contract_enforceability": "",
  "tokenised_asset_rights": "",
  "collateral_rules": ""
}
```

---

## Dimension 6 — Capital and Liquidity Requirements

**What to find:**
- What minimum paid-up capital is required per licence category?
- Are there ongoing own-funds requirements (% of liabilities, fixed amount)?
- What liquidity buffers must be maintained?
- For stablecoin/EMT issuers: what reserve asset requirements apply (composition, segregation, custody, daily valuation)?
- Are there stress testing or wind-down plan requirements?
- What are the rules for capital adequacy during significant growth?
- Are there concentration limits on reserve assets?

**Data to capture:**
```json
{
  "minimum_capital_by_licence": {},
  "ongoing_own_funds": "",
  "liquidity_buffer": "",
  "reserve_assets": {
    "required_for": [],
    "eligible_assets": [],
    "segregation": "",
    "custody_requirement": "",
    "valuation_frequency": ""
  },
  "stress_testing": false,
  "wind_down_plan": false,
  "concentration_limits": ""
}
```

---

## Dimension 7 — AML / KYC Rules

**What to find:**
- Is VASP registration or licensing required under AML law separately from market conduct regulation?
- What customer due diligence (CDD) requirements apply (identity verification, beneficial ownership, enhanced due diligence thresholds)?
- Does the travel rule apply? What is the threshold (FATF standard is USD/EUR 1,000)?
- How must originator and beneficiary information be transmitted for transfers?
- What sanctions screening obligations apply (OFAC, UN, EU, local)?
- What are the suspicious activity reporting (SAR) obligations (thresholds, timelines, submission channel)?
- What record retention requirements apply (period, format)?
- Are there specific rules for unhosted/self-custodied wallets?
- Is there a beneficial ownership register requirement?

**Data to capture:**
```json
{
  "vasp_registration_required": false,
  "vasp_registration_body": "",
  "cdd_requirements": "",
  "edd_threshold": "",
  "travel_rule_applies": false,
  "travel_rule_threshold": "",
  "travel_rule_protocol": "",
  "sanctions_screening": [],
  "sar_threshold": "",
  "sar_deadline": "",
  "sar_submission_channel": "",
  "record_retention_years": 0,
  "unhosted_wallet_rules": "",
  "beneficial_ownership_register": false
}
```

---

## Dimension 8 — Key Stakeholders

**What to find:**
- Which regulator has primary jurisdiction over virtual asset activities?
- Which bodies have secondary or concurrent jurisdiction?
- Which body handles AML/CFT supervision specifically?
- What enforcement powers does each body hold (fines, injunctions, licence revocation, criminal referral, asset freeze)?
- What are the published maximum penalties?
- Who are the key supervisory contacts / team names (from public regulator pages)?
- Are there self-regulatory organisations (SROs) with delegated authority?
- What is the escalation path for enforcement (regulator → prosecutor → court)?

**Data to capture:**
```json
{
  "primary_regulator": {
    "name": "",
    "acronym": "",
    "url": "",
    "role": "",
    "enforcement_powers": [],
    "max_penalty": ""
  },
  "secondary_regulators": [],
  "aml_supervisor": {
    "name": "",
    "acronym": "",
    "url": ""
  },
  "sros": [],
  "enforcement_escalation": ""
}
```

---

## Research Query Templates

For each dimension, use these query patterns in WebSearch (substitute `{jurisdiction}` and `{asset}` as appropriate):

| Dimension | Query template |
|-----------|----------------|
| Licensing | `{jurisdiction} virtual asset VASP licence categories requirements 2024 2025` |
| Licensing | `{jurisdiction} crypto exchange custody advisory broker licence application fee` |
| Reporting | `{jurisdiction} virtual asset regulatory reporting requirements periodic returns` |
| Reporting | `{jurisdiction} VASP suspicious activity report SAR threshold deadline` |
| Taxation | `{jurisdiction} cryptocurrency tax treatment capital gains income 2024 2025` |
| Taxation | `{jurisdiction} DeFi staking airdrop tax guidance` |
| Asset classification | `{jurisdiction} crypto asset security token classification framework {asset}` |
| Asset classification | `{jurisdiction} stablecoin e-money payment instrument classification` |
| Legal ownership | `{jurisdiction} virtual asset property rights custody insolvency` |
| Legal ownership | `{jurisdiction} smart contract legal enforceability` |
| Capital | `{jurisdiction} virtual asset VASP minimum capital requirements reserve assets` |
| Capital | `{jurisdiction} stablecoin issuer reserve composition liquidity requirements` |
| AML/KYC | `{jurisdiction} travel rule VASP AML KYC requirements threshold 2024 2025` |
| AML/KYC | `{jurisdiction} crypto sanctions screening OFAC unhosted wallet rules` |
| Stakeholders | `{jurisdiction} virtual asset regulator enforcement powers penalties` |
| Stakeholders | `{jurisdiction} crypto AML supervisor supervisory authority` |
