# TCFD Climate Scenario Agent

> Physical & transition climate risk assessment agent for listed companies, based on **IPCC AR6** and **NGFS Phase IV** scenarios.

---

## The Problem

TCFD (Task Force on Climate-related Financial Disclosures) is now embedded in:
- HKEX Climate Disclosure Requirements (mandatory from 2026)
- ISSB IFRS S2 (climate-related disclosures)
- China A-share new disclosure guidelines

The methodology is conceptually clear but operationally hard:

### Physical Risks
- **Acute**: extreme rainfall, typhoons, floods, heatwaves
- **Chronic**: long-term temperature rise, sea-level rise, water stress

→ Requires geographic-level asset mapping × climate scenario × frequency-severity assessment.

### Transition Risks
- Policy: carbon pricing, emission caps, sector-specific regulations
- Technology: renewable shift, EV adoption, efficiency mandates
- Market: changing consumer preference, investor pressure
- Reputation: stakeholder expectations

→ Requires sector-level decarbonization pathway × company carbon intensity × revenue exposure.

**The bottleneck for consultants: IPCC AR6 reports run thousands of pages. NGFS scenario data is scattered across PDFs, Excel files, and APIs. Doing a single TCFD chapter manually takes 2-4 weeks of senior climate analyst time.**

---

## The Agent

Four modules covering the full TCFD disclosure chapter:

### Module 1 · Asset Geographic Exposure Mapper

**Input**: Company asset list (locations, types, financial value)

**Logic**:
- Geocode all asset locations
- Cross-reference with public climate hazard maps (e.g., flood risk zones, typhoon paths)
- Compute exposure scores by hazard type

**Output**: Asset-level physical risk exposure matrix

### Module 2 · Physical Risk Scenario Engine

**Input**: Asset exposure matrix + IPCC AR6 scenarios (RCP 2.6 / 4.5 / 8.5; SSP 1-2.6 / 2-4.5 / 5-8.5)

**Logic**:
- Long-context Claude Opus 4.7 ingests relevant IPCC AR6 chapters
- Translate scenario parameters into asset-level impact projections
- Quantify acute hazard frequency change + chronic stressor trajectories

**Output**: Physical risk scenario analysis (qualitative narrative + quantitative ranges)

### Module 3 · Transition Risk Pathway Builder

**Input**: Company sector classification + revenue breakdown + NGFS Phase IV scenarios (Net Zero 2050 / Below 2°C / Delayed Transition / Current Policies)

**Logic**:
- Map company revenue lines to NGFS sector decarbonization pathways
- Apply scenario-specific carbon prices ($50-$300/tCO2e by 2030 across scenarios)
- Compute revenue-at-risk and capex requirements per scenario

**Output**: Transition risk quantification by scenario × time horizon

### Module 4 · Integrated TCFD Chapter Drafter

**Input**: Outputs from Modules 1-3 + company governance & strategy info

**Logic**:
- Generate the 4 TCFD pillars: Governance / Strategy / Risk Management / Metrics & Targets
- Embed scenario analysis tables and narrative
- Cross-reference IFRS S2 disclosure requirements

**Output**: Full TCFD chapter draft ready for department review

---

## Tech Architecture

```
┌──────────────────────────────────────────────────────────┐
│                  Claude Code Harness                      │
├──────────────────────────────────────────────────────────┤
│  Scenario Knowledge Base                                  │
│  ├─ IPCC_AR6_extracts/         (key chapters, structured)│
│  ├─ NGFS_PhaseIV_data/         (sector pathway tables)   │
│  ├─ sector_carbon_intensity/   (industry baselines)      │
│  └─ hazard_geographic_layer/   (flood/typhoon/heat maps) │
├──────────────────────────────────────────────────────────┤
│  Reasoning Stack                                          │
│  ├─ Opus 4.7    →  Long-document scenario synthesis      │
│  ├─ Sonnet 4.6  →  Section drafting & cross-reference    │
│  └─ Haiku 4.5   →  Data table formatting & translation   │
└──────────────────────────────────────────────────────────┘
```

**Why this needs long-context AI**: NGFS scenario reports + IPCC chapters + IFRS S2 disclosure requirements + sector decarbonization studies — easily 1,000+ pages of source material per assessment. No chunked-RAG approach handles cross-document reasoning well enough for production output. Opus 4.7's long context is the difference between toy demo and consulting-grade output.

---

## Status

- ✅ IPCC AR6 / NGFS Phase IV scenario knowledge base — Initial extraction complete.
- ✅ Methodology design for all 4 modules — Reviewed against TCFD official guidance and IFRS S2.
- 🟡 Module 1 (Asset Mapper) — Prototype.
- ⏳ Modules 2-4 — MVP scheduled for 2026 Q2-Q3.

---

## With 100T Tokens

1. **Module 2-4 MVP build-out**: Full pipeline from asset list to TCFD chapter draft.
2. **Multi-scenario stress-testing**: Run all 4 NGFS scenarios × 3 IPCC pathways = 12 combinations per company.
3. **Geographic hazard layer expansion**: Beyond China, cover Southeast Asia and global tier-1 markets.
4. **Industry pilot**: Apply to 3-5 listed company clients in Energy, Real Estate, Manufacturing — sectors with the highest TCFD scrutiny.
5. **MiMo benchmark**: Test MiMo on long-document scenario synthesis vs Claude Opus 4.7.

---

## Why TCFD Matters Now

HKEX has made climate disclosure mandatory from 2026. ISSB IFRS S2 is being adopted across major capital markets. The first TCFD chapter a company publishes sets the disclosure baseline for the next decade — getting it right is high-leverage compliance work.

The opportunity: senior climate analysts are scarce. AI agents that can do credible 80% of the analysis, leaving the remaining 20% (judgment, governance positioning) to senior consultants, multiply the addressable market.

---

## Disclaimer

All client information is anonymized. Methodology references are publicly available: IPCC AR6 reports, NGFS Phase IV scenarios, TCFD recommendations, IFRS S2 disclosure standard.
