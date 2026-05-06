# Output Schemas

JSON schemas for all outputs produced by the `/reg-landscape` skill. Every output begins with a snapshot metadata header and ends with a sources manifest. The use-case-specific body varies per schema below.

---

## 1. Snapshot Metadata Header (all outputs)

```json
{
  "schema_version": "1.0",
  "snapshot_date": "YYYY-MM-DD",
  "jurisdictions": ["UAE", "EU"],
  "asset_types": ["stablecoin"],
  "use_case": "landscape",
  "research_duration_approx_mins": 0,
  "completeness_scores": {
    "UAE": { "dimensions_covered": 7, "dimensions_total": 8, "score_pct": 87 },
    "EU":  { "dimensions_covered": 8, "dimensions_total": 8, "score_pct": 100 }
  }
}
```

---

## 2. Landscape Report Schema (`use_case: "landscape"`)

Full regulatory mapping across all 8 dimensions.

```json
{
  "metadata": { "<<snapshot_metadata_header>>": true },
  "coverage": {
    "<JURISDICTION>": {
      "licensing": {
        "status": "regulated | unregulated | pending | unclear",
        "summary": "narrative string",
        "licences": [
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
            "passporting": "",
            "sources": [{ "url": "", "retrieved": "", "type": "primary" }]
          }
        ]
      },
      "reporting": {
        "status": "regulated | unregulated | pending | unclear",
        "summary": "",
        "requirements": [
          {
            "report_name": "",
            "frequency": "daily | monthly | quarterly | annual | trigger",
            "trigger_events": [],
            "format": "",
            "submission_channel": "",
            "deadline": "",
            "public_disclosure": false,
            "sources": []
          }
        ]
      },
      "taxation": {
        "status": "regulated | unregulated | pending | unclear",
        "summary": "",
        "asset_classification_tax": "",
        "taxable_events": [],
        "rates": {},
        "exemptions": [],
        "defi_treatment": "",
        "sources": []
      },
      "asset_designation": {
        "status": "regulated | unregulated | pending | unclear",
        "summary": "",
        "classification": "",
        "classification_framework": "",
        "public_approved_list": false,
        "approved_list_url": "",
        "unclassified_treatment": "",
        "sources": []
      },
      "ownership_rights": {
        "status": "regulated | unregulated | pending | unclear",
        "summary": "",
        "property_rights_recognised": false,
        "legal_basis": "",
        "custody_rules": "",
        "insolvency_treatment": "",
        "smart_contract_enforceability": "",
        "sources": []
      },
      "capital_liquidity": {
        "status": "regulated | unregulated | pending | unclear",
        "summary": "",
        "minimum_capital_by_licence": {},
        "ongoing_own_funds": "",
        "reserve_assets": {
          "required_for": [],
          "eligible_assets": [],
          "segregation": "",
          "custody_requirement": "",
          "valuation_frequency": ""
        },
        "stress_testing": false,
        "wind_down_plan": false,
        "sources": []
      },
      "aml_kyc": {
        "status": "regulated | unregulated | pending | unclear",
        "summary": "",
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
        "record_retention_years": 0,
        "unhosted_wallet_rules": "",
        "sources": []
      },
      "stakeholders": {
        "summary": "",
        "primary_regulator": {
          "name": "",
          "acronym": "",
          "url": "",
          "role": "",
          "enforcement_powers": [],
          "max_penalty": ""
        },
        "secondary_regulators": [],
        "aml_supervisor": { "name": "", "acronym": "", "url": "" },
        "sources": []
      }
    }
  },
  "gap_analysis": {
    "<JURISDICTION>": [
      {
        "dimension": "",
        "gap": "description of what is not yet regulated",
        "operational_risk": "high | medium | low",
        "pending_instrument": "name of draft bill/consultation if known",
        "expected_effective_date": "YYYY-MM-DD or null"
      }
    ]
  },
  "cross_border_conflicts": [
    {
      "issue": "description of the conflict",
      "jurisdictions": [],
      "asset_types": [],
      "operational_impact": "",
      "recommended_approach": ""
    }
  ],
  "sources_manifest": [
    {
      "url": "",
      "retrieved": "YYYY-MM-DD",
      "http_status": 200,
      "type": "primary | secondary | specialist_media | academic",
      "jurisdiction": "",
      "dimension": "",
      "potentially_stale": false
    }
  ]
}
```

---

## 3. Smart Contract Policy Engine Schema (`use_case: "smart-contract"`)

