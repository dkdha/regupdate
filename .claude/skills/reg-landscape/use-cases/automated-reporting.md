# Use Case: Automated Regulatory Reporting

## Purpose

Map on-chain event types to regulatory report fields for each jurisdiction. The output enables a reporting engine to:
1. Automatically generate jurisdiction-specific reports directly from indexed on-chain data
2. Split multi-jurisdiction transactions into per-jurisdiction report records
3. Apply the correct transformation (e.g., token amount → fiat equivalent at ECB reference rate) for each report field

## Output Schema Reference

See `references/output-schemas.md` → Schema 8: Automated Reporting Schema.

---

## Transformation Logic

### Step 1: Identify All Reporting Obligations from Regulatory Analysis

From the regulatory analysis, extract every reporting obligation. For each:
- `report_name`: official name of the report
- `jurisdiction`: which regulator receives it
- `frequency`: periodic (daily/monthly/quarterly/annual) or trigger-based
- `trigger`: for trigger-based reports, the exact condition
- `deadline`: when the report must be filed
- `submission_channel`: where/how it is filed

### Step 2: Map Report Fields to On-Chain Data Sources

For each report, identify every required field and its on-chain source:

| Field Type | On-Chain Source |
|---|---|
| Transaction amount | `Transfer.value` (raw token units) |
| Fiat equivalent | `Transfer.value × price_oracle(token, timestamp)` |
| Originator identity | Off-chain KYC database join by `Transfer.from` address |
| Beneficiary identity | Off-chain KYC database join by `Transfer.to` address |
| Outstanding token supply | `ERC20.totalSupply()` at target block |
| Transaction count | `COUNT(Transfer events)` in period, excluding mint/burn |
| Wallet address | `Transfer.from` or `Transfer.to` |
| Block timestamp | `Block.timestamp` at transaction block |
| Token type/symbol | Contract metadata or token registry |

### Step 3: Define Transformations

For each field, specify:
- Raw data type (uint256 token amount, address, bytes32 hash)
- Transformation to report format (divide by decimals, convert to ISO fiat, format as date, etc.)
- Data quality check (what to do if price oracle is unavailable, or address is not in KYC database)

### Step 4: Multi-Jurisdiction Split Logic

When a single transaction triggers obligations in multiple jurisdictions:

1. **Identify all applicable jurisdictions** for the transaction (based on VASP domicile, counterparty domicile, token type)
2. **For each applicable jurisdiction**: generate a separate report record with jurisdiction-specific fields
3. **Deduplication key**: `tx_hash + jurisdiction` — prevents the same transaction appearing twice in the same jurisdiction's report
4. **Transformation differences**: same transaction may require EUR amounts (EU report), USD amounts (US report), AED amounts (UAE report)

### Step 5: Subgraph Indexing Requirements

For automated reporting, specify what on-chain events must be indexed:
- Which smart contract events to listen to
- Which fields to index for fast query
- How events map to transaction types in each report

---

## Report Templates

### MiCA EMT Monthly Report

