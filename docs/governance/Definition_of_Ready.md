# Definition of Ready

| Field | Value |
| --- | --- |
| Project | Salesforce Engineering Platform (SEP) |
| Version | 0.2.0 |
| Status | Draft |

## Purpose

This checklist helps a contributor decide whether work can start with enough clarity to make useful progress. Apply it in proportion to the size and risk of the change; small documentation corrections do not need a full project plan.

## Ready criteria

Before implementation begins, confirm the applicable items:

### Problem and scope

- [ ] The problem, user need, or maintenance outcome is clear.
- [ ] The intended outcome and boundaries are stated, including notable exclusions where ambiguity is likely.
- [ ] Acceptance criteria describe observable results and how they will be checked.

### Design and dependencies

- [ ] Relevant standards, existing behavior, and related documentation have been reviewed.
- [ ] A design is available when the change affects architecture, data, security, integrations, or operations.
- [ ] Dependencies, assumptions, constraints, and material risks are identified.
- [ ] Required decisions have an owner and a path to resolution; unresolved decisions that block safe implementation are closed first.

### Delivery plan

- [ ] The work is small enough to review, or has been split into reviewable steps.
- [ ] The target repository and appropriate branch or work item are known.
- [ ] The verification approach is clear, including any needed Salesforce org, data, permissions, or test fixtures.
- [ ] Required access and environments are available, or an owner and plan exist to obtain them.

## Tailoring

For a documentation-only change, focus on scope, source accuracy, links, and review. For code or metadata, include design, security, test, and deployment considerations that apply. For a risky change, resolve blocking questions before implementation rather than treating an unchecked box as approval.

## Related guidance

- [Engineering Principles](./Engineering_Principles.md)
- [Definition of Done](./Definition_of_Done.md)
- [Code Review Checklist](./Code_Review_Checklist.md)
