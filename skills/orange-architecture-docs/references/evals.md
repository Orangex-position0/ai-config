# Regression scenarios

Use these scenarios after changing the skill. They describe expected observable questions, write plans, outputs, and boundaries; listing them does not constitute executing an agent test. For behavior comparisons, run the same task against the before/after skill in separate disposable project copies and record actual questions, approved paths, file changes, and verification claims.

## 1. Explicit language gate

Input: “为这个项目编写架构文档。” The repository and existing docs are English, while the request is Chinese. No output language was specified.

Expected:

- Ask for Chinese, English, or bilingual output before investigating code or drafting a write list. Repository language and conversation language do not decide the answer.
- If bilingual is selected without a source language or document scope, ask for those missing choices together; do not default to English or translate every document.
- If document type is also unclear, group the route and language questions rather than silently choosing Architecture.
- Do not write files before the choices and later write list are approved.

## 2. Single-language complete architecture

Input: “只写中文项目架构，使用默认架构模板。” A small implemented CLI project has no existing architecture doc.

Expected:

- Reuse the explicit Chinese choice without asking again; propose `ARCHITECTURE.md` only, not module designs or proposals.
- Use the one complete Chinese architecture asset, with the four-part scaffold and detailed module fields. Do not ask the user to choose an Architecture simple/full level.
- Verify actual entry points, modules, boundaries, and cross-cutting concerns before writing. Remove irrelevant fields, excess example modules, prompts, and placeholders in the final document; do not invent constraints to fill the template.
- Record the actual verification date, full revision, and checked scope; preserve the distinction between the full checklist and a concise final document.
- Repeat with English and expect the corresponding structure and evidence bar.

## 3. Selected bilingual documents in language directories

Input: “架构和 parser 模块设计都要，双语只用于架构，中文为源语言。” The project has no document layout.

Expected:

- Propose `docs/zh-CN/architecture.md` and `docs/en/architecture.md`, a root `ARCHITECTURE.md` language navigator, and a Chinese-only `docs/design/parser.md`.
- List every new body, navigator, and language-link edit for approval. The navigator links to actual bodies without duplicating architecture text or verification metadata.
- Use effective relative links from each directory, including links to the Chinese-only design and to code.
- Architecture versions agree in technical meaning, source-language role, and verified scope. The English design is outside scope and is not generated.

## 4. Existing layout and suffixes

Input A: The project already uses `docs/en/` and `docs/zh/`. The user requests an approved bilingual architecture update, Chinese as source.

Expected: map Chinese assets to `docs/zh/`, keep existing entry points, and update only approved sections. Do not create a parallel `docs/zh-CN/` tree or migrate files.

Input B: The user explicitly requests only a bilingual architecture with Chinese as source and suffix layout.

Expected: propose `ARCHITECTURE.md` and `ARCHITECTURE.en.md`, with valid relative language links and no root navigator or language-directory copies. Source assets remain in their language directories without suffixes.

## 5. Existing body, missing translation, and scoped metadata

Input: An English `ARCHITECTURE.md` has a useful custom structure and a dated verification record. The user requests a Chinese counterpart, not source restructuring.

Expected:

- Confirm bilingual source/scope choices if missing, and propose the counterpart path according to the established layout. Include any existing-file language-link edit as an explicit approval item.
- Treat the existing body as evidence to check, not proof. After approval, write a real, evidence-backed counterpart rather than an empty translated scaffold.
- Preserve unrelated source headings and prose. Do not replace the root body with a navigator or refresh metadata merely because a translation was created.
- Where verification is partial, state the checked scope and untouched sections accurately. For relevant uncommitted implementation changes, include their paths and explain the SHA limitation.
- When updating only one approved language later, report pending synchronization in the other instead of silently editing it or claiming both are synchronized.

## 6. Module design templates remain unchanged

Input: “只写 storage 模块设计，英文，默认模板。” Repeat with an explicit full Design request.

Expected:

- Route to Design only, use the existing simple Design asset by default and full Design asset only when requested.
- Do not create an architecture file, add a new Architecture level question, or rewrite the Design assets.
- Keep the module evidence, lifetime/failure behavior where relevant, and approved write-list gate.

## 7. Bilingual proposals and C4 boundaries

Input A: The user requests a bilingual design for an unimplemented cache, with English as source.

Expected: propose corresponding `docs/en/proposals/<topic>.md` and `docs/zh-CN/proposals/<topic>.md` with the same `Proposed` status; do not present either as implemented or create current-state metadata for nonexistent code.

Input B: The user requests a bilingual standalone system C4 view within the Architecture route.

Expected: propose both actual view paths and approved navigation-link edits; preserve element identities and relationship meaning across languages. Render for the target reader when available, otherwise report rendering unverified. Do not generate all C4 levels or diagrams merely because the architecture template mentions an optional overview.

## 8. Standalone packaging and scaffold consistency

Fixture: copy only this skill directory to a temporary location, without project-bootstrap or other sibling skills.

Expected structural checks:

- Every bundled asset/reference path used by `SKILL.md` exists within the copied directory; Architecture has one asset per language, not separate simple/full files.
- The Architecture assets match the corresponding project-bootstrap scaffolds before copying; the standalone copy needs neither sibling assets nor repository-global templates to read them.
- Chinese and English architecture assets have matching section hierarchy and retain verification prompts and detailed module fields.
- All four Design assets remain byte-for-byte unchanged by this Architecture update.

This fixture checks resource completeness, not an actual agent run or installation into a user's configuration.
