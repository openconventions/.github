# Changelog

All notable changes to this repository are documented here. The format follows
[Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Repository scaffold: dev shell, check gate, licences (REUSE), agent instructions.
- `profile/README.md` lists the repository `common`, which holds what every base shares.
- `profile/external/brand/`: the logo, vendored from the release of `brand`.

### Changed

- The contributing guide says where the conventions come from, and how to take part without Nix.
- `SECURITY.md` promises no response time any more, `CONTRIBUTING.md` says what is expected of changes
  written with AI, and the profile says that most of the work was written with AI agents and who
  answers for it.
- This repository follows the handbook of the project, vendored in `external/handbook/`: a
  declaration in `repository.toml`, the same check gate as the other repositories and Git hooks.
- `profile/README.md` describes conventions that organisations adopt (not inherit), the audience,
  the pre-release status and where to start.
- `SECURITY.md` states that reports go through private vulnerability reporting, the supported
  versions, where a fix is announced and the scope that matters most.
- `CONTRIBUTING.md` points to the release contract in `common`, names the licences of the kit,
  the dev shell, the agent rules and where decisions and questions go.
- `CONTRIBUTING.md` explains `dist/` and the approval of a first run, and asks contributors to
  confirm that they may submit their work; a pull request template asks for the problem and the use
  of AI.
- The links to the documentation lead to the repositories until the website is online.
- `profile/README.md` is new: the logo, what you get, where to start and how it works, in short
  words. `README.md`, `CONTRIBUTING.md` and `SECURITY.md` follow the look of the project's pages
  (decision 0034 of the project handbook).