```json
{
  "report_name": "MiCA EMT Monthly Regulatory Return",
  "jurisdiction": "EU",
  "regulator": "EBA / national NCA",
  "frequency": "monthly",
  "deadline": "15th calendar day of following month",
  "submission_channel": "EBA EUCLID portal or national NCA portal",
  "fields": [
    {
      "field_name": "outstanding_emt_amount_eur",
      "description": "Total EMT outstanding at month end, in EUR",
      "on_chain_source": "ERC20.totalSupply() at last block of the calendar month",
      "transformation": "totalSupply / 10^decimals = token amount; convert to EUR at ECB reference rate on last business day of month",
      "data_type": "decimal",
      "unit": "EUR",
      "quality_check": "if ECB rate unavailable, use previous business day rate; log substitution"
    },
    {
      "field_name": "daily_transaction_count_average",
      "description": "Average daily number of transfer transactions during the month",
      "on_chain_source": "COUNT(Transfer events) per calendar day, WHERE from != 0x0 AND to != 0x0",
      "transformation": "sum daily counts / days in month",
      "data_type": "integer"
    },
    {
      "field_name": "daily_transaction_volume_eur_average",
      "description": "Average daily aggregate transfer volume in EUR",
      "on_chain_source": "SUM(Transfer.value) per calendar day, converted to EUR at daily close price",
      "transformation": "raw token value / 10^decimals × EUR price at block timestamp; sum per day; average over month",
      "data_type": "decimal",
      "unit": "EUR"
    },
    {
      "field_name": "number_of_holders",
      "description": "Unique addresses with non-zero balance at month end",
      "on_chain_source": "Count distinct addresses with balance > 0 from ERC20 balance events or snapshot",
      "transformation": "query balance mapping at last block of month; count non-zero",
      "data_type": "integer"
    },
    {
      "field_name": "reserve_composition",
      "description": "Reserve asset breakdown by type as % of outstanding EMT",
      "on_chain_source": "Off-chain: custodian report or treasury management system",
      "transformation": "Asset type → category mapping per EBA technical standards; calculate % of total reserve per category",
      "data_type": "object"
    }
  ]
}
```

### FinCEN Currency Transaction Report (CTR) — Crypto

```json
{
  "report_name": "FinCEN CTR for Digital Asset Transactions",
  "jurisdiction": "US",
  "regulator": "FinCEN",
  "frequency": "trigger",
  "trigger": "Single transaction >= USD 10,000 OR multiple transactions same business day, same customer >= USD 10,000 (aggregation rule applies)",
  "deadline": "15 calendar days from transaction date",
  "submission_channel": "BSA E-Filing System (https://bsaefiling.fincen.treas.gov)",
  "fields": [
    {
      "field_name": "transaction_amount_usd",
      "on_chain_source": "Transfer.value at block timestamp",
      "transformation": "token_amount × USD_price_oracle(token, block_timestamp); round to 2 decimal places",
      "quality_check": "Use Chainlink or approved oracle; if unavailable, flag transaction for manual review"
    },
    {
      "field_name": "transaction_date",
      "on_chain_source": "Block.timestamp of transaction",
      "transformation": "Convert Unix timestamp to US Eastern Time date (note: day boundary must use ET for US CTR purposes)"
    },
    {
      "field_name": "person_involved_name",
      "on_chain_source": "Off-chain KYC: JOIN wallet address to customer record by Transfer.from or Transfer.to",
      "transformation": "Return full legal name from KYC record; if no KYC record for address, flag for manual intervention"
    },
    {
      "field_name": "person_involved_dob",
      "on_chain_source": "Off-chain KYC database",
      "transformation": "Date of birth from KYC record; format MM/DD/YYYY"
    },
    {
      "field_name": "transaction_type",
      "on_chain_source": "Transfer event context (is this a withdrawal to external, a purchase, a swap?)",
      "transformation": "Classify: Deposit (token received from external); Withdrawal (token sent to external); Exchange (swap event)"
    }
  ],
  "aggregation_logic": "If same customer sends multiple transactions on same calendar day (ET timezone), sum amounts. If aggregate >= USD 10,000, file single CTR covering all transactions."
}
```

### FinCEN Travel Rule Record

```json
{
  "report_name": "FinCEN Travel Rule — Transmittal Order Record",
  "jurisdiction": "US",
  "regulator": "FinCEN",
  "frequency": "per qualifying transfer (>= USD 3,000)",
  "trigger": "Transfer.amount_usd >= 3,000 AND (from.is_msb_customer OR to.is_msb_customer)",
  "fields": [
    {
      "field_name": "transmittor_name",
      "on_chain_source": "Off-chain KYC: Transfer.from → customer name"
    },
    {
      "field_name": "transmittor_account",
      "on_chain_source": "Transfer.from (wallet address)"
    },
    {
      "field_name": "transmittor_address",
      "on_chain_source": "Off-chain KYC: registered address"
    },
    {
      "field_name": "amount_and_currency",
      "on_chain_source": "Transfer.value in token + USD equivalent"
    },
    {
      "field_name": "recipient_name",
      "on_chain_source": "Off-chain KYC: Transfer.to → customer name (if managed wallet) OR beneficiary data from travel rule protocol message (TRISA)"
    },
    {
      "field_name": "recipient_account",
      "on_chain_source": "Transfer.to (wallet address)"
    }
  ]
}
```

