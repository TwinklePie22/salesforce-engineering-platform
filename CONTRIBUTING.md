# Contributing

Thanks for helping improve the Salesforce Engineering Platform (SEP). SEP is a personal engineering platform; contributions should improve reusable guidance without adding application-specific business logic here.

## Before you start

- Check the existing [standards](./standards/) and [workflows](./workflows/) that apply to your change.
- For planned work, make sure it meets the [Definition of Ready](./docs/governance/Definition_of_Ready.md).
- Keep a change focused and explain its user or engineering outcome.
- For a significant architecture or policy change, document the options and decision in an ADR.

## Make and review a change

1. Create a branch from the repository's active integration branch. See [Git Flow](./workflows/Git_Flow.md).
2. Update the relevant documentation and examples with the change.
3. Check Markdown formatting, links, examples, and any applicable automated checks.
4. Open a pull request using the repository template. Describe the change, its rationale, and verification.
5. Address review feedback and wait for required approvals and checks before merge.

Follow the [Definition of Done](./docs/governance/Definition_of_Done.md) when closing work. Tailor verification to the change; a documentation-only update does not need a Salesforce deployment.

## Scope

Reusable standards, templates, architecture guidance, and workflows belong in SEP. Application-specific requirements, business logic, Salesforce metadata, and app-specific decisions belong in that application's repository.
