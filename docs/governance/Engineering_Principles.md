# Engineering Principles

| Field | Value |
| --- | --- |
| Project | Salesforce Engineering Platform (SEP) |
| Document ID | SEP-DOC-001 |
| Version | 0.2.0 |
| Status | Draft |

## Purpose

These principles guide decisions across SEP and the applications that adopt it. They set direction; the standards and workflows linked below provide the operational detail.

## Principles

### 1. Keep responsibilities separate

SEP owns reusable engineering guidance, templates, and workflows. Each application repository owns its business requirements, Salesforce metadata, and application-specific architecture.

### 2. Design before implementation

Clarify the problem, constraints, and acceptance criteria before building. Record architecture decisions that materially affect structure, security, data, integrations, or operations.

### 3. Document decisions and behavior

Keep documentation with the code it describes. Update it when behavior, interfaces, operations, or decisions change. Use Confluence for collaboration and project communication without maintaining a conflicting technical source of truth.

### 4. Reuse deliberately

Promote a pattern into SEP when it is useful across projects and can be supported as shared guidance. Prefer a clear, maintainable solution over abstraction added only for hypothetical reuse.

### 5. Prefer simplicity and maintainability

Meet the requirements with the smallest design that remains understandable, secure, and supportable. Make trade-offs explicit when a constraint requires additional complexity.

### 6. Automate repeatable work

Use automation for repeatable validation, quality checks, and delivery steps when it reduces error and is practical to maintain. Keep credentials out of source control and make production controls explicit.

### 7. Treat source control as the engineering record

Version-control source, Salesforce metadata, standards, and technical documentation. Review changes through pull requests and keep release history traceable to reviewed changes.

### 8. Build in quality and security

Define acceptance criteria and suitable verification before implementation. Apply least privilege, protect sensitive data, and consider failure, recovery, and observability where the design needs them.

### 9. Improve the platform from experience

Use lessons from application delivery to improve SEP. Adopt changes through review and record material changes so projects can understand their impact.

## Engineering lifecycle

```text
Understand → Ready → Design → Implement → Verify → Review → Release → Maintain
```

The lifecycle is tailored to the change. A documentation-only update does not require deployment; a production change does require the applicable release and deployment controls.

## Related guidance

- [Definition of Ready](./Definition_of_Ready.md)
- [Definition of Done](./Definition_of_Done.md)
- [Code Review Checklist](./Code_Review_Checklist.md)
- [Architecture Review Checklist](./Architecture_Review_Checklist.md)
- [Release Checklist](./Release_Checklist.md)
- [Documentation Standards](../../standards/Documentation_Standards.md)
