# Versioning Strategy

## Semantic versions

SEP and each application repository use independent [Semantic Versioning](https://semver.org/) histories. A version has the form `MAJOR.MINOR.PATCH`:

- Increment **MAJOR** for incompatible changes to published guidance or interfaces.
- Increment **MINOR** for backward-compatible capabilities or guidance.
- Increment **PATCH** for backward-compatible fixes and clarifications.

Use `0.y.z` while a repository is in initial development. A `1.0.0` release indicates the project considers its published surface stable enough to apply the compatibility rules above.

## Tags

Tag each repository's releases with a leading `v`, for example:

```text
v0.1.0
v0.2.0
v1.0.0
```

SEP and application versions are independent because each repository has its own release history. Do not create an application release tag in the SEP repository. Release notes and the changelog should identify the version represented by each tag.

## Creating and pushing a release tag

After the release commit has been reviewed and merged, create and push its tag:

```bash
git tag -a v0.1.0 -m "SEP v0.1.0"
git push origin v0.1.0
```

Use the corresponding project name in the tag message for application repositories. Create a tag only when the release checklist is complete and the version has been approved for release.
