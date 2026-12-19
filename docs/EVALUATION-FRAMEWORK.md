# Evaluation Framework

**Document status:** Draft for review; rubric not yet validated  
**Version:** 0.1.0-draft  
**Last reviewed:** 2026-12-20

## 1. Purpose

Evaluate whether a repository is noteworthy and suitable for further review or editorial coverage. The framework is not a security certification, code audit, investment recommendation, or guarantee of production readiness.

## 2. Two-stage decision model

### Stage A — eligibility and screening

Check:
- Is the subject a public, accessible GitHub repository?
- Is it a software project, dataset, technical resource, creative computing project, or another clearly relevant artifact?
- Is it a duplicate, fork, mirror, generated dump, or spam repository?
- Is there enough public evidence to understand its purpose?
- Are there obvious policy, legal, safety, or privacy reasons not to feature it?

Screening outcome: pass, hold for clarification, or reject. A small or new repository should not be rejected solely because it has few stars or contributors.

### Stage B — substantive assessment

Proposed weighted rubric (100 points total):

| Criterion | Weight | What to examine |
|---|---:|---|
| Originality and creativity | 20 | Distinctive idea, approach, implementation, or combination |
| Practical utility | 20 | Real problem addressed, user value, demonstrated use |
| Engineering quality | 20 | Architecture, code organization, tests, maintainability signals |
| Documentation and usability | 10 | Setup clarity, examples, API/docs, accessibility |
| Maintenance and project health | 10 | Recent meaningful activity, issue handling, releases, governance |
| Accessibility and adoption potential | 10 | Platform support, prerequisites, cost, deployment and learning curve |
| Potential significance | 10 | Technical, scientific, social, or industry relevance |

Weights are hypotheses for the pilot, not validated constants. Reviewers must be able to record "not assessable" rather than invent a score.

## 3. Score anchors

Use a 0–5 scale per criterion, then calculate weighted points:

- **0 — No evidence / not applicable:** Cannot assess or criterion does not apply. If not applicable, mark separately; do not silently treat as zero.
- **1 — Weak:** Little supporting evidence; substantial shortcomings.
- **2 — Limited:** Some merit, but important gaps or narrow applicability.
- **3 — Credible:** Reasonable evidence and useful execution for its intended scope.
- **4 — Strong:** Clear strengths supported by concrete evidence.
- **5 — Exceptional:** Unusually strong evidence relative to comparable projects.

Weighted score = sum of (criterion score / 5 × criterion weight). If a criterion is not assessable, report coverage and do not silently redistribute weights. A total should be withheld until a documented missing-data policy is approved.

## 4. Keep dimensions separate

Always report, where evidence permits:
- **Originality:** How distinctive is the idea or implementation?
- **Maturity:** How complete and stable is the project?
- **Maintenance:** Is it actively maintained?
- **Utility:** Does it solve a meaningful problem?
- **Confidence:** How strong and independent is the evidence?

A high originality score does not imply maturity. High stars do not imply code quality. Recent commits do not necessarily imply active maintenance or responsiveness.

## 5. Evidence expectations

For every material positive or negative claim, capture:
- source URL and source type,
- date accessed,
- specific file/section/release/commit where possible,
- what the evidence supports,
- what it does not establish.

Prefer direct repository evidence for project features and independent sources for external claims. README statements are maintainer claims, not independent validation. Claims such as "secure", "production-ready", "fastest", or "industry-leading" require stronger evidence and careful qualification.

## 6. Risk and caveat review

Consider:
- license clarity and restrictions,
- dependency and supply-chain signals,
- security reporting practices,
- data handling and privacy implications,
- platform and hardware requirements,
- hidden costs or external service dependencies,
- maintenance concentration and bus factor (only when responsibly evidenced),
- potentially harmful or dual-use functionality,
- misleading benchmarks or unsupported claims.

This is a triage checklist, not a substitute for specialist security/legal review.

## 7. Recommendation bands (provisional)

Do not finalize thresholds until pilot calibration. Initial qualitative outcomes:
- **Feature candidate:** distinctive and useful, with adequate evidence.
- **Watchlist:** promising but too early, uncertain, or incomplete.
- **Technical reference:** useful or influential, even if not novel.
- **Not recommended for coverage:** insufficient relevance, evidence, or quality.
- **Do not feature:** material safety, legal, privacy, or integrity concern.

## 8. Popularity and trend signals

Stars, forks, contributors, downloads, and trending placement may help discover candidates or contextualize adoption. Record values with timestamps. Do not add them to the quality score in the initial rubric. Avoid comparing raw popularity across projects of different ages and categories without normalization.

## 9. Reviewer calibration

Before using scores editorially:
1. Select a varied pilot sample (new/small, established, and high-popularity projects).
2. Have at least two reviewers independently assess a subset where feasible.
3. Compare criterion-level disagreement, not just total scores.
4. Identify ambiguous anchors and missing evidence requirements.
5. Revise rubric version and document why.
6. Reassess pilot records under the revised rubric.

## 10. Change log

- 2026-12-20: Initial rubric drafted. Weights and thresholds are explicitly provisional and require pilot validation.