Translates regulatory rules into versioned parameter sets for on-chain policy engines.

```json
{
  "metadata": { "<<snapshot_metadata_header>>": true },
  "rule_set_id": "reg-<jurisdiction>-<asset>-<YYYY-MM-DD>",
  "rule_set_version": "1.0.0",
  "effective_from": "YYYY-MM-DD",
  "rules": [
    {
      "rule_id": "UAE-VARA-001",
      "jurisdiction": "UAE",
      "regulator": "VARA",
      "dimension": "aml_kyc | licensing | capital | reporting | asset_designation",
      "rule_type": "access_control | transfer_restriction | reporting_trigger | reserve_check | kyc_gate | sanctions_screen",
      "condition": "transfer.amount >= 3500 AND transfer.currency == 'AED'",
      "action": "require_kyc_level_2 | block | report | flag",
      "value": "3500",
      "unit": "AED",
      "description": "VARA travel rule: transfers >= AED 3,500 require beneficiary/originator data",
      "effective_date": "YYYY-MM-DD",
      "pending": false,
      "source": "https://varaae.gov.ae/regulations",
      "source_type": "primary"
    }
  ],
  "access_control_tiers": [
    {
      "tier": "TIER_0",
      "name": "Blocked",
      "description": "Address on OFAC SDN, VARA blacklist, or sanctions list",
      "allowed_actions": []
    },
    {
      "tier": "TIER_1",
      "name": "Basic KYC",
      "description": "Identity verified (name, DOB, address); no BO verification",
      "allowed_actions": ["transfer_below_threshold", "view_balance"]
    },
    {
      "tier": "TIER_2",
      "name": "Full KYC",
      "description": "Full CDD including source of funds; BO identified",
      "allowed_actions": ["transfer", "redeem", "collateralise"]
    },
    {
      "tier": "TIER_3",
      "name": "Institutional / EDD",
      "description": "Enhanced due diligence; AML monitoring active",
      "allowed_actions": ["large_transfer", "institutional_redemption", "audit_access"]
    }
  ],
  "audit_access": {
    "roles_with_access": ["VARA", "DFSA", "CBUAE"],
    "data_fields_accessible": ["transaction_history", "kyc_tier", "balance"],
    "access_mechanism": "read-only on-chain audit function"
  },
  "versioning": {
    "previous_version": null,
    "change_log": [],
    "next_review_date": "YYYY-MM-DD"
  },
  "sources_manifest": []
}
```

---

## 4. Stablecoin Design Schema (`use_case: "stablecoin"`)

Capital, reserve, licensing, and cross-border requirements for stablecoin issuers.

```json
{
  "metadata": { "<<snapshot_metadata_header>>": true },
  "issuer_requirements": {
    "<JURISDICTION>": {
      "licence_required": "",
      "eligible_issuers": ["bank", "e-money institution", "dedicated stablecoin issuer licence"],
      "corporate_structure": "",
      "minimum_capital": "",
      "initial_licence_fee": "",
      "annual_fee": ""
    }
  },
  "reserve_requirements": {
    "<JURISDICTION>": {
      "reserve_ratio": "1:1 | 100% | 105%",
      "eligible_reserve_assets": [
        { "asset_type": "government bonds", "max_pct": 100, "maturity_limit": "", "issuer_quality": "" },
        { "asset_type": "bank deposits", "max_pct": 30, "credit_quality": "" }
      ],
      "segregation_required": true,
      "custody_requirement": "independent custodian",
      "valuation_frequency": "daily",
      "concentration_limits": "",
      "sources": []
    }
  },
  "redemption_rules": {
    "<JURISDICTION>": {
      "redemption_at_par": true,
      "redemption_window": "immediate | T+1 | T+5",
      "minimum_redemption_amount": "",
      "retail_redemption_required": true,
      "sources": []
    }
  },
  "cross_border_transfer": {
    "restrictions": [
      {
        "from_jurisdiction": "",
        "to_jurisdiction": "",
        "restriction_type": "travel_rule | sanctions | capital_controls | licence_required",
        "threshold": "",
        "action_required": "",
        "sources": []
      }
    ]
  },
  "reporting": {
    "<JURISDICTION>": {
      "reserve_attestation_frequency": "monthly | quarterly",
      "attestation_by": "auditor | trustee | issuer",
      "public_disclosure": true,
      "regulator_reporting_frequency": "",
      "sources": []
    }
  },
  "capital_requirements": {
    "<JURISDICTION>": {
      "own_funds": "",
      "stress_test_required": false,
      "wind_down_plan": false,
      "sources": []
    }
  },
  "gap_analysis": {},
  "sources_manifest": []
}
```

