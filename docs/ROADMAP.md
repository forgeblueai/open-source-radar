# Roadmap

**Document status:** Proposed plan; no execution stage beyond documentation foundation is authorized by this document  
**Version:** 0.1.0-draft  
**Last reviewed:** 2026-12-20

## Guiding rule

Advance one stage at a time. Review the evidence and artifacts from each stage before authorizing the next. The existence of a document does not make its contents approved or immune from critique.

## Phase 0 — Foundation and review

Deliverables:
- Project charter
- Logical architecture
- Conceptual data model
- Evaluation framework
- Editorial policy
- Initial roadmap

Exit criteria:
- Owner has reviewed scope and non-goals.
- Open questions and contradictions are recorded.
- Data model and rubric are accepted or revised.
- No runtime or scheduled automation is enabled.

## Phase 1 — Manual pilot design

Proposed work:
- Select a small, diverse candidate sample.
- Define source registry and discovery query strategy.
- Create a reviewed record template and evidence format.
- Apply screening and evaluation manually.
- Test reviewer calibration and editorial brief quality.

Exit criteria:
- Sample is diverse enough to expose rubric weaknesses.
- Every material assessment has evidence.
- Duplicate and identity handling are tested.
- Review time and disagreement are measured.
- Rubric revisions are documented.

## Phase 2 — Local deterministic tooling

Proposed work:
- Add validated JSON Schema.
- Add local scripts for normalization, deduplication, validation, and report generation.
- Add tests and fixtures.
- Keep network collection optional and bounded.
- Test failure handling and rate-limit behavior.

Exit criteria:
- Reproducible outputs from fixed fixtures.
- No secrets or private data in outputs.
- Schema and tests cover expected edge cases.
- Manual review remains possible without the tooling.

## Phase 3 — Controlled discovery automation

Proposed work:
- Add approved public-source adapters.
- Schedule discovery only after API quotas and GitHub Actions usage are understood.
- Use least privilege and bounded execution.
- Store candidates as unreviewed leads.
- Add observability and failure reports.

Exit criteria:
- Collection respects rate limits and source terms.
- Errors are visible and do not silently erase candidates.
- No candidate code is executed.
- Automation cannot approve or publish content.

## Phase 4 — Editorial production and website integration

Proposed work:
- Generate publication-specific briefs and draft exports.
- Establish correction and revalidation workflow.
- Evaluate CMS/API integration only if manual publishing becomes a bottleneck.

Exit criteria:
- Human approval is enforceable.
- Draft and published states are distinct.
- Credentials are protected and scoped.
- Publication and correction history is auditable.

## Deferred decisions

- Exact discovery cadence.
- Source priority and source quotas.
- JSON versus YAML canonical storage.
- Numeric score thresholds.
- Whether public dashboards are useful.
- CMS and website integration.
- Whether any AI-assisted step adds measurable value.

## Current execution status

Only Phase 0 documentation has been drafted. No scripts, workflows, runners, crawlers, schedules, or publication integrations are included in this foundation.

## Change log

- 2026-12-20: Initial staged roadmap drafted.
