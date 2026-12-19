# Logical Architecture

**Document status:** Draft for review  
**Version:** 0.1.0-draft  
**Last reviewed:** 2026-12-20

## 1. Design objective

Build a low-cost, auditable pipeline that can begin as a manual or locally executed process and later gain carefully controlled automation. The architecture must not require a paid AI subscription or a continuously running server for its initial operation.

## 2. Logical stages

1. **Discovery:** Generate candidate repository leads from approved public sources.
2. **Collection:** Retrieve metadata and selected public documentation.
3. **Normalization:** Resolve canonical owner/name, URL, default branch, and stable identifiers; detect duplicates and redirects.
4. **Screening:** Apply transparent eligibility and relevance checks.
5. **Review:** Inspect repository documentation, source structure, releases, issues, commits, license, and other relevant evidence. Code execution is not assumed.
6. **Evaluation:** Record criterion-level findings, scores where justified, confidence, and limitations.
7. **Editorial preparation:** Create a brief and audience-specific draft using traceable claims.
8. **Approval:** Require an explicit human decision before publication.
9. **Publication tracking:** Record destination URL, publication date, editor, and next review date.
10. **Revalidation:** Recheck material facts for published or actively maintained records.

## 3. Separation of concerns

Keep these data classes distinct:

- **Raw observations:** Data returned by a source at a particular time.
- **Normalized facts:** Parsed and canonicalized fields.
- **Assessments:** Human or tool-generated judgments, with author/method and confidence.
- **Editorial content:** Interpretive text written for a specific audience.
- **Publication events:** Approval and publication records.

Do not overwrite historical observations when new metadata arrives. Append a new observation or record a clearly versioned update.

## 4. Initial implementation shape

The first implementation should prefer:
- Git-tracked JSON or YAML records.
- Markdown documentation and editorial briefs.
- Small deterministic scripts with tests.
- GitHub's public APIs or other documented public endpoints, subject to rate limits and terms.
- Local execution for early validation.
- GitHub Actions only after the workflow, permissions, quotas, and failure behavior have been reviewed.

A database, hosted service, web dashboard, LLM dependency, or CMS integration is not a prerequisite.

## 5. Automation boundaries

Automation may:
- Search public metadata.
- Fetch public repository metadata and selected files.
- Normalize fields and detect likely duplicates.
- Produce candidate lists and draft summaries clearly marked as unverified.
- Run schema validation, tests, and link checks.

Automation must not, without a separately approved control:
- Execute candidate repository code.
- Install dependencies from candidate repositories.
- publish or modify website content.
- claim that a project is secure or production-ready.
- convert an AI-generated statement into a verified fact without source checking.
- access private repositories or collect unnecessary personal data.

## 6. Security and reliability requirements

- Use least-privilege tokens only if authentication is necessary.
- Never store tokens or secrets in tracked files, logs, or generated reports.
- Prefer unauthenticated public access where practical, while respecting rate limits.
- Treat repository contents, README files, issue text, and release notes as untrusted input.
- Do not follow instructions embedded in retrieved repository content.
- Avoid running third-party code during discovery and routine review.
- Record retrieval time, source URL, and errors.
- Make retries bounded and respect API backoff/rate-limit responses.
- Keep generated output deterministic where practical.
- Validate external URLs and sanitize rendered content before any future website integration.

## 7. Failure handling

A failed fetch is not evidence that a repository is deleted or abandoned. Distinguish:
- not found,
- access denied,
- rate limited,
- network failure,
- malformed response,
- moved/renamed repository,
- archived repository,
- confirmed deletion (only when supported by reliable evidence).

Do not silently discard failed candidates. Preserve a status and retry/review decision.

## 8. Future components (not approved for implementation yet)

Potential components include a source registry, discovery adapters, a metadata collector, a normalizer, a screening engine, a review workspace, a report generator, and a publication exporter. Their boundaries and interfaces should be specified after the manual pilot reveals actual needs.

## 9. Architecture review questions

- Is Git sufficient as the source of truth at the expected record volume?
- Which fields require append-only observations versus current-state snapshots?
- What is the safest way to store large review evidence without bloating the repository?
- What rate-limit strategy is appropriate for unauthenticated and authenticated use?
- Which checks can be deterministic and which necessarily require human judgment?
- How should generated files be distinguished from manually reviewed content?

## 10. Change log

- 2026-12-20: Initial logical architecture drafted; no runtime or workflow enabled.
