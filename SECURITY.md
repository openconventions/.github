# 🔒 Security policy

Please do not report security problems in public issues.

## 🔒 Reporting

Use the button "Report a vulnerability" in the security section of the repository. Only the
maintainers see the report. This is a small project and promises no response time. We agree on a
date with you before anything is published.

## 📦 Supported versions

The latest release of each repository. A fix comes as a new release; published releases never change.

## 🎯 Scope

What matters most is code that runs on other people's machines:

- the audit, which runs the kit's checks against repositories;
- the kit of `handbook-base`, whose hooks, workflows and scripts land in adopters' repositories;
- the build, check and release scripts of the base repositories.

What the audit guarantees and what it does not is described in the threat model of
`handbook-base`, file `spec/deviations.md`, section "Threat model".
