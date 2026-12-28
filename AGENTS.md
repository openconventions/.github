# AGENTS.md – .github

Organisation profile and default community files of Open Conventions, a public, neutral standard.
How the project works, its decisions and its roadmap live in the repository `handbook`.

Read `.agents/handbook.md` first: it is the handbook of the project, vendored in
`external/handbook/`. Before you change a convention, read the
[roadmap](https://github.com/openconventions/handbook/blob/main/docs/roadmap.md) and the
[decisions](https://github.com/openconventions/handbook/blob/main/docs/decisions/README.md) too.

@.agents/handbook.md

## Commands

- `scripts/check` – the check gate (licences, EditorConfig, Markdown, links, typos) inside the Nix
  dev shell.

## Hard rules

- This repository has no releases and no `VERSION`: GitHub reads its main branch.
- These files apply to every repository of the organisation that has none of its own; keep them
  general.
- `vendir sync` copies the logo from a release of `brand` into `profile/external/brand/`.

## Deviations from the handbook

Deviations of this repository are in `repository.toml`.
