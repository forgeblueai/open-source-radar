# Phase 0 Cross-Document Audit — AUDIT-001

**Document status:** Completed audit; recommendations are not owner-approved policy  
**Version:** 1.0.0  
**Audit date:** 2026-12-20  
**Scope:** README.md and the six documents under `docs/` present on `main` at audit time  
**Audited tree:** `ec721a69ec64300684a4af5588c3c04fb538f73b`  
**Method:** Read all seven documents and checked cross-document consistency, operational completeness, data provenance, governance, and security boundaries. This is a document-design audit, not a code, legal, or security audit.

## 1. Executive result

The foundation is directionally coherent: the repository consistently prioritizes evidence, separates discovery from editorial approval, treats popularity as a discovery signal rather than a quality score, and defers execution and publication automation.

However, the documents are not yet sufficiently precise to serve as an implementation contract. The largest gaps concern the assessment data structure, lifecycle modeling, evidence provenance, and measurable phase gates. The current material should remain **Draft / Proposed**. It is not ready to be treated as an approved machine-readable schema or operating procedure.

No source document was silently rewritten as part of this audit. Findings and proposed remediations are recorded here so the owner can approve, reject, or modify them.

## 2. Findings summary

| ID | Severity | Area | Finding |
|---|---|---|---|
| AUD-001 | Major | Assessment data model | The assessment record does not define a machine-usable representation for per-criterion score, N/A / not-assessable state, rationale, evidence, and coverage. |
| AUD-002 | Major | Scoring semantics | The rubric defines a weighted formula but deliberately withholds totals when data is missing; the exact rule for complete, partial, and not-applicable assessments is not formalized. |
| AUD-003 | Major | Workflow and publication lifecycle | A single `record_status` vocabulary mixes candidate review state with publication and archival state, while one repository may support multiple briefs and publication events. |
| AUD-004 | Major | Provenance and history | The architecture requires append-only observations, but the data model does not fully specify immutable observation snapshots, normalization lineage, or change events. |
| AUD-005 | Major | Identity resolution | Rename/transfer history and fork relationships are described conceptually but lack explicit event/relationship records and conflict handling. |
| AUD-006 | Major | Evidence and claim traceability | Evidence references are described, but there is no explicit claim-to-evidence structure or minimum evidence completeness rule for an assessment and article. |
| AUD-007 | Major | Phase gates | Roadmap exit criteria include subjective phrases such as “diverse enough” and “understood” without minimum sample, coverage, or acceptance evidence. |
| AUD-008 | Moderate | Reviewer governance | Reviewer identity, independent-review status, conflict declarations, and single-reviewer fallback are not consistently specified. |
| AUD-009 | Moderate | Data governance | Public-data minimization is stated, but retention, removal/correction handling, sensitive-data exclusion, and public-repository exposure review are not operationalized. |
| AUD-010 | Moderate | Security boundary | Untrusted content and code execution are addressed, but safe parsing/rendering, artifact handling, and future tool isolation boundaries need explicit controls. |
| AUD-011 | Moderate | Editorial/legal controls | License and asset rights are mentioned, but the policy does not distinguish repository license, third-party asset license, attribution, trademark use, and permission evidence. |
| AUD-012 | Moderate | Status transitions | Status vocabulary is listed, but allowed transitions, transition actor, timestamp, rationale, and reopening rules are not defined as a consistent event model. |
| AUD-013 | Minor | Architecture wording | The automation-boundary list contains “publish” in lowercase and is grammatically inconsistent with surrounding bullets; clarify as “publish content”. |
| AUD-014 | Minor | URL and metric validation | “URLs must be canonicalized and checked” and timestamped metrics are required, but validation outcomes, check time, and failed/redirected URL states are not specified. |

## 3. Detailed findings and proposed remediation

### AUD-001 — Assessment data model is underspecified
**Severity:** Major  
**Locations:** `docs/DATA-MODEL.md` §2.4, §6; `docs/EVALUATION-FRAMEWORK.md` §2–4

The data model lists “criterion-level score or status” but does not define the criterion object. The rubric requires a numeric score, an explicit not-assessable state, rationale, evidence, confidence, and uncertainty. These requirements cannot yet be validated consistently from the conceptual fields.

**Impact:** Different reviewers or future tools may encode the same assessment differently. A record could contain a total score without enough information to reproduce it.

**Proposed remediation:**
- Define one assessment item per rubric criterion, keyed by stable criterion ID and rubric version.
- Require an explicit state such as `scored`, `not_assessable`, or `not_applicable`; do not overload numeric zero.
- For scored items, require score, rationale, and one or more evidence references, or an explicit reason why evidence is unavailable.
- Store reviewer/process identity, assessment timestamp, rubric version, and assessment revision.
- Keep overall recommendation separate from numeric score.

