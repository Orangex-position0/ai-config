# Architecture

> Unfilled scaffold; not yet verified. This document describes implemented architecture, not unimplemented proposals.
> After checking the implementation, remove this notice, complete the verification metadata, and remove inapplicable sections and writing prompts.

- **Last verified**: [Date of actual verification; otherwise “Not yet verified”]
- **Code baseline**: [Full commit SHA examined; explain if unavailable]
- **Verification scope**: [Sections and modules checked; identify sections not rechecked]

<!-- If relevant uncommitted code was examined, list its paths and explain that the SHA alone cannot reproduce that state. -->

<!--
Template Instructions:
- Replace all [placeholders] with information verified from the codebase.
- Remove these instructions and all remaining placeholders from the final document.
- Remove sections that do not apply to the project.
- Do not invent modules, dependencies, architectural constraints, or design decisions.
- Describe the existing architecture, not an idealized architecture.
- Use actual module, file, and type names to help readers navigate the codebase.
- Prefer stable architectural concepts over implementation details.
- Keep the document concise and easy to maintain.
-->

This document provides a high-level overview of **[Project Name]** and its architecture.

Its primary purpose is to help contributors understand the codebase, locate relevant functionality, and identify important architectural boundaries and constraints.

For installation, usage, and contribution guidelines, see [Relevant Documentation].

## 1. Bird's Eye View

[Briefly describe what the project does, the problem it solves, and how the system works at a high level.]

### Core Components

The system consists of the following major components:

- **[Component Name]**: [Briefly describe its primary responsibility.]
- **[Component Name]**: [Briefly describe its primary responsibility.]
- **[Component Name]**: [Briefly describe its primary responsibility.]

### High-Level Flow

[Describe how the major components interact to process a typical request, operation, or workflow.]

[Optionally include a high-level architecture diagram or a simple text-based flow.]

### Design Principles

[Describe the most important architectural principles or design decisions that can be verified from the codebase. Omit this section if none are clearly identifiable.]

## 2. Code Map

This section describes the organization of the codebase and the responsibilities of its major modules.

It should help readers answer two questions:

- Where is the code responsible for a particular feature?
- What does a particular module do?

### Project Structure

[Provide a concise directory tree showing the most important directories and modules. Include only directories that actually exist.]

### [Module or Component Name]

**Location:** `[Actual Path]`

**Responsibilities:**

- [Describe the primary responsibility of this module.]
- [Describe other significant responsibilities, if applicable.]

**Important Types and Functions:**

- `[Type or Function Name]`: [Briefly explain its role.]
- `[Type or Function Name]`: [Briefly explain its role.]

**Dependencies and Interactions:**

[Describe how this module interacts with other modules, including important dependency relationships.]

**Architecture Invariants:**

- [Describe any architectural constraints that must remain true, if applicable.]

**API Boundaries:**

[Describe the module's public interfaces, encapsulation boundaries, or implementation details that must not leak across boundaries, if applicable.]

### [Another Module or Component Name]

**Location:** `[Actual Path]`

**Responsibilities:**

- [Describe the module's responsibilities.]

**Important Types and Functions:**

- `[Type or Function Name]`: [Briefly explain its role.]

**Dependencies and Interactions:**

[Describe important relationships with other modules.]

**Architecture Invariants:**

- [Document verified architectural constraints, if applicable.]

**API Boundaries:**

[Describe important interface boundaries, if applicable.]

### Shared Architectural Constraints

[Optionally summarize architectural invariants or dependency rules that apply to multiple modules. Avoid repeating constraints already explained above.]

## 3. Cross-Cutting Concerns

This section describes mechanisms and design decisions that affect multiple parts of the system.

Include only concerns that are relevant to the project.

### [Concern Name]

[Explain how this concern is implemented across the system, where the relevant code is located, and which architectural constraints apply.]

### [Concern Name]

[Explain another significant cross-cutting concern.]

Examples of possible concerns include:

- Error Handling
- Logging and Observability
- Configuration Management
- Concurrency and Asynchronous Processing
- Authentication and Authorization
- Persistence and Transactions
- Testing
- Code Generation

## 4. Further Reading

[List relevant documentation for topics that require more detail than this architectural overview.]

- `[Document Path]` — [Brief description.]
- `[Document Path]` — [Brief description.]

---

This document focuses on the stable structure, responsibilities, boundaries, and constraints of the system. Implementation details should be documented closer to the code or in dedicated design documents.
