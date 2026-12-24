# Git Flow

| Field | Value |
| --- | --- |
| Project | Salesforce Engineering Platform (SEP) |
| Status | Draft |

## Branches

- `main` contains reviewed, releasable changes.
- `develop` is the integration branch for ongoing work.
- `feature/<short-name>` holds focused changes and merges through a pull request to `develop`.
- `release/<version>` may be used to prepare a release when release coordination requires a stabilization period.
- `hotfix/<short-name>` may be branched from `main` for an urgent production fix and merged back to both `main` and `develop`.

## Change flow

```text
feature/* → pull request → develop → release preparation → pull request → main → tagged release
```

Use pull requests for review and required checks. Do not push routine feature work directly to `main`. Follow the [pull request process](./Pull_Request_Process.md) and the applicable release checklist.

## Pending decision

The role of a separate `integration` branch in addition to `develop` remains open. Until that decision is recorded, `develop` is the integration branch described here. Update this workflow and the branching standard after the decision is approved.
