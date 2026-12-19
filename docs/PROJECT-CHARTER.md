# Project Charter

**Document status:** Draft for owner review  
**Version:** 0.1.0-draft  
**Last reviewed:** 2026-12-20

## 1. Purpose

ForgeBlue Open Source Radar (OSR) is a public research and editorial-support project that continuously identifies interesting public GitHub repositories, evaluates them using transparent criteria, records supporting evidence, and prepares selected findings for publication through ForgeBlue and Abigerd (آبی‌گرد).

## 2. Problem statement

GitHub contains a large and changing set of projects. Popularity-based discovery tends to overexpose already popular repositories, while a repository's README and star count are insufficient to establish its originality, technical quality, maturity, or practical value. Editorial use adds further requirements: source attribution, factual accuracy, audience adaptation, licensing awareness, and human approval.

OSR addresses these problems by maintaining a repeatable, inspectable process from discovery to publication.

## 3. Goals

- Discover projects across a broad range of technical and creative domains.
- Find both emerging/lesser-known projects and established projects with meaningful innovation.
- Preserve canonical repository identity and dated observations.
- Distinguish source facts, derived metrics, reviewer judgments, and editorial interpretation.
- Evaluate novelty, utility, engineering quality, documentation, maintenance, accessibility, and potential impact.
- Record limitations, risks, uncertainty, and reasons for rejection.
- Produce reusable research that can support different editorial formats and languages.
- Keep the system inexpensive, portable, and usable without a paid AI service.
- Make the methodology, decisions, and changes publicly auditable.

## 4. Non-goals for the initial release

- Automatically endorsing, certifying, or security-auditing repositories.
- Automatically publishing content to any website or CMS.
- Replacing human technical review or editorial judgment.
- Ranking all GitHub repositories or claiming comprehensive coverage.
- Cloning and executing every discovered project.
- Collecting private repository data, credentials, or personal profiles.
- Building a hosted SaaS product, external database, or complex dashboard before validating the workflow.
- Treating AI-generated summaries or scores as authoritative evidence.

## 5. Intended users and outputs

### Internal users

Researchers, technical reviewers, editors, and maintainers working on ForgeBlue and Abigerd.

### Public users

Developers, technical readers, researchers, and people interested in useful or creative open-source work.

### Outputs

1. A structured repository catalogue.
2. Evidence-backed review records.
3. Discovery digests and trend reports.
4. Editorial briefs and article drafts.
5. Published articles, after separate editorial approval.

## 6. Scope

Initial discovery focuses on public GitHub repositories. Other sources (for example, Hacker News, Show HN, curated lists, and event archives) may provide leads, but a GitHub repository is the primary subject record. External sources must be recorded with their own URLs and observation dates.

The domain scope is intentionally broad. Initial categories may include AI and agents, developer tools, infrastructure, security, data, web/mobile, robotics, creative computing, science/research, productivity, gaming, and technology-and-society. Categories must remain extensible and must not become rigid exclusions.

## 7. Operating principles

- Evidence before claims.
- Popularity is a discovery signal, not a quality score.
- Facts and opinions remain distinguishable.
- Review status and confidence are explicit.
- Negative findings and uncertainty are preserved.
- Human review gates editorial acceptance and publication.
- Collection respects source terms, API limits, and privacy.
- Inclusion is not endorsement.
- Every policy and rubric is open to challenge and revision.

## 8. Success measures (provisional)

The pilot should measure:
- Share of records with complete canonical identity and provenance.
- Duplicate rate after normalization.
- Share of accepted candidates with evidence for every material claim.
- Reviewer agreement and score variance.
- Time from discovery to a defensible decision.
- Rate of useful editorial conversions.
- Recheck coverage for records later published.
- False-positive rate in screening.

Targets should be set only after baseline measurements. No numerical target is considered approved in this draft.

## 9. Governance and decision rights

The repository owner approves scope, policy, and material methodology changes. Reviewers may propose assessments and corrections. Editors decide whether and how to publish. Automated tools may collect and transform public data within approved constraints but cannot independently approve or publish articles.

A recorded decision remains challengeable. Revisions should preserve the reason, date, and affected document or record.

## 10. Open questions

- Which GitHub discovery mechanisms should be primary in the first pilot?
- What cadence is sustainable given API quotas and editorial capacity?
- Should review scores be public, internal, or both?
- What minimum evidence is required before a project can be featured?
- How should abandoned, archived, renamed, transferred, or compromised repositories be handled?
- What license and attribution checks are required for screenshots, logos, code excerpts, and project assets?
- What website/CMS integration, if any, is actually needed after the editorial workflow is validated?

## 11. Change log

- 2026-12-20: Initial charter drafted. All operational assumptions remain subject to review.
