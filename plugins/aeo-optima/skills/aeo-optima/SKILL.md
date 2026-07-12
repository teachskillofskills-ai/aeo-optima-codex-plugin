---
name: aeo-optima
description: Work with AEO Optima — the Answer Engine Optimization platform — via its MCP tools. Use when the user asks about brand visibility in AI answers (ChatGPT, Claude, Gemini, Perplexity, Google AI Overview), Share of Model, AEO/GEO, AI citations, answer-engine criteria, capturing AI answer snapshots, AEO reports, or setting up AI-visibility tracking for a company.
---

# AEO Optima — workflow guide

AEO Optima measures how brands appear in AI-generated answers. The connected MCP
server exposes 100+ tools; this guide maps the common jobs to the right tools so
you never have to guess. Everything respects the user's plan, role, and project
permissions — a 403/429 from a tool is an honest answer, not an error to retry.

## Ground rules

- **Read tools** (`get_*`, `list_*`) are safe to call freely.
- **Execute tools spend the customer's money or quota** (`capture_snapshot`,
  `run_analysis`, `run_criteria_derivation`, `run_geo_audit`, `generate_report`,
  `discover_prompts`, `analyze_page`, `quick_audit`): confirm with the user
  before calling unless they explicitly asked for that action.
- **Sampling honesty**: Share of Model (mention rate) is inclusion frequency
  across sampled runs — never a rank. Below ~30 runs per prompt×engine the
  number is directional; say so when you report it.
- Always resolve the project first: `list_projects` → pick by name → use its
  `project_id` everywhere.

## Common jobs

### 1. "How visible is my brand in AI answers?"
`get_dashboard_metrics` (KPIs + period deltas) → `get_analytics` (trend +
per-engine split). Report per-engine numbers — engines are not interchangeable.
For deeper narrative: `get_intelligence_summary`.

### 2. "Get fresh answers now"
`list_prompts` → `capture_snapshot` for the chosen prompt (optionally filtered
to providers). Costs LLM tokens — confirm first. Results land as snapshots:
`get_snapshots` / `get_snapshot_detail`.

### 3. "What defines the best product/service in my category, per engine?"
`get_criteria_map` — each engine's own criteria, classified as hard gates /
segmentation / preferred signals, with evidence quotes, plus the gate-clearance
checklist against the brand's recorded facts. If empty or stale:
`run_criteria_derivation` (requires the project's Category + Industry settings;
consumes one AI-analysis unit).

### 4. "Where are we recommended but not cited?" (GEO vs AEO)
`get_citations` — the `engineSplit` field gives per-engine Mention Rate vs
Citation Rate. `analyze_citation_gaps` finds sources citing competitors but not
the brand (the Live-Retrieval Target List — the fastest visibility win).
`get_contribution_grid` shows the citation mix across source families.

### 5. "Report for my boss"
`generate_report` (type: executive | standard | comprehensive | competitive;
format: pdf | slide_pdf | excel | csv) → returns a download URL. Recurring:
`create_scheduled_report`. Sharing: `create_report_share`.

### 6. "Set up AI-visibility tracking for acme.com" (full onboarding)
1. `create_project` (name, brand, website, optional category + industry — set
   them so criteria derivation works immediately; recommended AI engines are
   pre-configured automatically)
2. `set_brand_facts` (certifications, key facts — these power gate clearance)
3. `add_competitor` for each competitor
4. `discover_prompts` (AI-suggested prompts) or `create_prompt` manually
5. `create_schedule` (recurring capture; first capture is enqueued immediately)
6. After captures accumulate: job #1 for the numbers.

### 7. "What happened in the last capture run?"
`list_runs` → `get_run` (composition, status) → `diff_runs` to compare two runs
(what changed between periods).

### 8. "Where do we stand in the overall AEO program?"
`get_aeo_program` — the projection-ladder rungs and five work tracks, each
derived from stored signals ("no data" means not yet measured — say that
honestly). `get_coverage_report` shows query-universe coverage including
segment-combination gaps.

## Vocabulary (use the platform's language)

- **Share of Model** — % of sampled runs (per prompt × engine) where the brand
  appears. The core metric; never present it as a rank.
- **Gates / segmentation / preferred** — the three criteria kinds engines use
  to filter candidates: pass/fail gates first, context-dependent segmentation,
  then preference signals that lift but never eliminate.
- **Live-Retrieval Target List** — pages engines fetch at answer time that cite
  competitors but not the brand; getting listed there is the fastest win.
