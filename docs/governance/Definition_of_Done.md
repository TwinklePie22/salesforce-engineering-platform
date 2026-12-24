# Definition of Done

| Field | Value |
| --- | --- |
| Project | Salesforce Engineering Platform (SEP) |
| Version | 0.2.0 |
| Status | Draft |

## Purpose

This checklist defines the evidence needed to close work. Apply only the criteria relevant to the change, and record any agreed exception with its reason and follow-up owner.

## Completion criteria

### Outcome

- [ ] The agreed scope and acceptance criteria are met, or any change in scope is reviewed and recorded.
- [ ] The result is usable by its intended audience and does not leave known blocking defects.

### Documentation and design

- [ ] User-facing, developer, and operational documentation affected by the change is updated.
- [ ] Architecture documentation or an ADR is updated or created when the change introduces or alters a significant decision.
- [ ] Links, examples, and configuration instructions affected by the change have been reviewed.

### Implementation and verification

- [ ] The implementation follows applicable naming, coding, documentation, and security standards.
- [ ] Appropriate automated checks and tests pass; their results are available to reviewers.
- [ ] Manual verification is completed where automation does not cover the acceptance criteria.
- [ ] Salesforce changes are checked in the relevant org and with the relevant permissions when applicable.
- [ ] Mobile behavior is verified when the change affects a mobile requirement or user flow.

### Review and release

- [ ] The change has been reviewed and required approvals are recorded.
- [ ] CI and required deployment checks pass for the target stage.
- [ ] Deployment, rollback, or operational instructions are updated when affected.
- [ ] Changelog, release notes, and version are updated when required by the release policy.
- [ ] The work item is closed with links to the change and relevant verification evidence.

## Applicability

Deployment and release criteria apply to changes being deployed or released. A documentation-only change can be done after review and applicable checks without a Salesforce deployment. A failing check must be fixed or explicitly waived through the repository's review process before closure.

## Related guidance

- [Engineering Principles](./Engineering_Principles.md)
- [Definition of Ready](./Definition_of_Ready.md)
- [Code Review Checklist](./Code_Review_Checklist.md)
- [Release Checklist](./Release_Checklist.md)
