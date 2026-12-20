# Open Conventions

Shared, versioned conventions for handbooks, brands and design systems. **Comply or explain.**

Open Conventions is for organisations. Their people use it, and above all their AI agents, which
read the rules and keep the repositories in line with them.

**Status:** pre-release. The specifications are drafts (version 0.1.0); there is no public release
yet.

An organisation adopts a release of a base and keeps a copy of it in its own repositories. It sets
parameters, adds its own rules and may deviate from any rule if it gives a reason. A new release
arrives as a pull request. What an organisation learns goes back to the catalogue as a proposal,
written without the organisation's name.

## Start here

- To adopt Open Conventions, give your agent the skill `adopt-open-conventions` from
  [handbook-base](https://github.com/openconventions/handbook-base).
- To see the result, look at Example Co, a fictional organisation in
  [examples](https://github.com/openconventions/examples).

## Repositories

| Repository | What it is |
| --- | --- |
| [handbook-base](https://github.com/openconventions/handbook-base) | Rule catalogue and format for an organisation's handbook, for people and AI agents |
| [brand-base](https://github.com/openconventions/brand-base) | A brand as versioned files: names, formats, colours, release |
| [design-system-base](https://github.com/openconventions/design-system-base) | Token vocabulary, modes, outputs and checks for a design system |
| [common](https://github.com/openconventions/common) | What every base shares: release and tooling contracts, extension model, glossary, release library and schemas |
| [examples](https://github.com/openconventions/examples) | A fictional organisation that uses all three |
| [handbook](https://github.com/openconventions/handbook) | How the project works: decisions, roadmap, working agreements |

Built on open standards: DTCG design tokens, JSON Schema, BCP 14, Semantic Versioning, Keep a
Changelog, MADR, REUSE and AGENTS.md.
