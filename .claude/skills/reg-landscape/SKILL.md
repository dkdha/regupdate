---
name: reg-landscape
description: Map regulatory requirements for digital assets, crypto, payments, stablecoins, and tokenisation across jurisdictions. Use this skill for: regulatory landscape mapping, crypto compliance requirements, VARA/DFSA/ADGM/MiCA/MAS/FinCEN/OFAC rules, stablecoin design, tokenisation requirements, travel rule, AML/KYC for VASPs, smart contract policy engine parameters, transaction monitoring rules, compliance sandbox scenarios, automated regulatory reporting field mappings. Trigger for any question involving digital asset regulation, jurisdiction-specific crypto rules, or regulatory compliance for Web3 products.
argument-hint: "[jurisdiction(s)] [asset-type] [use-case]"
arguments: [jurisdiction, asset_type, use_case]
allowed-tools: WebSearch WebFetch Read Write Bash
context: fork
agent: general-purpose
---

# /reg-landscape — Digital Assets Regulatory Landscape Skill

**Today's date**: !`date -u +%Y-%m-%d`

**Arguments received**: $ARGUMENTS

---

## Phase 1 — PARSE ARGUMENTS

Parse `$ARGUMENTS` into three slots. If arguments are missing, use defaults.

**Jurisdictions** (first argument or comma-separated list):
- `US` / `usa` / `united states` → research `jurisdictions/us.md`
- `EU` / `europe` / `european union` → research `jurisdictions/eu.md`
- `UAE` / `dubai` / `abu dhabi` / `difc` / `adgm` / `vara` → research `jurisdictions/uae.md`
- `SG` / `singapore` / `mas` → research `jurisdictions/sg.md`
- `AU` / `australia` / `austrac` → research `jurisdictions/au.md`
- `JP` / `japan` / `jfsa` → research `jurisdictions/jp.md`
- `HK` / `hong kong` / `hkma` / `sfc` → research `jurisdictions/hk.md`
- `FATF` → research `jurisdictions/fatf.md`
- `all` → research all 7 jurisdiction files
- Multiple comma-separated → comparative mode (research all listed jurisdictions)
- Default if omitted: ask yourself what jurisdiction(s) the user most likely cares about from context; if unclear, default to all.

**Asset type** (second argument):
- `stablecoin`, `stable`, `emt`, `art`, `payment-token` → stablecoin path
- `bitcoin`, `btc`, `eth`, `ether`, `crypto`, `va`, `virtual-asset` → crypto-asset path
- `security-token`, `tokenised-bond`, `tokenised-equity`, `sto`, `rwa`, `tokenisation` → security/tokenised asset path
- `nft` → NFT path
- `utility-token`, `utility` → utility token path
- `payment`, `remittance` → payment token path
- `cbdc` → CBDC path
- `all` or omitted → cover all asset types

**Use case** (third argument):
- `landscape` or omitted → full regulatory mapping report (default)
- `smart-contract` / `policy-engine` / `on-chain` → load `use-cases/smart-contract.md`
- `stablecoin` / `stable-design` / `reserve` → load `use-cases/stablecoin.md`
- `tokenisation` / `tokenize` / `rwa` → load `use-cases/tokenisation.md`
- `tx-monitoring` / `monitoring` / `transaction` → load `use-cases/tx-monitoring.md`
- `compliance-sandbox` / `sandbox` / `backtesting` → load `use-cases/compliance-sandbox.md`
- `automated-reporting` / `reporting` / `report` → load `use-cases/automated-reporting.md`

Record parsed values:
- `JURISDICTIONS_LIST`: [list of jurisdiction codes to research]
- `MODE`: single | comparative (if multiple jurisdictions)
- `ASSET_TYPE`: parsed asset type
- `USE_CASE`: parsed use case
- `OUTPUT_FILENAME_BASE`: `reg-landscape-<jurisdictions>-<asset_type>-<today_date>`

---

## Phase 2 — LOAD REFERENCE FILES

Read these files now before starting any web research. They are your structural guides.

1. Read `references/regulatory-dimensions.md` — the 8-dimension checklist you must cover for every jurisdiction
2. Read `references/sources-registry.md` — canonical URLs per jurisdiction and dimension
3. Read `references/asset-taxonomy.md` — how the requested asset type is classified in each jurisdiction
4. For each jurisdiction in JURISDICTIONS_LIST, read `jurisdictions/<jx>.md`
5. If USE_CASE is not `landscape`, read `use-cases/<use_case>.md` now

