# 🔒 Security policy

Please do not report security problems in public issues.

## 🔒 Reporting

Use the button "Report a vulnerability" in the security section of the repository. Only the
maintainers see the report. This is a small project and promises no response time. We agree on a
date with you before anything is published.

## 📦 Supported versions

The latest release of each repository, or its main branch where there are no releases. A fix comes
as a new release; published releases never change. The section Security of its changelog, which is
also the text of the release on GitHub, says what was fixed. To hear of new releases, watch the
repository.

## 🎯 Scope

What matters most is code that runs on other people's machines:

- the audit, which runs the kit's checks against repositories;
- the kit of `handbook-base`, whose hooks, workflows and scripts land in adopters' repositories;
- the build and check tools of the base repositories, and the release tools of `common`, which every
  base ships.

What the audit guarantees and what it does not is described in the [threat model][threat-model] of
`handbook-base`.

[threat-model]: https://github.com/openconventions/handbook-base/blob/main/spec/deviations.md#threat-model
