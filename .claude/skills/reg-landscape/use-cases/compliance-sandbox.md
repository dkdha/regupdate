# Use Case: Compliance Sandboxing

## Purpose

Define simulation specifications for testing new or incoming regulatory requirements against historical on-chain and off-chain transaction data before they go live. The output is not the simulation itself — it is the specification that a compliance or data engineering team runs against their historical data to project:
- What percentage of historical transactions would be impacted
- What operational changes would be required
- What the estimated cost and volume impact would be

## Output Schema Reference

See `references/output-schemas.md` → Schema 7: Compliance Sandbox Schema.

---

## Transformation Logic

### Step 1: Identify Pending/Incoming Regulations from Research

From the regulatory analysis, extract every rule with `pending: true` or where a known effective date is in the future. These are the sandbox candidates.

Priority ranking for sandbox scenarios:
1. Rules with confirmed effective dates within 12 months (**critical**)
2. Rules with expected effective dates 12–24 months out (**high**)
3. Rules with no confirmed date but in advanced consultation (**medium**)
4. Rules that extend existing rules to new asset types (**medium**)

### Step 2: Define Test Parameters for Each Scenario

For each incoming regulation, define:
- **Threshold or condition** that triggers the regulation (numeric threshold, condition, pattern)
- **Scope**: which transaction types, which token types, which participant types are in scope
- **Data requirements**: what historical data fields are needed to run the test
- **Measurement**: what metric to calculate (% transactions impacted, volume impacted, cost per transaction, etc.)
- **Projected operational changes**: what systems/processes would need to change

### Step 3: Quantify Projected Impact

The specification should guide the data team to calculate:
- `transactions_impacted_pct`: percentage of historical transactions that would trigger the new rule
- `volume_impacted_pct`: percentage of historical value that would be affected
- `estimated_cost_per_transaction`: if new reporting or data transmission is required, estimate cost
- `new_operational_steps`: list of new processes/checks that would be required
- `business_volume_impact`: whether the rule would cause users to route around the platform (estimate based on elasticity)

### Step 4: Express Simulation Instructions

Write clear, runnable instructions for a data engineer or compliance analyst. Instructions should be:
- Self-contained (list all data sources needed)
- Specific (exact query logic, not vague)
- Auditable (results should be reproducible)

---

## Sandbox Scenario Templates

### Scenario Template 1: Travel Rule Threshold Change

Use this template when a jurisdiction changes or introduces a travel rule threshold.

```
Test: What % of historical transfers would trigger the travel rule under the new threshold?

Data required:
  - Transfer events (from, to, amount, token, timestamp)
  - Price oracle data (to convert token amounts to USD/local currency equivalent)
  - KYC database (to determine if from/to addresses are VASP-managed or unhosted)

Query logic:
  1. For each transfer in [12-month historical window]:
     a. Convert amount to jurisdiction currency using price oracle at block timestamp
     b. If converted amount >= NEW_THRESHOLD AND (from.is_vasp_managed OR to.is_vasp_managed):
        Mark as "would require travel rule compliance"
  2. Calculate: impacted_count / total_count; impacted_volume / total_volume
  3. For impacted transfers to UNHOSTED wallets: flag as "unhosted wallet EDD required subset"

Operational changes required if scenario is in force:
  - Travel rule data must be collected for all transfers above threshold
  - System must support originator/beneficiary data transmission (TRISA, Sygna, etc.)
  - Unhosted wallet transfers above threshold: EDD workflow activation
```

### Scenario Template 2: Volume Cap for Significant EMT (EU MiCA)

```
Test: On how many historical calendar days would daily aggregate EMT transfer volume have exceeded EUR 200M?

Data required:
  - All EMT Transfer events (from, to, amount, timestamp) on all chains
  - EUR price feed for the EMT at each block
  - Exclusion list: mint events (from == 0x0), burn events (to == 0x0)

Query logic:
  1. For each calendar day in [12-month historical window]:
     a. Sum all Transfer event amounts where from != 0x0 AND to != 0x0
     b. Convert to EUR at daily close price
     c. If daily_volume >= 200,000,000 EUR: mark as "cap breach day"
  2. Calculate: cap_breach_days / total_days
  3. Calculate: average daily volume; 90th percentile daily volume

Projected impact:
  - Number of days per year requiring EBA notification
  - If daily cap imposed: estimated % of volume that would be delayed/blocked
  - Operational change: implement daily volume counter + circuit breaker + EBA alert system
```

### Scenario Template 3: Unhosted Wallet EDD Requirement

```
Test: What % of transfers involve unhosted wallets above the jurisdiction threshold?

Data required:
  - Transfer events (from, to, amount, timestamp)
  - VASP registry (list of known VASP-managed wallet prefixes/addresses)
  - Classification logic: address not in VASP registry = "unhosted"

Query logic:
  1. For each transfer in [12-month window]:
     a. Classify from_address and to_address as vasp_managed or unhosted
        (if address not in VASP registry database, classify as unhosted)
     b. Convert amount to jurisdiction currency
     c. If amount >= EDD_THRESHOLD AND (from.type == 'unhosted' OR to.type == 'unhosted'):
        Flag as "EDD required subset"
  2. Calculate: edd_required_count / total_count; edd_required_volume / total_volume
  3. For each flagged transfer: check if EDD record exists in KYC system — calculate "EDD compliance gap"

Operational changes:
  - EDD workflow must be triggered for flagged transfers
  - KYC system must record and link EDD evidence to wallet address
  - VASP registry must be maintained and updated (currently may not exist)
```

### Scenario Template 4: IRS Form 1099-DA Digital Asset Reporting (US)

```
Test: What is the reporting burden under 1099-DA if applied to historical customer transactions?

Data required:
  - All customer disposal events (sell, swap, transfer to non-own wallet) on-chain
  - Cost basis records (acquisition price, date, lot)
  - Customer identity data (name, SSN/EIN for US persons)
  - Price oracle data at disposal event

Query logic:
  1. For each US customer in [2024 tax year]:
     a. Identify all disposal events: Transfer to unhosted wallet; swap on DEX; sell for fiat
     b. Calculate: gross proceeds (FMV at time of disposal)
     c. Match against cost basis lots (FIFO/HIFO depending on customer election)
     d. Calculate: gain/loss per lot
  2. Count: unique 1099-DA forms required (1 per customer per broker per asset type)
  3. Estimate: data completeness (% of transactions where cost basis is known)

Projected impact:
  - Number of 1099-DA forms to generate
  - % of transactions missing cost basis data (key risk: broker may have to report gross proceeds only, no cost basis)
  - Operational change: cost basis tracking system; Form 1099-DA generation; IRS FIRE system submission
```

---

## What to Do When Data Is Missing or Unclear

| Situation | Action |
|---|---|
| No confirmed effective date for pending regulation | Still create the scenario; set `status: pending`; note that timeline is uncertain; prioritise by regulatory risk |
| Historical data is incomplete | Note data gaps in `data_requirements` section; specify what assumptions the test would need to make |
| Impact cannot be quantified without running actual simulation | Provide qualitative assessment: "Expected high impact based on X% of transfers being above threshold in recent months" — flag that full simulation is required |
| Jurisdiction has no incoming regulations in the research period | Populate with "no pending regulations found in this research period" — not a gap, just a clean state |
| Rule text is ambiguous (unclear scope) | Create two versions of the scenario: narrow interpretation and broad interpretation; flag for legal review |
