# 🤝 Contributing to Open Conventions

Thank you for helping. These conventions grow from what proves itself in real organisations.

## 💡 Proposing a change

1. Open an issue that describes the problem and where it came from. A convention needs a concrete
   reason, not a preference.
2. Formulate it neutrally: no names of organisations, products or customers, examples with
   fictional names.
3. Open a pull request in English with a Conventional Commits title and an entry in the
   repository's `CHANGELOG.md` under "Unreleased".
4. Say which version a change needs (see the release contract in `common`, file
   `spec/releases.md`): a new `MUST` rule, a renamed file or token and a removed name are major
   changes.

## 🔧 Setup and checks

Every repository has a Nix dev shell (`nix develop`, or direnv) and one check gate,
`scripts/check`, which runs inside it. A pull request is ready when the gate is green.

## 🧭 Where things are

- Rules for AI agents: each repository's `AGENTS.md`.
- Decisions and why they were taken: the repository `handbook`, folder `docs/decisions`.
- Documentation: [openconventions.github.io](https://openconventions.github.io).
- Questions: open an issue in the repository concerned.

## 📜 Licence of contributions

Contributions are licensed as stated in each repository's `REUSE.toml`:

- catalogue texts, specifications and documentation under CC BY 4.0;
- tools, code and schemas under Apache-2.0;
- the kit of `handbook-base` under CC0-1.0.
