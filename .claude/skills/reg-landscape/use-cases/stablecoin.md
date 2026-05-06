# Use Case: Stablecoin Design

## Purpose

Extract regulatory requirements relevant to designing and operating a stablecoin issuance programme. The output provides a matrix of capital requirements, reserve composition rules, redemption obligations, cross-border transfer restrictions, and ongoing reporting/audit obligations — organised by jurisdiction.

## Output Schema Reference

See `references/output-schemas.md` → Schema 4: Stablecoin Design Schema.

---

## Transformation Logic

### Step 1: Classify the Stablecoin Type

Using `references/asset-taxonomy.md`, classify the stablecoin under each jurisdiction:

| Stablecoin Type | EU Classification | US Classification | UAE | SG | JP |
|---|---|---|---|---|---|
| Fiat-backed, single currency | E-Money Token (MiCA Title IV) | Payment stablecoin (GENIUS Act) | Fiat-Referenced VA (VARA) | Single-Currency Stablecoin (MAS) | Electronic Payment Instrument (PSA) |
| Multi-asset backed | Asset-Referenced Token (MiCA Title III) | [Unclear — GENIUS Act may not cover] | Virtual Asset (VARA) | Capital Markets Product (risk) | [Case by case] |
| Algorithmic | ART (if reserve exists) / prohibited (if no reserve) | High securities risk (SEC) | High-risk; VARA case-by-case | Not DPT; likely unregulated or CMP | Prohibited (PSA Amendment) |

### Step 2: Extract Issuer Requirements by Jurisdiction

For each jurisdiction, extract:
1. Who is permitted to issue (bank, EMI, dedicated licence, trust company)
2. Minimum paid-up capital
3. Corporate structure requirements
4. Initial and ongoing licence fees

### Step 3: Map Reserve Requirements

For each jurisdiction, extract all reserve-related rules:
- Reserve ratio (1:1, 100%, 105%)
- Eligible reserve asset types (government bonds, bank deposits, money market funds)
- Concentration limits per asset type
- Segregation requirements (trust, custodian, ring-fenced account)
- Valuation frequency
- Who holds custody (independent custodian, licensed bank)

### Step 4: Map Redemption Rules

For each jurisdiction:
- Is par value redemption guaranteed by law?
- What is the redemption window (T+0, T+1, T+5)?
- Is retail redemption mandatory?
- Minimum redemption amounts
- What happens in stress/wind-down scenarios?

### Step 5: Map Cross-Border Transfer Restrictions

Identify any restrictions on:
- Moving the stablecoin across jurisdictions (licensing requirements in destination jurisdiction)
- Travel rule obligations for cross-border transfers (threshold, data required)
- Capital controls that may restrict conversion back to fiat
- Restrictions on offering to retail vs institutional investors

### Step 6: Identify Ongoing Compliance Obligations

- Reserve attestation frequency and format
- Regulator reporting obligations
- Public disclosure requirements
- External audit obligations
- Capital adequacy ongoing monitoring

---

## Worked Examples

### Example 1: EUR-Denominated Stablecoin — EU Requirements (MiCA EMT)

**From regulatory analysis:**
EUR-denominated fiat-backed stablecoin = EMT under MiCA Title IV.

