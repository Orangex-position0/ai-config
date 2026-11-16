# Project AGENTS.md

`project-agents-md` creates, reviews, or refactors project-level `AGENTS.md` files using progressive disclosure.

## Scope

- Create instructions from verified project facts when no `AGENTS.md` exists.
- Review or refactor existing guidance without defaulting to a complete rewrite.
- Support single-package repositories and monorepos.
- Keep review-only requests read-only and obtain approval before writing a concrete proposal.
- Leave global configuration, installation, publishing, and unrequested compatibility files outside the workflow.

The skill is written in English. Generated instructions follow the target project's language requirements or the user's request.

## Usage

Invoke `project-agents-md` without a task to receive a short introduction and
choose creation, review-only, or refactoring. The current repository is the
default target; you can provide another project path. The agent waits for your
choice before investigating the project or editing files. If your request or
conversation already specifies the task, it proceeds without repeating the menu.

Example requests:

- "Create a project-level AGENTS.md for this repository."
- "Review our AGENTS.md for contradictions and outdated instructions. Do not edit files."
- "Refactor our monorepo instructions so package-specific guidance is loaded only where needed."

The agent selectively inspects project evidence, resolves conflicts, decides what belongs at each scope, and presents a proposal. After approval, it applies the changes and validates accuracy, references, coverage, and discoverability.

See [SKILL.md](SKILL.md) for the authoritative workflow.

## Design Choices

Reuse existing documentation before adding supporting files. Include a reading condition with each task-specific reference. A small repository may need only one `AGENTS.md`; neither a 50-line limit nor a target number of supporting files is required.

Command definitions are not evidence that a command has run successfully. Static task walkthroughs are not agent execution tests. Completion reports must distinguish these evidence levels rather than claim untested behavioral improvements.

## Sources and License

Adapted from the MIT-licensed [softaworks/agent-toolkit agent-md-refactor](https://github.com/softaworks/agent-toolkit/tree/main/skills/agent-md-refactor), based on Matt Pocock's [A Complete Guide to AGENTS.md](https://www.aihero.dev/a-complete-guide-to-agents-md) and [original post](https://x.com/mattpocockuk/status/2012906065856270504).

The imported upstream baseline is commit `3027f20f3181758385a1bb8c022d4041dfb4de84`. This adaptation adds a creation path, evidence collection, proposal approval, scope-aware routing, and validation procedures. The baseline commit identifies provenance, not an assertion that the current files are unmodified upstream copies.

The upstream copyright notice and MIT license are preserved in [LICENSE](LICENSE).
