# Documentation Guide

## Document Map and Responsibilities

<!-- At materialization, replace this comment with the actual document map: group project-relative paths by type and record purpose, language role, and status (blank template, unfilled skeleton, or working document). Link only existing files; verification of working documents depends on their actual records. -->

Blank templates are starting points for new files; unfilled skeletons provide structure. Neither establishes current system behavior or approved requirements. A working document's valid scope depends on its status and verification records.

## Reading and Updating During Development

Before changing code, use the actual impact of the change to select relevant working documents from the map using the table below, including for bug fixes and refactoring. Follow this guide when writing or changing documentation as well. Load only relevant content; tasks such as purely visual styling changes need no unrelated specialist documents when they do not affect the concerns below. When only templates or skeletons exist, report the missing basis and check code, tests, configuration, and confirmed requirements rather than inferring facts from placeholders.

| Task | Read before starting | Maintain before delivery |
|---|---|---|
| Change business goals or acceptance scope | Related PRDs and BDD scenarios | Update scope, scenarios, and related tests |
| Change system composition, module boundaries, or dependencies | Architecture and related ADRs | Update implemented architecture; record significant lasting decisions in ADRs |
| Change module collaboration, state, or failure recovery | Related module designs | Review mechanisms, lifecycle, and recovery paths; update when needed, preserving accurate documentation when code is fixed to match it |
| Change interface contracts | The designated authoritative contract and API usage documentation | Update contracts, examples, and compatibility notes; preserve the authority of existing OpenAPI or equivalent contracts |
| Implement a proposal | Related proposal, decisions, and current-state documents | After implementation and verification, update current-state documents and proposal status while preserving proposal history |
| Change usage or user-visible behavior | Related usage documentation and CHANGELOG conventions | Update instructions and Unreleased according to project conventions |

Handle only documents affected by the task; prefer local updates to existing working documents. Check documentation impact before reporting results, and check again if committing or pushing. Briefly explain when no update is needed; report gaps and their impact when synchronization cannot be completed.

## Creating Working Documents

1. Look for an existing document on the same subject. Update it locally and link to it from other locations.
2. When a new document is needed, save a copy of the corresponding template in the actual directory for that type, using a stable topic filename or the project's numbering convention. Keep the template reusable.
3. Fill it from real requirements and evidence. Remove inapplicable sections, writing prompts, and placeholders; link related requirements, code, or decisions.
4. Describe only implemented and verified behavior in current-state documents. Put unimplemented approaches in proposals. Acceptance does not establish implementation.
5. Update the document map and affected navigation, and check links. Review documentation with related code in the same PR, or deliver them together when no PR process exists. State the basis for standalone documentation corrections.

## Versions, Status, and Verification

- Track text revisions and contributions in Git. By default, avoid separate `v1` or `v2` copies and generic revision tables. Follow dedicated project conventions for independently delivered, approved, or published documents.
- ADR numbers identify decisions. Preserve original rationale and history; express later decisions through status and supersession links rather than rewriting history.
- PRD status represents the requirements lifecycle; proposal status represents progress of an approach. After implementation, update status according to project conventions and link verified current-state documents.
- API versions and compatibility records track contract changes; wording corrections do not automatically create interface versions. CHANGELOG tracks software releases and changes relevant to users.
- Update architecture and module-design verification dates, code baselines, and scope only after actual checks. State the checked scope and unchecked portions for partial verification; identify uncommitted code separately. Wording changes and translations do not refresh verification records.
- Update the source language before translations; mark and report unsynchronized translations. Share stable identifiers across languages; translating an ADR does not allocate a new number.

## Maintaining This Guide

Update the map and affected navigation when documents are added, moved, deleted, or change status, responsibility, or language role. Check related root `AGENTS.md` guidance when validation commands or project constraints change. Using this guide later does not depend on the bootstrap skill or files in a user's home directory.
