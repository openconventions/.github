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
4. Say which version a change needs, see the [release contract][releases]: a new `MUST` rule, a
   renamed file or token and a removed name are major changes; before version 1.0, a minor version
   may hold them too.

## 🤖 Changes written with AI

They are welcome; this project is written with AI agents itself. Say in the pull request that you used
one and for what. You have read and understood the whole change and can answer questions about it. We
close pull requests that nobody has read before sending.

## 🔧 Setup and checks

Every repository has a dev shell for [Nix](https://nixos.org/download/) with flakes turned on
(`nix develop`, or direnv) and one check gate, `scripts/check`, which runs inside it. Without Nix,
open the pull request anyway: the gate runs there too, for your first one after we have approved the
run. A pull request is ready when the gate is green.

Most repositories commit their release in `dist/`. Nobody edits it by hand: `scripts/build` writes
it, and the gate fails when it is out of date. Without Nix, leave it alone and say so; we build it
for you.

## 🧭 Where things are

- Rules for AI agents: each repository's `AGENTS.md`.
- Decisions and why they were taken: [`docs/decisions`][decisions] of the repository `handbook`.
- Documentation: the README of each repository lists its guides and specification; start with
  [handbook-base](https://github.com/openconventions/handbook-base#-documentation).
- Questions: open an issue in the repository concerned.

## 📜 Licence of contributions

By opening a pull request you confirm that you may submit it under these licences, also where parts
of it were written with AI or come from elsewhere. Contributions are licensed as stated in each
repository's `REUSE.toml`:

- catalogue texts, specifications and documentation under CC BY 4.0;
- tools, code and schemas under Apache-2.0;
- the kit of `handbook-base` under CC0-1.0.

We take no contributions to the artwork of `brand`, whose [rights are reserved][rights].

[releases]: https://github.com/openconventions/common/blob/main/spec/releases.md#versioning
[decisions]: https://github.com/openconventions/handbook/tree/main/docs/decisions
[rights]: https://github.com/openconventions/brand/blob/main/RIGHTS.md