The jurisdiction files contain:
- Regulatory bodies and their roles
- In-force framework (primary legislation, key rules)
- **Licence catalogue** (all licence categories, activities covered, which business types need each licence, fees, capital requirements)
- **Capital requirements** per licence type
- **Reporting and audit requirements** (periodic returns, trigger-based reports, audit obligations)
- AML/KYC rules (travel rule thresholds, CDD/EDD requirements, SAR rules)
- Seed search queries to use in Phase 3

---

## Phase 3 — LIVE RESEARCH

Using the seed queries from the jurisdiction files and the canonical URLs from `sources-registry.md`, fetch live regulatory data.

### Research Strategy

For each jurisdiction in JURISDICTIONS_LIST, for each of the 8 regulatory dimensions:

**Primary source research (do first):**
1. WebSearch using the seed queries from the jurisdiction's `jurisdictions/<jx>.md` file
2. WebFetch the relevant primary source URL from `references/sources-registry.md`
3. Target: official rulebooks, guidance notices, consultation papers, regulatory publications, sandbox announcements, press releases, regulations, and guidelines published directly by the regulator or legislature
4. Extract the specific data points defined in `references/regulatory-dimensions.md` for this dimension

**Secondary source research (do after primary):**
5. WebSearch for law firm analysis and alerts (Clifford Chance, Norton Rose Fulbright, Linklaters, Hogan Lovells)
6. WebSearch specialist media: CoinDesk, CoinTelegraph, The Block, TLDR Crypto
7. WebSearch financial press: Financial Times, Bloomberg (for major regulatory developments)
8. WebSearch academic: arXiv or SSRN for empirical analysis if the topic is complex or contested

**For each source fetched, record:**
```
{ url, retrieved_date (today), type: primary|secondary|specialist_media|academic, 
  jurisdiction, dimension, potentially_stale (if source > 90 days old) }
```

### Special Research Tasks

- **US GENIUS Act / CLARITY Act**: Check congress.gov for current bill status, latest text, and Senate/House passage status
- **EU MiCA technical standards**: Check ESMA website for latest RTS/ITS status; note which are finalised vs. still in consultation
- **FATF grey/black list**: Fetch current list from fatf-gafi.org; note any jurisdictions that have changed status
- **Pending legislation**: For every jurisdiction, search explicitly for draft bills and consultation papers in addition to in-force rules
- **Enforcement actions**: For context on enforcement risk, search for recent enforcement actions in each jurisdiction (DOJ, SEC, CFTC, VARA, DFSA, SFC, etc.)

### Staleness Rule

If a source's publication date or last-updated date is more than 90 days before today:
- Include the information but mark it `[POTENTIALLY STALE — verify before relying]`
- Still use it — do not discard information just because it's older; regulatory frameworks rarely change daily
- Note the original publication date in the sources manifest

### Research Completeness Check

Before moving to Phase 4, verify:
- [ ] At least 1 primary source per dimension per jurisdiction
- [ ] Pending legislation identified for each jurisdiction (even if answer is "no pending instruments found")
- [ ] FATF baseline covered for AML/KYC dimensions
- [ ] Cross-border touchpoints identified (where the same transaction touches multiple jurisdictions)

---

## Phase 4 — ANALYZE

### Step 1: Classify the Asset

Using `references/asset-taxonomy.md` plus any live research findings, confirm the asset type's formal classification under each jurisdiction's legal framework. Note any:
- Contested classifications (ongoing legal disputes, conflicting regulator positions)
- Pending reclassification (incoming legislation that would change the classification)

### Step 2: Map Findings to the 8-Dimension Checklist

For each jurisdiction × dimension pair, determine:
- **Status**: `regulated` | `unregulated` | `pending` | `unclear`
- **Summary**: 1–3 sentence narrative of the current state
- **Key data points**: the specific numbers, thresholds, timelines from the research (fees, capital amounts, AML thresholds, etc.)
- **Primary source**: the URL that supports each claim

### Step 3: Identify Gaps

A **gap** exists when a dimension has no in-force regulatory coverage for the specified asset type:
- Mark `status: "unregulated"` or `"pending"`
- Assess **operational risk**: `high` if the gap prevents the business from operating with certainty; `medium` if it creates ambiguity; `low` if the asset type is simply outside scope with no enforcement risk
- Identify any pending instrument that would fill the gap

### Step 4: Identify Cross-Border Conflicts (comparative mode)

