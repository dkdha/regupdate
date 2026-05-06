# Use Case: Continuous Transaction Monitoring

## Purpose

Produce a monitoring rules specification for on-chain transaction scrutiny. The output defines:
1. Rules derived from current in-force regulations (trigger conditions, reporting obligations, deadlines)
2. Drift detection alerts for incoming (not yet effective) regulations — so operations teams can see when current on-chain behaviour would become non-compliant under new rules

## Output Schema Reference

See `references/output-schemas.md` → Schema 6: Transaction Monitoring Schema.

---

## Transformation Logic

### Step 1: Extract Monitoring-Eligible Rules from Regulatory Analysis

For each jurisdiction × dimension, identify rules that can be expressed as:
- A trigger condition on a transaction or on-chain state
- A reporting obligation and deadline
- A blocking/freezing action

**High-priority dimensions for monitoring rules:**

| Dimension | Rule Types |
|---|---|
| AML/KYC | Travel rule trigger (amount threshold), SAR trigger (suspicious pattern), large transaction report |
| Sanctions | SDN/sanctions list match on from/to address |
| Reporting | Large transaction threshold reports (FinCEN CTR, AUSTRAC TTR) |
| Capital | Reserve ratio breach (for issuers) |
| Asset classification | Token not on approved list (DFSA, FSRA, SCA, MAS) |

### Step 2: Build Monitoring Rules

Each rule needs:
- Clear trigger condition (checkable against on-chain data)
- Reporting obligation that is triggered
- Deadline from trigger event
- Whether it is currently in-force or pending

### Step 3: Build Drift Detection Alerts

For incoming regulations (pending legislation or announced effective dates):
- Describe the incoming rule
- Describe what current behaviour would be non-compliant under the new rule
- Define the metric to track (a drift indicator)
- Provide a monitoring recommendation (what threshold should trigger an alert)

### Step 4: Compile Sanctions List Inventory

List all sanctions lists that must be screened, with update frequencies and jurisdictions they apply to.

---

## Monitoring Rule Templates

### Travel Rule Triggers (by jurisdiction)

| Jurisdiction | Threshold | Currency | Rule |
|---|---|---|---|
| US (FinCEN) | 3,000 | USD | Originator/beneficiary data required for bank-to-bank wire; applicable to MSBs |
| EU (TFR) | 0 | EUR | ALL transfers require originator/beneficiary data; no de minimis |
| UAE (VARA) | 3,500 | AED | Originator/beneficiary data required |
| Singapore (MAS) | 1,500 | SGD | Originator/beneficiary data required |
| Australia (AUSTRAC) | 1,000 | AUD | Originator/beneficiary data required |
| Japan (FSA/JVCEA) | 100,000 | JPY | Originator/beneficiary data required |
| Hong Kong (AMLO) | 8,000 | HKD | Originator/beneficiary data required |
| FATF (baseline) | 1,000 | USD/EUR | Baseline standard; jurisdiction-specific rules override |

### Large Transaction Report Triggers

| Jurisdiction | Threshold | Currency | Report Type | Deadline |
|---|---|---|---|---|
| US (FinCEN) | 10,000 | USD | Currency Transaction Report (CTR) | 15 calendar days |
| Australia (AUSTRAC) | 10,000 | AUD | Threshold Transaction Report (TTR) | 10 business days |
| Japan (JAFIC) | 2,000,000 | JPY | Large transaction report | Prompt |
| Singapore (STRO) | 20,000 | SGD | Cash Transaction Report (CTR) | 15 business days |

### SAR/STR Triggers (Pattern-Based)

Pattern-based suspicious activity monitoring rules to implement:

| Pattern | Description | Action |
|---|---|---|
| Structuring | Multiple transactions just below reporting threshold within 24 hours | Flag for SAR review |
| Rapid cycling | Token received and sent within minutes; high velocity | Flag for SAR review |
| Darknet correlation | Address previously seen in known darknet market cluster | Block + SAR |
| Mixer usage | Transaction path passes through known mixer/tumbler address | Flag; EDD required |
| Sanctions adjacency | Transaction from address 1 hop from SDN address | Enhanced monitoring |
| Unusual geography | IP/location does not match KYC jurisdiction | Flag for review |
| New large transaction | First-time transaction; amount > 10x account average | Flag for review |

