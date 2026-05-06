# reg-landscape

A Claude Code skill (`/reg-landscape`) that maps the regulatory landscape for digital assets, crypto, payments, stablecoins, and tokenisation across jurisdictions. It fetches live data from official regulators, law firms, specialist crypto media, and academic sources on demand, then produces structured outputs for six downstream use cases.

---

## What It Does

Given a jurisdiction, asset type, and use case, the skill:

1. Loads jurisdiction profiles and the canonical source registry
2. Fetches live regulatory data from primary sources (regulator websites, official publications) and secondary sources (law firm alerts, CoinDesk, FT, arXiv)
3. Maps findings across 8 regulatory dimensions: licensing, reporting, taxation, asset classification, ownership rights, capital/liquidity, AML/KYC, and key stakeholders
4. Produces a dated, versioned JSON snapshot and a human-readable Markdown report

---

## Invocation

```
/reg-landscape [jurisdiction(s)] [asset-type] [use-case]
```

### Jurisdictions

| Alias | Coverage |
|-------|----------|
| `US` | SEC, CFTC, FinCEN, OFAC, GENIUS Act, CLARITY Act |
| `EU` | MiCA, DORA, ESMA, EBA, AMLA, Transfer of Funds Regulation |
| `UAE` | VARA, DFSA, ADGM/FSRA, DMCC, SCA, CBUAE |
| `SG` | MAS Payment Services Act, SFA, MAS-TRM |
| `AU` | AUSTRAC, ASIC, APRA APS 117, ATO |
| `JP` | JFSA, Payment Services Act, FIEA, JVCEA |
| `HK` | SFC VATP regime, HKMA stablecoin framework, SFO |
| `FATF` | R.15/R.16, travel rule, typologies, grey/black lists |

Multiple jurisdictions comma-separated → comparative mode with cross-border conflict analysis.

### Asset Types

`stablecoin` · `bitcoin` · `security-token` · `nft` · `utility-token` · `payment-token` · `cbdc` · `rwa` · `all`

### Use Cases

| Use Case | Output |
|----------|--------|
| `landscape` *(default)* | Full 8-dimension regulatory mapping report |
| `smart-contract` | Versioned parameter sets for on-chain policy engines; access control tiers; audit role grants |
| `stablecoin` | Reserve composition matrix, capital requirements, redemption rules, cross-border transfer restrictions |
| `tokenisation` | Regulatory pathway decision tree for tokenised financial products; licensing, prospectus, settlement, custody |
| `tx-monitoring` | On-chain monitoring rules with thresholds and deadlines; drift detection alerts for incoming regulations |
| `compliance-sandbox` | Simulation specifications for testing pending rules against historical transaction data |
| `automated-reporting` | On-chain event → regulatory report field mappings for MiCA, DORA, FinCEN CTR/SAR, MAS-TRM; multi-jurisdiction split logic |

### Examples

```
# Full landscape for UAE stablecoins
/reg-landscape UAE stablecoin

# Cross-border comparison for EU and US stablecoins
/reg-landscape EU,US stablecoin landscape

# Smart contract policy engine parameters for UAE and Singapore
/reg-landscape UAE,SG stablecoin smart-contract

# Automated reporting field mappings for EU stablecoins
/reg-landscape EU stablecoin automated-reporting

# Transaction monitoring rules across all jurisdictions
/reg-landscape all stablecoin tx-monitoring

# Tokenisation pathway for US security tokens
/reg-landscape US security-token tokenisation
```

---

## Outputs

Each run writes two dated files to the project root:

- `reg-landscape-<jurisdiction>-<asset>-<date>.json` — machine-consumable structured data following the output schemas
- `reg-landscape-<jurisdiction>-<asset>-<date>.md` — human-readable narrative report

Previous runs are never overwritten. The date stamp in the filename means snapshots accumulate, allowing regulatory drift to be tracked over time by diffing two snapshots.

---

## Regulatory Dimensions Covered

For every jurisdiction researched, the skill maps all 8 dimensions:

