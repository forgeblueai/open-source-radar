# ForgeBlue Open Source Radar

A public, evidence-driven system for discovering, evaluating, documenting, and editorially introducing creative and useful GitHub repositories.

**Status:** Foundation draft — under review  
**Version:** 0.1.0-draft  
**Owner:** ForgeBlue  
**Repository:** https://github.com/forgeblueai/open-source-radar

## Mission

Discover noteworthy open-source projects across technology and adjacent fields; preserve verifiable evidence about them; assess their originality, usefulness, engineering quality, maturity, and limitations; and turn selected findings into accurate editorial material for ForgeBlue and Abigerd (آبی‌گرد).

This repository is both a research record and an auditable editorial pipeline. It is not merely a popularity ranking or an automatically generated directory.

## Core principles

1. **Evidence before claims.** Important statements must be traceable to primary sources and dated observations.
2. **Popularity is not quality.** Stars, forks, and trending status are signals, never acceptance criteria by themselves.
3. **Separate facts from interpretation.** Preserve source facts, reviewer judgments, and editorial claims as distinct things.
4. **Human editorial approval.** Discovery and drafting may be automated; publication must require explicit human approval.
5. **Critical review is mandatory.** No document, score, or previous decision is immune from audit merely because it is stored here.
6. **Public-data minimization.** Collect only information needed from public sources. Never commit credentials, private data, or unnecessary personal information.
7. **Reproducibility.** Record when and how information was collected, its source, and the limitations of the observation.

## Editorial destinations

- **ForgeBlue:** English-language technical, engineering, infrastructure, security, AI, and industry-oriented analysis.
- **Abigerd (آبی‌گرد):** Persian-language explanations, accessible technical introductions, and broader technology and society coverage.

A shared research record may support distinct articles. Articles must be independently adapted and reviewed for their intended audience; translation or paraphrase alone is not sufficient editorial work.

## Initial workflow

Discovery → Collection → Screening → Technical/editorial evaluation → Drafting → Human approval → Publication → Recheck.

The initial release is documentation- and data-model-first. No runtime, scheduled workflow, crawler, runner, or automatic publishing process is enabled by this foundation.

## Repository map

- `docs/PROJECT-CHARTER.md` — scope, goals, non-goals, and governance.
- `docs/ARCHITECTURE.md` — logical pipeline and design constraints.
- `docs/DATA-MODEL.md` — repository records and evidence model.
- `docs/EVALUATION-FRAMEWORK.md` — screening and assessment rubric.
- `docs/EDITORIAL-POLICY.md` — editorial standards and publication controls.
- `docs/ROADMAP.md` — staged implementation plan and gates.
- `discovery/` — source registry and discovery strategies (to be added after review).
- `database/` — structured records (to be added after schema review).
- `editorial/` — article drafts by publication (to be added after policy review).

## Current limitations

The rubric, cadence, source priorities, and implementation choices are proposals, not validated operating facts. They require pilot evidence and review. A repository's public metadata does not establish that its code is secure, maintainable, production-ready, or legally suitable for every use.

## Review and change policy

Treat every document as a versioned proposal. Open issues or pull requests for corrections, counter-evidence, and changes. Preserve rationale for material decisions. Do not treat inclusion in this repository as endorsement by ForgeBlue or Abigerd.