---

## 5. Tokenisation Schema (`use_case: "tokenisation"`)

Regulatory pathway for tokenised financial products and infrastructure.

```json
{
  "metadata": { "<<snapshot_metadata_header>>": true },
  "asset_class": "equity | bond | fund | real_estate | commodity | other",
  "pathway_by_jurisdiction": {
    "<JURISDICTION>": {
      "regulatory_classification": "",
      "registration_required": true,
      "exemptions_available": [
        { "exemption_name": "", "conditions": [], "investor_cap": "", "amount_cap": "" }
      ],
      "prospectus_requirement": true,
      "prospectus_exemptions": [],
      "trading_venue": {
        "venue_type": "regulated market | MTF | ATS | OTC",
        "licence_required": "",
        "dlt_specific_regime": "",
        "sources": []
      },
      "settlement": {
        "on_chain_settlement_permitted": true,
        "delivery_vs_payment": "",
        "settlement_finality": "",
        "sources": []
      },
      "custody": {
        "custody_requirement": "",
        "segregation": "",
        "sources": []
      },
      "investor_eligibility": {
        "retail_permitted": false,
        "professional_only": true,
        "conditions": []
      },
      "sources": []
    }
  },
  "gap_analysis": {},
  "sources_manifest": []
}
```

---

## 6. Transaction Monitoring Schema (`use_case: "tx-monitoring"`)

Rules for on-chain transaction scrutiny and regulatory drift detection.

```json
{
  "metadata": { "<<snapshot_metadata_header>>": true },
  "monitoring_rules": [
    {
      "rule_id": "MON-UAE-001",
      "jurisdiction": "UAE",
      "regulator": "VARA",
      "rule_type": "large_transaction | travel_rule | sanctions | sar | pattern | drift_alert",
      "trigger_condition": "transfer.amount_usd >= 10000",
      "reporting_obligation": "file STR with UAEFIU within 5 business days",
      "deadline_hours": 120,
      "effective_date": "YYYY-MM-DD",
      "pending": false,
      "pending_effective_date": null,
      "source": "",
      "source_type": "primary"
    }
  ],
  "drift_detection": [
    {
      "incoming_regulation": "MiCA transfer limits for significant EMT",
      "jurisdiction": "EU",
      "expected_effective_date": "YYYY-MM-DD",
      "impacted_transaction_types": ["EMT transfer", "large value stablecoin payment"],
      "current_behaviour": "no transfer limit",
      "future_behaviour": "EBA may impose 200M EUR/day cap for significant EMT",
      "drift_metric": "daily_volume_above_threshold",
      "monitoring_recommendation": "track daily transfer volume per EMT; alert if approaching 200M EUR",
      "source": ""
    }
  ],
  "sanctions_lists": [
    {
      "list_name": "OFAC SDN",
      "jurisdiction": "US",
      "url": "https://ofac.treasury.gov/specially-designated-nationals-and-blocked-persons-list-sdn-human-readable-lists",
      "update_frequency": "real-time",
      "applies_to_all_jurisdictions": true
    },
    {
      "list_name": "EU Consolidated Sanctions",
      "jurisdiction": "EU",
      "url": "https://eeas.europa.eu/topics/sanctions-policy/8442/consolidated-list-sanctions_en",
      "update_frequency": "real-time"
    }
  ],
  "gap_analysis": {},
  "sources_manifest": []
}
```

---

## 7. Compliance Sandbox Schema (`use_case: "compliance-sandbox"`)

Simulation specification for testing incoming regulations against historical data.