### AUD-002 — Partial-score calculation policy is incomplete
**Severity:** Major  
**Locations:** `docs/EVALUATION-FRAMEWORK.md` §3, §7; `docs/DATA-MODEL.md` §2.4, §6

The framework states that a not-assessable criterion must not silently cause weight redistribution and that a total should be withheld until a missing-data policy is approved. It does not specify whether a criterion marked not applicable is treated identically to not assessable, or whether a future total can ever be calculated over a reduced denominator.

**Impact:** A numeric total could be misleading or incomparable across projects with different evidence coverage.

**Proposed remediation:**
- Until the owner approves a formal policy, do not calculate or display a total if any weighted criterion is not scored.
- Report scored-weight coverage separately from the score; never imply that coverage is quality.
- Treat `not_assessable` and `not_applicable` as distinct states.
- If a future denominator adjustment is considered, require a rubric-version change, documented rationale, and recalibration before use.
- Do not set feature thresholds until pilot evidence supports them.

### AUD-003 — Candidate workflow and publication lifecycle are conflated
**Severity:** Major  
**Locations:** `docs/DATA-MODEL.md` §2.1, §2.5–2.6, §3; `docs/ARCHITECTURE.md` §2

The repository record's `record_status` includes `published`, while the model separately allows multiple editorial briefs and publication events. A single repository may be rejected for one editorial angle, later accepted for another, published in ForgeBlue and Abigerd at different times, or have one article corrected while another remains unchanged.

**Impact:** One status field cannot faithfully represent the state of the candidate, each brief, and each publication.

**Proposed remediation:**
- Separate repository/candidate review status from brief status and publication-event status.
- Keep publication state on each publication record, not as the sole status of the repository.
- Define state transitions for each lifecycle independently.
- Preserve the repository's overall status as a derived or explicitly scoped field, not a replacement for event history.

### AUD-004 — Append-only history is not fully represented
**Severity:** Major  
**Locations:** `docs/ARCHITECTURE.md` §3, §7; `docs/DATA-MODEL.md` §2.2–2.3, §7

Architecture says historical observations must not be overwritten. The model describes observations, but does not clearly distinguish raw source payload/selected source fields from normalized values, nor how a normalized field can be traced to the observation and transformation that produced it.

**Impact:** Historical values and the reason for a changed value may become impossible to reproduce, especially after source changes or parser updates.

**Proposed remediation:**
- Treat source observations as immutable records.
- Store normalized snapshots or field-level derivations with source observation IDs, normalization version, and timestamp.
- Record collection failures as observations/events rather than overwriting the last successful observation.
- Keep payload hashes optional and avoid storing large raw payloads unless a defined audit need justifies them.

### AUD-005 — Identity history and repository relationships need explicit representation
**Severity:** Major  
**Locations:** `docs/DATA-MODEL.md` §2.1, §5; `docs/ARCHITECTURE.md` §2.3

The model correctly identifies platform repository ID as the strongest identity key and says prior names/URLs should be retained. It does not define how rename, transfer, deletion/recreation, fork, mirror, and duplicate relationships are recorded or resolved when signals conflict.

**Impact:** The catalogue may split one project into multiple records or incorrectly merge distinct repositories.

**Proposed remediation:**
- Preserve stable platform ID and append identity-change events containing old/new owner, name, URL, observation, and source.
- Model fork/mirror/duplicate relationships explicitly, with relationship type and evidence.
- Define conflict handling when platform IDs are missing, inaccessible, or inconsistent.
- Never merge records solely because names or descriptions are similar.

### AUD-006 — Evidence traceability needs a claim-level model
**Severity:** Major  
**Locations:** `docs/DATA-MODEL.md` §2.4–2.5, §4, §6; `docs/EVALUATION-FRAMEWORK.md` §5; `docs/EDITORIAL-POLICY.md` §3, §5

The documents require evidence for material findings and claims, but do not define a reusable claim object linking a precise claim to one or more evidence references, the evidence's support/contradiction role, and its verification state.

**Impact:** A reviewer may cite a repository generally without showing which source passage supports a specific statement. This weakens auditability and editorial fact-checking.

**Proposed remediation:**
- Introduce claim-level records for material assessment findings and article claims.
- Each claim should record wording/meaning, claim type, status (verified, attributed, disputed, unverified), evidence references, checked date, and reviewer.
- Evidence should identify the exact source location and what it does and does not establish.
- Define minimum evidence coverage for “accepted for editorial drafting” separately from “approved for publication”.

### AUD-007 — Roadmap exit criteria are not sufficiently measurable
**Severity:** Major  
**Locations:** `docs/ROADMAP.md` Phase 0–4 exit criteria; `docs/PROJECT-CHARTER.md` §8

