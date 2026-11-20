# Language planning

Read this reference for bilingual architecture, module design, proposal, or C4 work. Language choices are a gate before investigation; path and source-language roles are part of the write list approved before editing.

## Explicit choices

Confirm Chinese (`zh-CN`), English (`en`), or bilingual output. For bilingual work, also confirm:

- **Content source language:** Chinese or English; English is not an implicit default.
- **Bilingual scope:** which of the selected documents and requested standalone views need both languages. Other selected documents use the source language only; documents outside the selected route remain outside the task.

Reuse complete choices already supplied by the user. Ask only for missing choices, grouped with any document-type/module questions. Neither the conversation language nor existing repository content substitutes for the user's choice. If a requested source-language role conflicts with an established project role or a mandatory local convention, surface the conflict and resolve it before investigation rather than silently changing that role.

## Path plan

Inspect the project's existing document locations and language relationships after the language gate. Preserve established layouts, including `docs/zh/` instead of `docs/zh-CN/`, source-language documents at the root, suffixes, or explicitly supplied local translation-repository paths. Do not create or fetch another repository as part of language planning.

For new document sets without an existing convention, use language directories:

| Document | Single-language default | Bilingual default |
| --- | --- | --- |
| Architecture body | `ARCHITECTURE.md` | `docs/<language>/architecture.md` |
| Module design | `docs/design/<module>.md` | `docs/<language>/design/<module>.md` |
| Unimplemented proposal | `docs/proposals/<topic>.md` | `docs/<language>/proposals/<topic>.md` |
| Requested standalone system C4 view | `docs/architecture/c4-<subject>.md` | `docs/<language>/architecture/c4-<subject>.md` |

Here `<language>` is `zh-CN` or `en`, mapped to the project's existing locale names when applicable. Keep corresponding relative filenames and subdirectories aligned. Module-level diagrams normally stay within the module design document; a standalone page needs an explicitly approved location.

For a few bilingual files, the user may explicitly select a suffix layout: the source language keeps the single-language default and the counterpart adds its language before the last extension. For example, a Chinese-source architecture uses `ARCHITECTURE.md` and `ARCHITECTURE.en.md`; an English-source architecture uses `ARCHITECTURE.md` and `ARCHITECTURE.zh-CN.md`. Source assets keep their existing language directories without suffixes.

Record both paths, languages, source/counterpart roles, new/update actions, and verification scope in the proposed write list. Add language navigation and link changes as explicit write items. Inspect path collisions before proposing a new file. Language selection does not authorize moving, renaming, replacing, or restructuring existing documents; offer any migration separately and wait for approval.

## Architecture entry and links

When proposing a new bilingual architecture in language directories, a missing root `ARCHITECTURE.md` may be proposed as a short language-navigation page. Include it in the approved write list. It links to the two actual bodies and identifies the content source language; it does not duplicate body text, verification metadata, or diagrams.

An existing root architecture body remains a body unless the user explicitly approves a migration. An existing architecture entry at another path remains the entry; do not add a parallel root entry merely to fit the default. Single-language and suffix layouts keep the root architecture body rather than adding a separate root language navigator.

Use relative language-switch links to actual counterpart paths, with a short content source language note. Calculate code and document links relative to each output file; copying an identical relative link into a deeper language directory may break it. Link edits to existing files require approval just like body edits. When a counterpart is absent or deferred, report that gap instead of linking to a nonexistent file.

## Evidence and translation

- Keep one logical content source per topic. Language counterparts translate that content rather than define independent architecture or requirements.
- Check source-language claims against code, tests, configuration, and applicable ADRs before writing current-state content. Translate the approved, evidenced content, preserving technical identifiers, constraints, status, and evidence references. Chinese and English may use natural phrasing rather than sentence-for-sentence translation.
- An existing source document is a lead, not proof. If its counterpart is missing, propose the translation and its verification scope; create the real counterpart only after approval and evidence checks. Unlike bootstrap, this skill writes completed documents, not empty translation scaffolds.
- For later updates, check the content source first and synchronize only the approved language targets. If another version is outside scope, report its pending synchronization; ask before expanding the write list. A translation-only request does not authorize silently rewriting the source.
- Preserve the actual date, full commit SHA, and scoped verification relationship. Translation alone does not refresh the date or baseline, establish code verification, or extend verified coverage. Record newly performed code verification only for the scope actually checked, including relevant uncommitted paths.
- Keep current-state and proposed content separate in both languages. Corresponding proposals share their status and subject; translating or accepting a proposal does not make it implemented. ADRs remain links unless the user separately requests the ADR workflow; a translation is not a new decision or a new ADR number.
- Translate diagram explanations only when their document/view is in the approved bilingual scope. Preserve diagram element identities, boundaries, relationship meaning, and evidenced technologies. Rendering verification remains a separate C4 check, not something inferred from successful text translation.

## Final check

Every edited language target and navigation link must be in the approved write list. Check actual link destinations, equivalent technical meaning and status, accurate verification metadata, absence of template prompts in new final docs, and preservation of unrelated existing sections. Report changed paths, untranslated or stale counterparts outside scope, and any evidence or rendering gaps. Do not report bilingual completion when an approved counterpart remains incomplete.