### MAS Technology Risk Management (TRM) Incident Report

```json
{
  "report_name": "MAS TRM ICT/Cybersecurity Incident Report",
  "jurisdiction": "SG",
  "regulator": "MAS",
  "frequency": "trigger",
  "trigger": "Technology or cybersecurity incident materially affecting digital payment token services",
  "deadline": "Initial notification: within 1 hour of discovery; Interim report: within 24 hours; Final report: within 14 calendar days",
  "submission_channel": "MAS ACES portal",
  "fields": [
    {
      "field_name": "incident_discovery_time",
      "on_chain_source": "System monitoring alert timestamp; or block timestamp if on-chain event triggered incident detection"
    },
    {
      "field_name": "incident_type",
      "on_chain_source": "Incident classification system: smart contract exploit, key compromise, front-end attack, oracle manipulation, etc."
    },
    {
      "field_name": "affected_services",
      "on_chain_source": "List of affected DPT services: trading, custody, transfer, stablecoin issuance"
    },
    {
      "field_name": "customer_impact",
      "on_chain_source": "Number of customers affected; USD value of assets at risk or inaccessible"
    }
  ]
}
```

---

## Multi-Jurisdiction Split Logic — Examples

### Example: EUR stablecoin transfer from EU customer to SG customer

**Triggering jurisdictions**: EU (Transfer of Funds Regulation), SG (MAS travel rule)

```json
{
  "tx_hash": "0xabc...",
  "split_records": [
    {
      "jurisdiction": "EU",
      "report": "Transfer of Funds Regulation record",
      "originator": { "name": "EU customer name", "wallet": "0xfrom" },
      "beneficiary": { "name": "SG customer name", "wallet": "0xto" },
      "amount_local": "50000 EUR",
      "deduplication_key": "0xabc-EU"
    },
    {
      "jurisdiction": "SG",
      "report": "MAS travel rule record",
      "originator": { "name": "EU customer name", "wallet": "0xfrom" },
      "beneficiary": { "name": "SG customer name", "wallet": "0xto" },
      "amount_local": "72500 SGD",
      "deduplication_key": "0xabc-SG"
    }
  ]
}
```

---

## Subgraph Index Requirements

Events that must be indexed for all automated reports:

```json
[
  {
    "event": "Transfer(address indexed from, address indexed to, uint256 value)",
    "index_fields": ["from", "to", "value", "blockNumber", "blockTimestamp", "transactionHash", "logIndex"],
    "used_by": ["MiCA EMT Monthly", "FinCEN CTR", "FinCEN Travel Rule", "MAS travel rule", "VARA travel rule"]
  },
  {
    "event": "Mint/Burn detection (Transfer from/to 0x0)",
    "index_fields": ["to_or_from_null", "value", "blockTimestamp"],
    "used_by": ["MiCA EMT outstanding supply calculation", "reserve attestation"]
  }
]
```

---

## What to Do When Data Is Missing or Unclear

| Situation | Action |
|---|---|
| On-chain data does not contain a required report field | Flag as `"off_chain_dependency"` in the field's on_chain_source; specify exactly what off-chain database is needed |
| Price oracle unavailable at historical timestamp | Specify fallback: previous available price; log substitution; if gap > 24 hours, flag for manual review |
| KYC record missing for wallet address | Output field as `"UNKNOWN — manual review required"`; flag transaction for compliance team; do not suppress the transaction from reporting |
| Regulation text does not define exact report format | Use FATF/FSB baseline as reference; note that official form is not yet published |
| Same event triggers different report types in same jurisdiction | Create separate records, one per report type; use same tx_hash as link |