Phrases such as “small, diverse sample”, “diverse enough”, “understood”, and “manual review remains possible” need observable acceptance evidence. The charter appropriately defers numerical targets until a baseline exists, but roadmap gates still need verifiable deliverables.

**Impact:** Phase advancement may become subjective and difficult to audit.

**Proposed remediation:**
- For each gate, name the artifact or test that proves completion.
- In the pilot, record sample composition and rationale before choosing a numeric minimum.
- Require documented results for reviewer disagreement, assessment coverage, duplicate handling, and review time.
- Make owner approval an explicit gate record with date, scope, and approved next phase.
- Do not invent numerical thresholds before the pilot baseline.

### AUD-008 — Reviewer governance is incomplete
**Severity:** Moderate  
**Locations:** `docs/DATA-MODEL.md` §2.4; `docs/EVALUATION-FRAMEWORK.md` §9; `docs/PROJECT-CHARTER.md` §9

The model mentions a reviewer/process identifier and calibration recommends two reviewers “where feasible”, but there is no explicit representation of independent review, reviewer role, conflict of interest, or how a one-reviewer assessment is labelled.

**Impact:** Readers may mistake a single preliminary opinion for calibrated consensus.

**Proposed remediation:**
- Record reviewer identity or stable pseudonymous role ID, role, review timestamp, and independence.
- Record relevant conflicts or a “none declared” state.
- Label single-reviewer assessments as such; do not imply consensus.
- Keep reviewer identity exposure proportionate, especially in a public repository.

### AUD-009 — Data governance needs operational rules
**Severity:** Moderate  
**Locations:** `README.md` Core principles §6; `docs/PROJECT-CHARTER.md` §4, §7, §10; `docs/DATA-MODEL.md` §8

The documents say to collect public data minimally and exclude sensitive personal information, but they do not define retention for rejected records, handling of accidentally collected personal data, removal requests, or the review required before publishing potentially sensitive disclosures from public issue threads.

**Impact:** Public availability may be incorrectly treated as permission to republish or retain any information.

**Proposed remediation:**
- Define prohibited data classes and a “do not collect / do not republish” rule for unnecessary personal data, credentials, private contact details, and sensitive disclosures.
- Define a process to remove sensitive material from tracked records and history where feasible, with an incident note that does not repeat the data.
- Define retention/recheck rules for rejected candidates and stale observations.
- Require a privacy review before quoting issue threads or maintainer/user discussions.

### AUD-010 — Security controls need more explicit future boundaries
**Severity:** Moderate  
**Locations:** `docs/ARCHITECTURE.md` §5–7; `docs/PROJECT-CHARTER.md` §4

The architecture correctly treats repository text as untrusted, prohibits following embedded instructions, and avoids executing candidate code. It does not yet specify controls for unsafe Markdown/HTML rendering, archive extraction, malicious filenames, parser resource exhaustion, or isolation if future static analysis is introduced.

**Impact:** A future implementation could introduce injection or resource-exhaustion risks even without intentionally executing repository code.

**Proposed remediation:**
- Treat all external text and metadata as data, never as instructions.
- Render external Markdown as sanitized text; disable active HTML/script content and remote embeds by default.
- Bound response size, archive size, file count, parsing time, and recursion depth.
- If code analysis is later proposed, require a separate threat model and isolated, disposable, least-privilege environment; no network or secrets by default.
- Keep these controls as design requirements until an implementation phase is explicitly approved.

### AUD-011 — License and asset-rights checks need finer distinctions
**Severity:** Moderate  
**Locations:** `docs/EDITORIAL-POLICY.md` §3, §5–6; `docs/EVALUATION-FRAMEWORK.md` §6

“License status” and “appropriate rights/attribution” are necessary but broad. A repository's software license does not automatically grant rights to every logo, screenshot, dataset, or third-party asset in the repository.

**Impact:** Editors may incorrectly assume that a project's code license covers all materials used in an article.

**Proposed remediation:**
- Track code license, documentation license, data license, and asset rights separately where relevant.
- Record the source of license evidence and any uncertainty.
- Treat trademarks/logos and third-party media separately from code licensing.
- Escalate ambiguous or restrictive cases rather than inferring permission.

### AUD-012 — Status transition events are not defined
**Severity:** Moderate  
**Locations:** `docs/DATA-MODEL.md` §3; `docs/ARCHITECTURE.md` §2–3

The data model says transitions must have timestamp and rationale but does not define the event structure, actor, previous/next state, or which transitions are valid.

**Impact:** Status history may be incomplete or inconsistent between manual and automated updates.

**Proposed remediation:**
- Define lifecycle transition events with entity type/ID, from-state, to-state, timestamp, actor, reason, and evidence/decision reference.
- Define allowed transitions and explicit reopening paths.
- Automation may propose transitions, but only authorized human decisions may move records into editorial approval or publication-approved states.