1. **Licensing** — licence categories, activities covered, which business types need each licence, application fees, corporate structure requirements, approval timelines
2. **Reporting** — periodic regulatory returns, trigger-based reports (SAR, large transaction), formats, submission channels, audit obligations
3. **Taxation** — asset classification for tax, taxable events, applicable rates, DeFi treatment, record-keeping obligations
4. **Asset designation** — security vs. commodity vs. payment instrument vs. e-money vs. utility token; classification tests; approved asset lists
5. **Legal ownership rights** — property rights at law, custody rules, insolvency treatment, smart contract enforceability
6. **Capital and liquidity** — minimum capital by licence, ongoing own-funds, reserve asset requirements (composition, segregation, custody), stress testing
7. **AML/KYC** — VASP registration, travel rule threshold and protocol, CDD/EDD requirements, sanctions screening lists, SAR obligations, unhosted wallet rules
8. **Key stakeholders** — primary/secondary regulators, enforcement powers, maximum penalties, AML supervisor, SROs

---

## Source Tiers

| Tier | Sources |
|------|---------|
| **Primary** | Official regulator websites, legislation (EUR-Lex, congress.gov), regulatory publications, guidance notices, consultation papers, sandbox announcements |
| **Secondary** | Law firm alerts (Clifford Chance, Norton Rose Fulbright, Linklaters, Hogan Lovells, Allen & Overy, Latham & Watkins), Financial Times, Bloomberg |
| **Specialist media** | CoinDesk, CoinTelegraph, The Block, TLDR Crypto, Decrypt, Blockworks |
| **Academic** | arXiv (cs.CR, econ.GN), SSRN fintech/crypto papers, BIS working papers |

Every regulatory claim in the output is linked to a specific source URL with retrieval date. Sources older than 90 days are flagged `[POTENTIALLY STALE]`.

---

## File Structure

```
.claude/skills/reg-landscape/
├── SKILL.md                              # Orchestrator — 6-phase workflow
├── jurisdictions/
│   ├── us.md                             # US: SEC, CFTC, FinCEN, OFAC, GENIUS/CLARITY
│   ├── eu.md                             # EU: MiCA, DORA, ESMA, EBA, AMLA
│   ├── uae.md                            # UAE: VARA, DFSA, ADGM/FSRA, DMCC, SCA
│   ├── sg.md                             # SG: MAS, PSA, SFA, Project Guardian
│   ├── au.md                             # AU: AUSTRAC, ASIC, APRA, ATO
│   ├── jp.md                             # JP: JFSA, PSA, FIEA, JVCEA
│   ├── hk.md                             # HK: SFC VATP, HKMA, SFO
│   └── fatf.md                           # FATF: R.15, R.16, typologies, grey/black lists
├── use-cases/
│   ├── smart-contract.md                 # Policy engine transformation logic + examples
│   ├── stablecoin.md                     # Reserve/capital/cross-border transformation logic
│   ├── tokenisation.md                   # Tokenisation pathway decision tree logic
│   ├── tx-monitoring.md                  # Monitoring rules + drift detection logic
│   ├── compliance-sandbox.md             # Simulation specification templates
│   └── automated-reporting.md           # On-chain → report field mapping logic
└── references/
    ├── regulatory-dimensions.md          # 8-dimension checklist with research queries
    ├── sources-registry.md               # Canonical URLs per jurisdiction × dimension
    ├── asset-taxonomy.md                 # Asset classification tree across jurisdictions
    └── output-schemas.md                 # JSON schemas for all 6 use-case outputs
```

---

## Keeping It Current

The skill fetches live data on every invocation — the jurisdiction files are structural guides and seed query libraries, not cached data stores.

When a regulator publishes new rules, update two files:
- `jurisdictions/<jx>.md` — update the in-force framework section and licence/capital/reporting data
- `references/sources-registry.md` — update the primary URL for the changed dimension

---

## Requirements

- Claude Code CLI with `WebSearch` and `WebFetch` tools enabled
- Write permission to the project root (for output files)
