# Contributing to Open Conventions

Thank you for helping. These conventions grow from what proves itself in real organisations.

## Proposing a change

1. Open an issue that describes the problem and where it came from. A convention needs a concrete
   reason, not a preference.
2. Formulate it neutrally: no names of organisations, products or customers, examples with
   fictional names.
3. Open a pull request in English with a Conventional Commits title and an entry in the
   repository's `CHANGELOG.md` under "Unreleased".
4. Say which version a change needs (see the release contract in `handbook-base`): a new `MUST`
   rule, a renamed file or token and a removed name are major changes.

## Checks

Every repository has one check gate, `scripts/check`, which runs inside the Nix dev shell. A pull
request is ready when it is green.

## Licence of contributions

Contributions to code and schemas are licensed under Apache-2.0, contributions to specifications,
catalogues and documentation under CC BY 4.0, as stated in each repository's `REUSE.toml`.