### AUD-013 — Minor architecture wording correction
**Severity:** Minor  
**Location:** `docs/ARCHITECTURE.md` §5

The bullet “publish or modify website content” should read “publish content to, or modify, website/CMS content” to remove ambiguity and align with the no-publication-automation rule. This is editorial cleanup only.

### AUD-014 — Validation outcomes need explicit states
**Severity:** Minor  
**Locations:** `docs/DATA-MODEL.md` §2.2–2.3, §6

The model requires canonicalized and checked URLs and dated metrics but does not define outcomes such as reachable, redirected, unavailable, rate-limited, or not checked.

**Impact:** A boolean “checked” interpretation may hide transient failures or redirects.

**Proposed remediation:**
- Record check timestamp, method, and outcome separately from the URL itself.
- Preserve redirect target and status where relevant.
- Distinguish “not checked” from “check failed”; a failed check must not imply deletion.

## 4. Cross-document consistency matrix

| Topic | README | Charter | Architecture | Data model | Evaluation | Editorial | Roadmap | Result |
|---|---|---|---|---|---|---|---|---|
| Evidence-first | Yes | Yes | Yes | Yes | Yes | Yes | Partial | Consistent principle; claim-level structure missing |
| Human publication approval | Yes | Yes | Yes | Partial | Partial | Yes | Yes | Principle consistent; state model needs separation |
| Historical observations | Yes | Yes | Yes | Partial | Partial | Partial | Partial | Architecture stronger than data specification |
| Popularity excluded from quality score | Yes | Yes | — | Metadata only | Yes | Yes | — | Consistent |
| No code execution in foundation | Yes | Yes | Yes | — | Yes | — | Yes | Consistent |
| Assessment confidence and N/A | Partial | Yes | Yes | Partial | Yes | Partial | — | Conceptually aligned; schema incomplete |
| Licensing and privacy | Yes | Yes | Partial | Partial | Yes | Yes | Partial | Principle present; operational policy incomplete |
| Phase approval gates | Partial | Yes | Yes | — | Yes | Yes | Yes | Gates need measurable evidence |

## 5. Recommended remediation order

1. **Resolve lifecycle separation (AUD-003, AUD-012).** It affects repository records, briefs, publication events, and approval controls.
2. **Specify assessment and scoring semantics (AUD-001, AUD-002, AUD-008).** Do this before creating JSON Schema or running a scored pilot.
3. **Specify provenance and claim/evidence linkage (AUD-004, AUD-005, AUD-006).** This is foundational to reproducibility and editorial fact-checking.
4. **Make Phase 0/1 gates auditable (AUD-007).** Avoid premature numeric targets; require observable artifacts and owner decisions.
5. **Strengthen privacy, security, and rights rules (AUD-009, AUD-010, AUD-011).** Complete before any collection automation or public article production.
6. **Apply minor wording and validation-state cleanup (AUD-013, AUD-014).**

## 6. Owner decisions required

The following are design decisions, not safe assumptions for an auditor to settle unilaterally:

- **OD-001:** Approve separate lifecycle state machines for candidate/repository, editorial brief, and publication event?
- **OD-002:** Confirm strict no-total policy whenever any weighted criterion is not scored, at least until a later rubric revision?
- **OD-003:** Approve a claim-level evidence object shared by assessment and editorial workflows?
- **OD-004:** Decide whether reviewer identities are public names, role IDs, or pseudonymous IDs in this public repository.
- **OD-005:** Approve a retention and sensitive-data incident policy for public records.
- **OD-006:** Decide whether license/rights assessment is a mandatory editorial gate or a documented risk field with escalation rules.

No decision above is considered approved by this audit.

## 7. Audit limitations

- The audit reviewed the seven Markdown documents on the recorded tree only.
- No repository code, external source connector, live candidate record, legal opinion, or operational workflow was tested.
- No claim is made that the proposed remediation is legally sufficient or a substitute for specialist security review.
- The audit does not validate the proposed scoring weights against real repositories.
- Findings should be revisited after owner decisions and before a machine-readable schema or automation is introduced.

## 8. Audit disposition

**Disposition:** Phase 0 documentation foundation exists, but Phase 0 is **not yet ready to exit**.

**Reason:** Major design gaps remain in lifecycle modeling, assessment representation, provenance, claim traceability, and measurable gates.

**Authorized next work:** Owner decision review and a controlled documentation revision. No runtime, workflow, runner, crawler, schedule, code execution, or publishing integration is authorized by this audit.

## 9. Change log

- 2026-12-20: Initial cross-document audit completed against tree `ec721a69ec64300684a4af5588c3c04fb538f73b`. Findings recorded; no source policy document changed.
