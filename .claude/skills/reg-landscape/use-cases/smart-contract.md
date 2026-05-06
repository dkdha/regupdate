# Use Case: Smart Contract Policy Engine

## Purpose

Transform regulatory rules into versioned, on-chain parameter sets that a smart contract policy engine can consume. The output defines access control tiers, transfer restrictions, reporting event triggers, and audit role grants — expressed as structured rules that can be encoded into or alongside smart contracts.

## Output Schema Reference

See `references/output-schemas.md` → Schema 3: Smart Contract Policy Engine Schema.

---

## Transformation Logic

### Step 1: Extract Rule-Eligible Dimensions

From the regulatory analysis, identify claims that can be expressed as a smart contract condition → action pair:

| Dimension | Extractable Rules |
|---|---|
| AML/KYC | Travel rule threshold → require_originator_data; sanctions screening → block_transfer; CDD tier → access_level |
| Licensing | Restricted activities → require_licence_check; investor type → access_gate |
| Capital | Reserve requirement → check_reserve_ratio; liquidity buffer → circuit_breaker |
| Reporting | Transaction threshold → emit_report_event; large transfer → flag_for_sar |
| Asset designation | Restricted asset types → whitelist/blacklist_token; accepted VA list → token_registry_check |
| Ownership rights | Custody rules → segregation_flag; insolvency protection → ring_fence |

### Step 2: Express Rules in Standard Form

Each rule must have:
- `rule_id`: `<JURISDICTION>-<REGULATOR>-<SEQUENCE>` (e.g., `EU-ESMA-001`)
- `jurisdiction`: ISO 3166-1 alpha-2 or region code
- `dimension`: which of the 8 dimensions this comes from
- `rule_type`: category from the access_control/transfer/reporting/reserve taxonomy
- `condition`: expressed in pseudocode (e.g., `transfer.amount_usd >= 1000 AND transfer.to.type == 'unhosted_wallet'`)
- `action`: what the contract should do (`require_kyc_level_2`, `block`, `report`, `flag`, `emit_event`)
- `value` + `unit`: the threshold values
- `effective_date`: ISO8601; for pending rules, mark `pending: true` and include `pending_effective_date`
- `source`: primary source URL

### Step 3: Build Access Control Tiers

Define tiered access model based on combined AML/KYC + licensing rules:

```
TIER_0: BLOCKED
  Condition: wallet on sanctions list (OFAC SDN, EU, UN, local)
  Actions: none permitted

TIER_1: BASIC_KYC  
  Condition: identity verified (name + ID); no source of funds check
  Actions: read-only, small transfers below travel rule threshold

TIER_2: FULL_KYC
  Condition: full CDD including source of funds; beneficial ownership verified
  Actions: standard transfers, custody access, redemption

TIER_3: INSTITUTIONAL_EDD
  Condition: enhanced due diligence complete; AML monitoring active
  Actions: large transfers, cross-border, institutional redemption

TIER_REGULATOR: AUDIT_ACCESS
  Condition: verified regulator address (VARA, DFSA, FSRA, FCA, SEC, etc.)
  Actions: read-only access to transaction history, KYC tier, balance; cannot transfer
```

### Step 4: Version and Publish

- Assign `rule_set_version` (semver: major = breaking change in condition logic; minor = new rule added; patch = threshold update)
- Set `effective_from` to when the most recent rule in the set became in force
- Set `next_review_date` to the earlier of: (a) 90 days from snapshot date, or (b) the date of the earliest pending rule's `pending_effective_date`
- `change_log` should list: rule added, rule removed, threshold changed, new jurisdiction added

---

## Worked Examples

### Example 1: UAE Stablecoin Travel Rule

**Input (from regulatory analysis):**
VARA rules require originator and beneficiary information for transfers ≥ AED 3,500. Enhanced monitoring for unhosted wallets.

**Output rule:**
```json
{
  "rule_id": "UAE-VARA-AML-001",
  "jurisdiction": "UAE",
  "regulator": "VARA",
  "dimension": "aml_kyc",
  "rule_type": "transfer_restriction",
  "condition": "transfer.amount_aed >= 3500",
  "action": "require_travel_rule_data",
  "value": "3500",
  "unit": "AED",
  "description": "VARA travel rule: transfers >= AED 3,500 require originator and beneficiary data",
  "effective_date": "2023-03-07",
  "pending": false,
  "source": "https://varaae.gov.ae/regulations"
}
```

### Example 2: EU MiCA Significant EMT Volume Alert

**Input (from regulatory analysis):**
EBA may impose daily transfer cap on significant EMT issuers (>10M token holders or >EUR 5B outstanding).

**Output rule:**
```json
{
  "rule_id": "EU-EBA-EMT-001",
  "jurisdiction": "EU",
  "regulator": "EBA",
  "dimension": "capital_liquidity",
  "rule_type": "reporting_trigger",
  "condition": "daily_total_transfer_volume_eur >= 150000000",
  "action": "emit_volume_alert_event AND notify_eba",
  "value": "150000000",
  "unit": "EUR",
  "description": "Pre-emptive alert: approaching significant EMT daily cap threshold (EUR 200M); notify EBA and operations team",
  "effective_date": "2024-12-30",
  "pending": false,
  "source": "https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32023R1114"
}
```

### Example 3: OFAC Sanctions Block (All Jurisdictions)

**Input (from regulatory analysis):**
All jurisdictions require screening against OFAC SDN list for USD-related transactions. UAE also requires local UAE sanctions list.

**Output rule:**
```json
{
  "rule_id": "GLOBAL-OFAC-001",
  "jurisdiction": "ALL",
  "regulator": "OFAC",
  "dimension": "aml_kyc",
  "rule_type": "access_control",
  "condition": "wallet.address IN sanctions_list.ofac_sdn OR wallet.address IN sanctions_list.un_sc",
  "action": "block AND freeze AND report_to_ofac_within_10_days",
  "value": null,
  "unit": null,
  "description": "Block all interactions with OFAC SDN listed addresses; freeze assets; report to OFAC",
  "effective_date": "2022-08-08",
  "pending": false,
  "source": "https://ofac.treasury.gov/specially-designated-nationals-and-blocked-persons-list-sdn-human-readable-lists"
}
```

---

## What to Do When Data Is Missing or Unclear

| Situation | Action |
|---|---|
| No explicit threshold found for a rule | Use FATF standard as fallback (USD/EUR 1,000 for travel rule); note in rule description: `"fallback: FATF R.16 standard; verify jurisdiction-specific threshold"` |
| Rule is in pending legislation | Include rule with `pending: true` and `pending_effective_date`; mark `value` with `[PROPOSED]` prefix |
| Jurisdiction conflict (same rule has different thresholds) | Create one rule per jurisdiction; note in cross_border_conflicts section |
| Regulatory silence (dimension not regulated) | Do not create a rule for that dimension; note in gap_analysis; mark access tier as unrestricted for that dimension |
| Source is > 90 days old | Add `"potentially_stale": true` to the rule; note in sources manifest |
