# 🔒 Security policy

Please do not report security problems in public issues.

## 🔒 Reporting

Once the repositories are public, report problems privately through GitHub's private
vulnerability reporting: the "Report a vulnerability" button on the repository's Security tab. We
confirm receipt within seven days and agree on a disclosure date with you before anything is
published. Until then the repositories are private and there are no outside users.

## 📦 Supported versions

There are no public releases yet. Once there are, the latest release of each repository is
supported (before 1.0).

## 🎯 Scope

What matters most is code that runs on other people's machines:

- the audit, which runs the kit's checks against repositories;
- the kit of `handbook-base`, whose hooks, workflows and scripts land in adopters' repositories;
- the build, check and release scripts of the base repositories.

What the audit guarantees and what it does not is described in the threat model of
`handbook-base`, file `spec/deviations.md`, section "Threat model".
