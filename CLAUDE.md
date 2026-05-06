# RegUpdate — Digital Assets Regulatory Landscape Skill

## What This Project Does

This project provides `/reg-landscape`, a Claude Code skill that maps the regulatory landscape for digital assets (stablecoins, tokenised securities, NFTs, payment tokens, crypto) across jurisdictions. It fetches live data from official regulators, law firm alerts, specialist crypto media, and academic sources, then produces structured outputs for six downstream use cases.

## How to Invoke

```
/reg-landscape [jurisdiction(s)] [asset-type] [use-case]
```

**Examples:**
```
/reg-landscape UAE stablecoin
/reg-landscape EU,US stablecoin landscape
/reg-landscape UAE,SG stablecoin smart-contract
/reg-landscape EU stablecoin automated-reporting
/reg-landscape US security-token tokenisation
/reg-landscape all payment-token tx-monitoring
```

**Jurisdiction aliases:** US, EU, UAE, SG, AU, JP, HK, FATF (or comma-separated for comparative mode)

**Asset types:** stablecoin, bitcoin, security-token, payment-token, nft, tokenised-fund, rwa, all

**Use cases:** `landscape` (default), `smart-contract`, `stablecoin`, `tokenisation`, `tx-monitoring`, `compliance-sandbox`, `automated-reporting`

## Outputs

Written to the project root with date stamps:
- `reg-landscape-<jurisdiction>-<asset>-<date>.json` — machine-consumable structured data
- `reg-landscape-<jurisdiction>-<asset>-<date>.md` — human-readable narrative report

## Skill Structure

```
.claude/skills/reg-landscape/
├── SKILL.md                    # Orchestrator
├── jurisdictions/              # Per-jurisdiction profiles (regulatory bodies, licences, capital, reporting)
├── use-cases/                  # Output schemas and transformation logic per use case
└── references/                 # Shared taxonomies, source registry, dimension checklist, JSON schemas
```

## Keeping Sources Current

When a regulator publishes new rules, update the relevant entry in:
- `.claude/skills/reg-landscape/jurisdictions/<jx>.md` — update the in-force framework section
- `.claude/skills/reg-landscape/references/sources-registry.md` — update the primary URL

The skill fetches live data on each invocation, so the jurisdiction files serve as structural guides and seed query libraries — not cached data stores. The sources-registry is the canonical URL index.