```json
{
  "metadata": { "<<snapshot_metadata_header>>": true },
  "simulation_scenarios": [
    {
      "scenario_id": "SIM-EU-MiCA-EMT-CAP-001",
      "jurisdiction": "EU",
      "regulation": "MiCA — significant EMT daily transfer cap",
      "status": "pending | in_force",
      "expected_effective_date": "YYYY-MM-DD",
      "rule_description": "Significant EMT issuers may be subject to daily transfer volume cap of EUR 200M (EBA supervisory measure)",
      "impacted_transaction_types": ["EMT transfer", "large-value payment"],
      "test_parameters": {
        "threshold": "200000000",
        "currency": "EUR",
        "period": "calendar_day",
        "scope": "all EMT transfers on-chain"
      },
      "data_requirements": {
        "historical_period": "12_months",
        "fields_needed": ["tx_hash", "from", "to", "amount", "token", "timestamp", "jurisdiction_of_parties"]
      },
      "projected_impact": {
        "transactions_impacted_pct": null,
        "volume_impacted_pct": null,
        "estimated_revenue_impact": null,
        "operational_changes_required": ["implement daily volume counter", "add circuit breaker logic", "file EBA notification"]
      },
      "test_instructions": "Run against 12-month on-chain history. Count days where cumulative EMT transfer volume exceeds EUR 200M. Estimate % of transaction days that would trigger supervisory intervention.",
      "source": ""
    }
  ],
  "gap_analysis": {},
  "sources_manifest": []
}
```

---

## 8. Automated Reporting Schema (`use_case: "automated-reporting"`)

Maps on-chain event types to regulatory report fields per jurisdiction.

```json
{
  "metadata": { "<<snapshot_metadata_header>>": true },
  "report_mappings": [
    {
      "report_name": "MiCA EMT Monthly Report",
      "jurisdiction": "EU",
      "regulator": "EBA / national NCA",
      "frequency": "monthly",
      "deadline": "15th of following month",
      "submission_channel": "EBA EUCLID portal",
      "fields": [
        {
          "field_name": "outstanding_emt_amount",
          "field_description": "Total outstanding EMT in circulation at month end",
          "on_chain_source": "ERC-20 totalSupply() at last block of month",
          "transformation": "sum of totalSupply across all chains; convert to EUR at ECB reference rate",
          "data_type": "decimal",
          "unit": "EUR"
        },
        {
          "field_name": "daily_transaction_count",
          "field_description": "Number of EMT transfer transactions per day",
          "on_chain_source": "Transfer event logs indexed by subgraph",
          "transformation": "count Transfer events where from != 0x0 and to != 0x0 (exclude mint/burn)",
          "data_type": "integer"
        }
      ],
      "source": "https://www.esma.europa.eu/esma-work-programme/micas-implementation"
    },
    {
      "report_name": "FinCEN Currency Transaction Report (CTR) — Crypto",
      "jurisdiction": "US",
      "regulator": "FinCEN",
      "frequency": "trigger",
      "trigger": "single transaction >= USD 10,000 or aggregated transactions on same business day >= USD 10,000",
      "deadline": "15 calendar days from transaction date",
      "submission_channel": "BSA E-Filing System",
      "fields": [
        {
          "field_name": "transaction_amount_usd",
          "on_chain_source": "transfer amount × price oracle at block timestamp",
          "transformation": "convert native token amount to USD using Chainlink or approved price feed"
        },
        {
          "field_name": "customer_identity",
          "on_chain_source": "KYC database lookup by wallet address",
          "transformation": "join wallet address to off-chain KYC record; must have been verified before report"
        }
      ],
      "source": "https://www.fincen.gov/resources/filing-information/currency-transaction-report"
    },
    {
      "report_name": "MAS TRM Incident Report",
      "jurisdiction": "SG",
      "regulator": "MAS",
      "frequency": "trigger",
      "trigger": "technology risk or cybersecurity incident affecting digital payment token services",
      "deadline": "1 hour (initial notification); full report within 14 days",
      "submission_channel": "MAS ACES portal",
      "fields": [],
      "source": "https://www.mas.gov.sg/regulation/guidelines/technology-risk-management-guidelines"
    }
  ],
  "multi_jurisdiction_split_logic": {
    "description": "When a single on-chain transaction triggers reporting in multiple jurisdictions, split into per-jurisdiction report records as follows",
    "rules": [
      {
        "condition": "originator_jurisdiction == 'EU' AND beneficiary_jurisdiction == 'US'",
        "reports_triggered": ["EU Transfer of Funds Regulation record", "US FinCEN travel rule record"],
        "split_method": "generate one report record per jurisdiction; each contains the shared transaction data plus jurisdiction-specific fields",
        "deduplication_key": "tx_hash + jurisdiction"
      }
    ]
  },
  "subgraph_index_requirements": [
    {
      "event": "Transfer(address indexed from, address indexed to, uint256 value)",
      "index_fields": ["from", "to", "value", "blockTimestamp", "transactionHash"],
      "used_by_reports": ["MiCA EMT Monthly Report", "FinCEN CTR"]
    }
  ],
  "gap_analysis": {},
  "sources_manifest": []
}
```