**Output excerpt:**
```json
{
  "issuer_requirements": {
    "EU": {
      "licence_required": "Credit Institution (bank licence) or E-Money Institution (EMI) authorisation under Payment Institution Directive",
      "eligible_issuers": ["authorised credit institution", "authorised e-money institution"],
      "corporate_structure": "EU-incorporated legal entity; third-country branches cannot issue EMT for EU customers",
      "minimum_capital": "Standard EMI own funds (PSD2); typically EUR 350,000–EUR 1,250,000 depending on payment volume",
      "initial_licence_fee": "Varies by member state NCA (EUR 5,000–50,000)",
      "annual_fee": "Variable; proportional to EMT outstanding"
    }
  },
  "reserve_requirements": {
    "EU": {
      "reserve_ratio": "100% (1:1)",
      "eligible_reserve_assets": [
        { "asset_type": "deposits at authorised credit institutions", "max_pct": 30, "notes": "30% limit for significant EMT issuers" },
        { "asset_type": "government bonds (sovereign debt of EUR or pegged currency)", "max_pct": 70, "notes": "High-quality, liquid" },
        { "asset_type": "money market funds (UCITS MMF)", "max_pct": 100, "notes": "Only public debt CNAV or LVNAV" }
      ],
      "segregation_required": true,
      "custody_requirement": "Independent credit institution; not issuer's own balance sheet",
      "valuation_frequency": "daily",
      "concentration_limits": "No single issuer of reserve asset > 30% for significant EMT"
    }
  }
}
```

### Example 2: AED-Pegged Stablecoin — UAE Requirements

**From regulatory analysis:**
AED-pegged stablecoin = Payment Token under CBUAE Payment Token Services Regulation.

**Output excerpt:**
```json
{
  "issuer_requirements": {
    "UAE": {
      "licence_required": "CBUAE Payment Token Services Licence (for AED-pegged stablecoins targeting UAE residents)",
      "eligible_issuers": ["licensed UAE bank", "CBUAE-approved non-bank payment token issuer"],
      "corporate_structure": "UAE-incorporated entity; physical presence in UAE required",
      "minimum_capital": "AED 1,000,000+ (CBUAE determination)",
      "initial_licence_fee": "CBUAE fee schedule (verify live)",
      "annual_fee": "Variable"
    }
  },
  "reserve_requirements": {
    "UAE": {
      "reserve_ratio": "100% (1:1 AED)",
      "eligible_reserve_assets": [
        { "asset_type": "UAE government bonds / T-bills", "max_pct": 100 },
        { "asset_type": "Deposits at UAE licensed banks", "max_pct": 50 }
      ],
      "segregation_required": true,
      "custody_requirement": "CBUAE-approved custodian or licensed UAE bank",
      "valuation_frequency": "daily"
    }
  }
}
```

### Example 3: Cross-Border Conflict — EUR EMT Distributed in US

**From regulatory analysis:**
EU EMT issuer distributing to US customers.

**Cross-border conflict output:**
```json
{
  "issue": "EUR EMT issued under MiCA (EMI licence) offered to US retail customers: MiCA imposes 1:1 EUR reserve + EBA supervision; US GENIUS Act (when in force) would require payment stablecoin from US-approved issuer only for US-directed offers; current state = no federal stablecoin framework, but SEC may assert securities jurisdiction for unregistered offerings to US retail",
  "jurisdictions": ["EU", "US"],
  "asset_types": ["stablecoin_fiat"],
  "operational_impact": "Dual compliance cost: EU EMI licence + US broker-dealer or Reg D/S filing; US retail distribution likely requires GENIUS Act compliance from 2026",
  "recommended_approach": "Restrict US distribution to professional/accredited investors until GENIUS Act implementing rules are final; structure US distribution through licensed US financial institution"
}
```

---

## What to Do When Data Is Missing or Unclear

| Situation | Action |
|---|---|
| Stablecoin regulation is pending (no in-force rules) | Document the pending instrument; use current closest analog (e.g., e-money rules for fiat-backed stablecoins); flag as gap in gap_analysis |
| Reserve ratio not specified | Use FATF/FSB recommendation (1:1 minimum) as industry benchmark; note as `"regulatory_silence — FSB recommendation applied"` |
| Redemption window not specified | Default to T+5 for disclosure purposes; note regulatory silence |
| Cross-border restriction unclear | Flag as cross_border_conflict; recommend legal opinion; do not assume permitted |
| Algorithmic stablecoin | Flag as high risk in all jurisdictions; note EU prohibition under MiCA ART rules; recommend avoiding or seeking specific regulatory guidance |
