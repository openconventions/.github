# 🤝 Contributing to Open Conventions

Thank you for helping. Most of these conventions come from the daily work of eight organisations
around the maintainer; nobody else has adopted them yet. A pack that no organisation has tried yet
says so.

## 💡 Proposing a change

1. Open an issue that describes the problem and where it came from. A convention needs a concrete
   reason, not a preference.
2. Formulate it neutrally: no names of organisations, products or customers, examples with
   fictional names.
3. Open a pull request in English with a Conventional Commits title and an entry under
   "Unreleased" where the repository has a `CHANGELOG.md`.
4. Say which version a change needs (see the release contract in `common`, file
   `spec/releases.md`): a new `MUST` rule, a renamed file or token and a removed name are major
   changes.

## 🤖 Changes written with AI

They are welcome; this project is written with AI agents itself. Say in the pull request that you used
one and for what. You have read and understood the whole change and can answer questions about it. We
close pull requests that nobody has read before sending.

## 🔧 Setup and checks

Every repository has a dev shell for [Nix](https://nixos.org/download/) with flakes turned on
(`nix develop`, or direnv) and one check gate, `scripts/check`, which runs inside it. Without Nix,
open the pull request anyway: the gate runs there too, except in `examples`, where we run it. A
pull request is ready when the gate is green.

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
