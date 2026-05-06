# Use Case: Tokenisation

## Purpose

Map the regulatory pathway for designing tokenised financial products and infrastructure. The output provides a decision tree showing which licences, registration exemptions, prospectus requirements, trading venue options, settlement rules, and custody obligations apply to a specific tokenised asset class in each jurisdiction.

## Output Schema Reference

See `references/output-schemas.md` → Schema 5: Tokenisation Schema.

---

## Transformation Logic

### Step 1: Identify Asset Class and Tokenisation Method

Determine what is being tokenised and how:
- **Asset class**: equity, bond/note, real estate, fund/ETF, commodity, trade receivable, infrastructure project, art
- **Token structure**: full on-chain issuance (native token) vs. tokenised wrapper vs. receipt/certificate
- **Investor access**: retail vs. professional/qualified investors
- **Geography of offer**: single jurisdiction vs. cross-border

### Step 2: Determine Regulatory Classification per Jurisdiction

Using `references/asset-taxonomy.md`:
- Does tokenisation of this asset change its regulatory classification?
- Most jurisdictions: the underlying asset nature determines classification, not the tokenisation wrapper
- Key exception: FATF / some jurisdictions may treat the token as a VA even if the underlying is a regulated security

### Step 3: Map Licensing and Registration Requirements

For each jurisdiction:

**Issuer obligations:**
- Prospectus or offering document required? (threshold, exemptions)
- Must issuer be licenced? (dealer, transfer agent, issuer registration)
- Are there investor eligibility restrictions (accredited/professional only)?

**Trading venue obligations:**
- Can the tokenised asset trade on a traditional regulated market?
- Is there a DLT-specific pilot regime or sandbox? (EU DLT Pilot Regime, ADGM sandbox, MAS Project Guardian)
- What licence does the venue operator require?

**Settlement and finality:**
- Is on-chain settlement recognised as final in this jurisdiction?
- What DvP (delivery vs. payment) mechanism is available?
- Does the jurisdiction have a recognised CBDC or tokenised bank money for DvP settlement?

**Custody:**
- Who can custody the tokenised security?
- Are there segregation requirements?
- Does the custodian need a specific additional licence for tokenised assets?

### Step 4: Build Decision Tree

Express findings as a decision tree: jurisdiction × asset class × investor type → required pathway.

### Step 5: Identify Gaps and Risks

- Jurisdictions where tokenised assets fall into regulatory grey areas
- Cross-border risks (token issued in one jurisdiction may need registration in another)
- Smart contract and finality risks (legal uncertainty around on-chain settlement)

---

## Worked Examples

### Example 1: Tokenised Corporate Bond — EU Pathway

**Input**: Issuer tokenising a EUR-denominated corporate bond on a public blockchain; offering to EU professional investors.

**Output decision tree (EU):**
```json
{
  "asset_class": "bond",
  "jurisdiction": "EU",
  "regulatory_classification": "Financial instrument (transferable security) under MiFID II Annex I Section C; tokenisation does not change classification",
  "registration_required": true,
  "exemptions_available": [
    {
      "exemption_name": "Prospectus Regulation exemption — EUR 8M threshold",
      "conditions": ["Total offer size < EUR 8M in 12 months"],
      "investor_cap": null,
      "amount_cap": "EUR 8,000,000"
    },
    {
      "exemption_name": "Professional investor exemption",
      "conditions": ["Offer exclusively to qualified investors (MiFID II definition)"],
      "investor_cap": null,
      "amount_cap": null
    }
  ],
  "trading_venue": {
    "venue_type": "DLT Pilot Regime MTF/SS",
    "licence_required": "EU DLT Pilot Regime authorisation (Reg 2022/858); pilot market operator applies to NCA",
    "dlt_specific_regime": "EU DLT Pilot Regime — exemptions from MiFID settlement requirements for DLT-based trading and settlement systems; maximum EUR 6B market cap per venue"
  },
  "settlement": {
    "on_chain_settlement_permitted": true,
    "delivery_vs_payment": "DLT Pilot Regime: DLT SS can perform settlement in-house; DvP using tokenised cash or CBDC acceptable",
    "settlement_finality": "Settlement finality law (EU) applies; need jurisdiction confirmation that on-chain delivery constitutes final settlement"
  },
  "custody": {
    "custody_requirement": "Investment firm authorised for custody (MiFID II Article 2) or credit institution; specific DLT asset custody guidance from ESMA",
    "segregation": "Client financial instruments must be segregated from firm assets"
  },
  "investor_eligibility": {
    "retail_permitted": false,
    "professional_only": true,
    "conditions": ["Must qualify as MiFID II professional client or eligible counterparty"]
  }
}
```

### Example 2: Tokenised Real Estate — Singapore Pathway

**Input**: Singapore SPV tokenising commercial real estate; fractional ownership tokens sold to retail investors in Singapore.

**Output:**
```json
{
  "asset_class": "real_estate",
  "jurisdiction": "SG",
  "regulatory_classification": "Likely: units in a collective investment scheme (CIS) under SFA s.2(1) if investors pool funds and do not manage the property; OR digital tokens representing beneficial interest",
  "registration_required": true,
  "exemptions_available": [
    {
      "exemption_name": "Small offer exemption",
      "conditions": ["Total raised < SGD 5M in 12 months", "No more than 50 investors"],
      "amount_cap": "SGD 5,000,000"
    }
  ],
  "trading_venue": {
    "venue_type": "Recognised Market Operator (RMO) or exempt market operator",
    "licence_required": "MAS RMO licence for secondary trading platform"
  },
  "investor_eligibility": {
    "retail_permitted": true,
    "conditions": ["CIS must be registered or authorised by MAS for retail offer; enhanced disclosure required"]
  }
}
```

### Example 3: Tokenised US Treasury — Cross-Border Offer

**Input**: US Treasury bonds tokenised on Ethereum; offered to SG institutional investors.

**Cross-border analysis:**
```json
{
  "issue": "US Treasury tokenised bonds: US = securities (SEC); SG = capital markets product (SFA); EU = transferable security (MiFID II). Offering to SG institutions: SFA CMS licence required for distributor in SG; US Reg S exemption available for offshore sales; EU: no prospectus required for institutional-only offer",
  "recommended_approach": "US issuer uses Reg S to offer offshore; SG distributor obtains CMS (dealing) licence; EU institutional offer under professional investor exemption"
}
```

---

## What to Do When Data Is Missing or Unclear

| Situation | Action |
|---|---|
| Tokenised asset has no clear regulatory classification | Apply the "substance over form" principle: what does the token represent economically? Map to closest traditional asset class. Flag as unclear in asset_designation status field. |
| Settlement finality for on-chain transfers not legally recognised | Note as gap; recommend legal opinion; flag as operational_risk = high in gap_analysis |
| No DLT-specific regime exists | Identify which existing traditional framework applies by analogy; note the legal uncertainty |
| Retail access unclear | Default to professional-investor-only assumption; note in investor_eligibility |
| Smart contract enforceability uncertain | Note jurisdiction position; recommend contractual fallback (off-chain SPA or subscription agreement) |
