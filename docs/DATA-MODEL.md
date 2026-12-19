# Data Model

**Document status:** Draft for review  
**Version:** 0.1.0-draft  
**Last reviewed:** 2026-12-20

## 1. Requirements

The data model must support canonical identity, provenance, historical observations, independent assessments, editorial reuse, and publication tracking. It must not conflate repository metadata with reviewer conclusions.

## 2. Proposed record types

### 2.1 Repository identity

Minimum proposed fields:

| Field | Meaning |
|---|---|
| `record_id` | Stable OSR identifier, independent of repository name |
| `platform` | Platform identifier; initially `github` |
| `canonical_url` | Canonical repository URL |
| `owner_login` | Current owner/account name |
| `repository_name` | Current repository name |
| `platform_repository_id` | Stable numeric/platform ID when available |
| `first_discovered_at` | First known discovery timestamp |
| `record_status` | Current OSR workflow status |

### 2.2 Source observation

Each retrieval should be represented as a dated observation, not an unqualified current fact.

Proposed fields:
- `observation_id`
- `record_id`
- `observed_at` (UTC timestamp)
- `source_type` and `source_url`
- `retrieval_method` / tool version where relevant
- `payload_hash` where practical
- `observed_fields`
- `collection_warnings`

### 2.3 Repository metadata

Potential fields include description, primary language, topics, license identifier, default branch, creation/update timestamps, archived status, stars, forks, open issues, releases, and public documentation links.

Every metric must include an observation timestamp and source. Counts are time-dependent and must never be presented without an as-of date.

### 2.4 Assessment

Proposed fields:
- `assessment_id`, `record_id`, `assessment_version`
- reviewer or process identifier
- assessment date
- rubric version
- criterion-level score or status
- evidence references for each material finding
- confidence and uncertainty
- strengths, weaknesses, risks, and unanswered questions
- recommendation and rationale

### 2.5 Editorial brief

Proposed fields:
- `brief_id`, `record_id`, target publication
- target audience, language, format, angle
- verified claims and supporting references
- caveats and limitations
- proposed headline and outline
- editorial owner and status

### 2.6 Publication event

Proposed fields:
- `publication_id`, `record_id`, `brief_id`
- destination publication and URL
- approval identity and timestamp
- publication timestamp
- content revision
- next factual recheck date

## 3. Workflow status vocabulary

Suggested statuses:
- `discovered`
- `screening`
- `under_review`
- `accepted`
- `rejected`
- `published`
- `archived`
- `needs_recheck`

Status transitions must be recorded with timestamp and rationale. A rejected candidate may be reconsidered if new evidence appears.

## 4. Evidence references

Evidence should point to a specific source and, where possible, a stable location such as a file path, heading, release, commit, issue, or documentation section. Record access date because external content can change.

Evidence classification:
- `primary`: repository-owned documentation, source, release, issue, or maintainer statement.
- `independent`: third-party technical review, benchmark, or reporting.
- `derived`: calculation or inference based on cited observations.
- `reviewer_observation`: direct observation made during review, with method.
- `unverified`: lead requiring confirmation; not suitable as a factual publication claim.

## 5. Identity and deduplication

Use platform repository ID when available as the strongest GitHub identity key. Also preserve canonical URL and current owner/name. Repository transfers and renames should update the current identity while retaining prior observed names/URLs in history. Forks must be explicitly identified and not automatically treated as independent original projects.

## 6. Data quality rules

- Required identity fields must be validated before acceptance.
- URLs must be canonicalized and checked.
- Timestamps must use ISO 8601 UTC.
- Missing values must remain missing; do not infer them.
- Unknown license is not equivalent to no license or an open-source license.
- A README badge is not sufficient proof of license, security, or compatibility.
- Metric values must retain observation time and source.
- All score values must identify the rubric version.
- Editorial claims must map to evidence references.

## 7. Storage proposal

For the initial pilot, use one structured record per repository (JSON or YAML) and separate Markdown review/brief documents only where narrative detail is needed. Avoid committing large raw API payloads unless there is a clear audit requirement. Store compact observations and source references instead.

Exact schema files should be created only after this conceptual model is reviewed.

## 8. Open questions

- JSON or YAML for canonical records?
- One file per repository or partitioned by status/category?
- How much historical metadata is worth retaining?
- Should scores be integers, decimals, or qualitative bands?
- What retention policy applies to rejected candidates?
- How should sensitive security disclosures or personal data found in public issue threads be excluded?

## 9. Change log

- 2026-12-20: Initial conceptual data model drafted; machine schema intentionally deferred pending review.
