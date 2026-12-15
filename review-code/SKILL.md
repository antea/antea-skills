---
name: review-code
description: >
  Review code, diffs, commits, or PRs against Antea's standards (Java/Spring/Hibernate/Vaadin/Ignite/Liquibase). Use when asked to review code, changes, or a PR.
---

# Antea Code Review

## Triggers
User asks to review code, a file, a diff, local changes, commits, or a PR.

## Process
1. **Overview:** Understand purpose, codebase fit, and YouTrack/PR context.
2. **Core:** Check main logic/architecture first; suggest splitting entangled commits.
3. **Rest:** Inspect all remaining lines without skimming (watch for copy-paste bugs).

## Checklist

### 1. Clean-up & Docs
- **Formatting/Imports:** Formatted; imports optimized.
- **Dead code:** No personal `TODO`s, obvious comments, unreachable or commented-out code.
- **Typos:** No spelling/grammar errors in identifiers, comments, or strings.
- **Deprecation:** Nothing removed without prior `@Deprecated`.
- **Docs (English):** Javadoc on public methods & main new classes; Confluence docs for complex features.

### 2. Git & PR Hygiene *(commits/PRs)*
- **Commits:** Only necessary commits; clear, error-free messages referencing YouTrack (`closes`, `wip`, `refs BB-XXXX`).
- **PR metadata:** Title has issue code surrounded by spaces (not branch name); description covers **Change**, **Impact**, commit structure; target branch = YouTrack **Fix Version**.

### 3. Design & Architecture
- **Simplicity:** SOLID, DRY, not over-engineered.
- **Reuse:** Reuses existing library/product code; new library/module dependencies justified.
- **Separation:** Business logic in `BO`/`Controller`, almost never in UI.
- **HA:** No `static` mutable state shared across cluster nodes; use Ignite constructs.

### 4. Implementation & Correctness
- **Edge cases:** Corner cases handled; no unchecked/undocumented assumptions.
- **Localization:** User-facing strings localized.
- **Reflection safety:** Moves/renames account for `ClassProperties`, printing templates, workflows, etc.
- **Collections:** Appropriate types; `Map` keys / `Set` elements implement `equals` & `hashCode`.

### 5. Legibility & Style
- **Structure:** Variables declared close to usage; logical blocks; clear control flow.
- **Naming/Modifiers:** Descriptive names; `final` locals where appropriate; `private`/`protected` fields; no magic numbers.

### 6. Database & Liquibase
- **Naming/Constraints:** Table/column names **UPPERCASE**, `< 30` chars (Oracle); changeset names match version; indexes, FKs, `NOT NULL` set.
- **Safety:** Never reformat prod changesets (breaks MD5); hotfixes in customizations only; data migrations verified & cross-DBMS.
- **Native SQL:** Simple/cross-DBMS, or provides per-DBMS variants.
- **Queries:** Never create `EntityManager` queries inside loops; instantiate once outside and reuse with params.
- **Transactions:** All reads first, all writes after (minimize DB locks).

### 7. Performance, Vaadin & Ignite
- **Round-trips:** Minimize DB/server calls (e.g., fetch IDs only); check missing indexes & unnecessary eager collections.
- **Reflection:** Used sensibly where performance matters.
- **Vaadin:** `BO` beans inside Vaadin components must be `transient`.
- **Ignite:** Append new `Enum` constants used in persisted entities **at the end** (ordinal stability).

### 8. Security
- **Authorization:** New `BO` methods annotated with security SpEL expressions.
- **Auditing:** Required log events present.

### 9. Testing & Maintainability
- **Coverage:** Unit tests cover core paths, corner cases, limitations; non-obvious test code commented.
- **Regression/Arch:** Enforce invariants via unit/ArchUnit tests; flag needed integration tests or risks to printing templates, DB schemas, or workflows.

### 10. Web Service Integrations
- **Logging:** Abundant `debug` and `trace` logging.
- **Errors:** Graceful error handling and logging.

## Output Format
- Group by severity (**Blocker**, **Major**, **Minor / Nit**) with `file:line`.
- Explain *why* each issue matters + concrete fix.
- Note what looks good or confirm if no issues found.