When researching multiple jurisdictions, look for:
- Same asset type classified differently (e.g., fiat-backed stablecoin = EMT in EU, payment stablecoin in US, Electronic Payment Instrument in Japan)
- Same activity requiring different licences in each jurisdiction
- Rules that conflict when the same transaction crosses both jurisdictions (e.g., EU travel rule with no threshold vs. US travel rule at USD 3,000)
- Passporting: where one jurisdiction's licence is recognised in another

### Step 5: Compute Completeness

For each jurisdiction, count how many of the 8 dimensions have confirmed in-force coverage. Express as `X/8` and `percentage`.

---

## Phase 5 — MAP TO USE CASE OUTPUT

Load the relevant use-case file: `use-cases/<USE_CASE>.md`

Follow the **Transformation Logic** section of that file exactly. It tells you:
- How to extract the relevant rules/requirements from the analysis
- What output schema structure to use
- Worked examples showing the expected input → output mapping
- What to do when data is missing or unclear

For the default `landscape` use case, produce the full regulatory mapping report using the Schema 2 structure from `references/output-schemas.md`.

---

## Phase 6 — GENERATE OUTPUTS

### Output 1: Structured JSON

Produce a complete JSON document following the appropriate schema from `references/output-schemas.md`.

The JSON must include:
- Snapshot metadata header (schema_version, snapshot_date, jurisdictions, asset_types, use_case, completeness_scores)
- Full coverage object (one entry per jurisdiction, all 8 dimensions populated)
- Gap analysis (ranked by operational_risk: high → medium → low)
- Cross-border conflicts (comparative mode only)
- Sources manifest (every URL fetched, type, date, potentially_stale flag)

Write this JSON to: **`<OUTPUT_FILENAME_BASE>.json`** in the project root directory.

### Output 2: Narrative Markdown Report

Produce a human-readable Markdown report structured as:

```
# Regulatory Landscape: [Asset Type] — [Jurisdictions] ([Date])

## Executive Summary
[3–5 bullet points: key findings, major gaps, critical cross-border conflicts]

## Jurisdiction Profiles
[One section per jurisdiction]
### [Jurisdiction Name]
#### Regulatory Bodies and Their Roles
[Table: body | role | enforcement powers]
#### Licence Catalogue
[Table: licence | activities | relevant businesses | fees | capital | timeline]
#### Regulatory Dimension Coverage
[Table: dimension | status | key requirements | sources]
#### Pending Legislation
[Bullet list with expected dates]

## Cross-Border Analysis (comparative mode)
[Conflicts and harmonisation opportunities]

## Gap Analysis (ranked by operational risk)
[Table: jurisdiction | dimension | gap | risk | pending instrument | expected date]

## Sources Manifest
[All URLs with type, date, potentially_stale flag]
```

Write this Markdown to: **`<OUTPUT_FILENAME_BASE>.md`** in the project root directory.

### Output 3: Console Summary

Print a concise summary to the conversation (not written to file):
- Jurisdictions covered
- Asset type
- Use case
- Completeness scores per jurisdiction
- Count of gaps found (broken down by risk level)
- Count of cross-border conflicts (comparative mode)
- Key urgent findings (high-risk gaps, immediate compliance obligations)
- Filenames of the JSON and Markdown outputs written

---

## Important Principles

**Source citation granularity**: Every regulatory claim must be supported by a specific URL. Do not make unsourced assertions about what regulations require.

**Pending vs. in-force**: Always clearly distinguish between:
- In-force law (mark with effective date)
- Pending legislation (mark `[PENDING]` with expected effective date if known)
- Regulatory guidance vs. binding law
- Industry self-regulatory standards vs. legal requirements

**No fabrication**: If you cannot find a primary source for a regulatory claim, say so explicitly. Mark the dimension as `status: "unclear — source not found during this research run"`. Do not fill gaps with assumptions.

**Regulatory drift awareness**: When you encounter pending legislation, always note the current state vs. the future state. This is input for the `tx-monitoring` and `compliance-sandbox` use cases.

**Version control**: Each run produces a new dated snapshot. Do not overwrite previous outputs. The filename includes today's date, which ensures each run is preserved.

**Stale source handling**: Regulations change. A source from 2022 may still accurately describe in-force law — or the law may have been amended. Always check for a more recent version if a source is >90 days old. If you cannot find a newer source, use the old one with `[POTENTIALLY STALE]` flag and note the date.
