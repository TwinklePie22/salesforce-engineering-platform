# Documentation Standards

## Purpose

Keep engineering documentation accurate, reviewable, and maintainable across SEP and application repositories. Store technical documentation with the code or metadata it describes. Use Confluence for collaboration and project communication without creating a conflicting technical source of truth.

## Document metadata

Every substantial document should include the fields that apply:

| Field | Guidance |
| --- | --- |
| Document ID | Use a unique, permanent ID when the document is registered. Never reuse a retired ID. |
| Title | State the subject clearly. |
| Project | Identify SEP or the consuming application. |
| Version | Match the document or platform release convention. |
| Status | Use Draft, Review, Approved, Implemented, or Maintained as appropriate. |
| Last updated | Use an ISO date (`YYYY-MM-DD`). |
| Purpose and scope | Explain why the document exists and what it covers. |
| Related documents | Link to relevant requirements, standards, workflows, or decisions. |
| Revision history | Record meaningful changes and the associated release or pull request. |

Small reference files, templates, and examples may omit fields that would add no useful context. Templates should make required fields clear to their users.

## IDs

Assign IDs from the relevant namespace and record them in the document registry before relying on them in other documents. IDs are permanent and must not be reused, even if a document is retired.

| Prefix | Document type |
| --- | --- |
| `SEP-DOC` | General engineering documentation |
| `SEP-STD` | Engineering standards |
| `SEP-WF` | Workflows |
| `SEP-TMP` | Templates |
| `SEP-ADR` | Architecture Decision Records |

Write IDs as the prefix plus a three-digit sequence, for example `SEP-DOC-001`. Keep the registry accurate as documents are added, renamed, or retired.

## Writing and maintenance

- Write for the person who needs to perform or understand the work.
- Use clear headings, direct language, and consistent terminology.
- Prefer relative links to files in the same repository and verify that linked paths exist.
- Label proposals and unresolved choices clearly; do not present plans as implemented behavior.
- Include examples when they remove ambiguity, and keep examples aligned with current standards.
- Update affected documentation in the same change as the implementation or decision.
- Review substantial documentation changes through the normal pull request process.