---

## Drift Detection: Upcoming Regulation Examples

### EU MiCA — Significant EMT Volume Cap

```json
{
  "incoming_regulation": "MiCA Article 23 — EBA supervisory measures for significant EMT: EBA may impose daily transfer volume cap",
  "jurisdiction": "EU",
  "expected_effective_date": "When EMT reaches 'significant' threshold (>10M holders OR >EUR 5B outstanding OR >500 daily txns per basket)",
  "impacted_transaction_types": ["EMT transfer", "large-value EUR stablecoin payment"],
  "current_behaviour": "No transfer volume cap; unlimited daily volume",
  "future_behaviour": "EBA may cap daily aggregate transfer volume for significant EMT issuers",
  "drift_metric": "daily_aggregate_transfer_volume_eur",
  "monitoring_recommendation": "Emit alert when daily volume approaches EUR 150M (75% of estimated EUR 200M cap). Track 7-day rolling average to detect trend toward significance threshold."
}
```

### US GENIUS Act — Payment Stablecoin Requirements

```json
{
  "incoming_regulation": "GENIUS Act — all USD-pegged stablecoins distributed to US customers require approved issuer and 1:1 reserve",
  "jurisdiction": "US",
  "expected_effective_date": "12–18 months after enactment (estimate: 2026)",
  "impacted_transaction_types": ["USD stablecoin transfer to US address", "US retail purchase of non-compliant stablecoin"],
  "current_behaviour": "No federal issuer requirement; any stablecoin can be distributed to US retail",
  "future_behaviour": "Non-GENIUS-Act-approved issuers prohibited from distributing to US persons",
  "drift_metric": "pct_us_user_transfers_involving_non_approved_issuers",
  "monitoring_recommendation": "Track what percentage of US-connected wallet transfers involve non-GENIUS-approved stablecoins. Alert operations if >5% to prepare for distribution restriction."
}
```

### FATF Travel Rule — Unhosted Wallet Enhanced Due Diligence

```json
{
  "incoming_regulation": "FATF guidance 2021: VASPs should apply risk-based EDD to transfers involving unhosted wallets; many jurisdictions implementing specific rules (EU TFR Article 14 enhanced)",
  "jurisdiction": "GLOBAL",
  "expected_effective_date": "In force in EU (2024), SG (2022), UK (proposed), AU (proposed)",
  "impacted_transaction_types": ["transfer to/from unhosted/self-custodied wallet"],
  "current_behaviour": "May not have separate EDD workflow for unhosted wallet transfers",
  "future_behaviour": "All unhosted wallet transfers above jurisdiction threshold require enhanced counterparty identification",
  "drift_metric": "pct_transfers_to_unhosted_wallets_without_edd_record",
  "monitoring_recommendation": "For every transfer to/from an unhosted wallet above jurisdiction threshold, verify EDD record exists in KYC system. Alert if record missing."
}
```

---

## What to Do When Data Is Missing or Unclear

| Situation | Action |
|---|---|
| Jurisdiction has no explicit SAR threshold | Generate rule: "any suspicious activity — no threshold; suspicion is sufficient trigger" |
| Large transaction threshold not found for jurisdiction | Use FATF baseline (USD/EUR 1,000) as default; flag as unconfirmed |
| Drift detection: pending regulation date unknown | Set `expected_effective_date: null`; flag as monitoring: "track legislative progress"; still include drift metric |
| Pattern rule not jurisdiction-specific | Apply globally — pattern-based rules are generally jurisdiction-agnostic (structuring, rapid cycling, darknet correlation) |
| Monitoring rule condition cannot be expressed against available on-chain data | Note in rule: `data_availability: "requires off-chain KYC database join"`; flag as operational dependency |
