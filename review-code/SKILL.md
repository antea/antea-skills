---
name: review-code
description: >
  Review code, diffs, commits, or Pull Requests following Antea's code review checklist and engineering standards (Java/Spring/Hibernate/Vaadin/Ignite/Liquibase). Use when the user asks to review code, check changes, or review a PR.
---

# Antea Code Review

## Triggers
- User asks to review code, a file, a diff, local changes, commits, or a Pull Request.

## Review Process
Follow a three-step approach before reporting findings:
1. **High-level overview:** Understand why the change is needed and how it fits the codebase (and YouTrack/PR context if available).
2. **Examine main parts:** Focus on the core logic and architectural impact first. If changes are too entangled, suggest splitting into focused commits.
3. **Inspect the rest in logical order:** Read through all remaining changes without skimming—copy-pasted or repetitive code often hides subtle bugs.

## Checklist

### 1. Clean-up & Obvious Checks
- **Formatting & imports:** Code is formatted and imports are optimized.
- **Comments & dead code:** No personal `TODO`s, obvious comments, unreachable code, or commented-out code.
- **Typos & grammar:** No spelling or grammar mistakes in identifiers, comments, or strings.
- **Deprecation:** Nothing is removed without first having been marked `@Deprecated`.
- **Documentation:** Public methods and main new classes have Javadoc; complex features have Confluence documentation. All documentation should be in English.

### 2. Git & PR Hygiene (when reviewing commits or PRs)
- **Commits:** All commits are necessary; messages are clear, error-free, and reference the YouTrack issue (`closes`, `wip`, or `refs BB-XXXX`).
- **PR metadata:** PR title contains the issue code surrounded by spaces (not the branch name); description explains **Change**, **Impact**, and commit structure; target branch matches the YouTrack issue's **Fix Version**.

### 3. Design & Architecture
- **Simplicity & principles:** Not over-engineered; follows SOLID and DRY.
- **Reuse & dependencies:** Reuses existing library/product code; any new library or module dependency is justified.
- **Separation of concerns:** Business logic resides in logic objects (`BO`, `Controller`, etc.), almost never in the UI.
- **High Availability:** No `static` mutable state assumed to be shared across cluster nodes. Use Ignite constructs to share state among cluster nodes.

### 4. Implementation & Correctness
- **Edge cases & assumptions:** Corner cases are handled; no unchecked or undocumented assumptions.
- **Localization:** User-facing strings are properly localized.
- **Reflection safety:** Moves/renames account for reflection usages (`ClassProperties`, printing templates, workflows, etc.).
- **Data structures:** Appropriate collection types; `Map` keys and `Set` elements properly implement `equals` and `hashCode`.

### 5. Legibility & Style
- **Flow & structure:** Variables declared close to usage; logical code blocks; clear control flow.
- **Naming & modifiers:** Descriptive method/variable names; `final` local variables where appropriate; `private`/`protected` fields; no magic numbers.

### 6. Database & Liquibase
- **Liquibase naming & constraints:** Table and column names are **UPPERCASE** and under **30 characters** (Oracle limit); changeset names reference the correct version; indexes, foreign keys, and `NOT NULL` constraints are in place.
- **Liquibase safety:** Changesets already in production are never reformatted (breaks MD5 hashes); hotfix changesets are allowed in customizations only; data migrations are verified and cross-DBMS compatible.
- **Native SQL:** Simple enough to be cross-DBMS, or provides per-DBMS variants.
- **Query instantiation:** Never create `EntityManager` queries inside loops—instantiate once outside and reuse with parameters.
- **Transactions:** All reads come first and all writes come after (avoid interleaving reads and writes to minimize DB locks).

### 7. Performance, Vaadin & Ignite
- **Round-trips & fetching:** Minimize DB and server calls (e.g., fetch IDs instead of full entities when only IDs are needed); check for missing indexes or unnecessary eager collections.
- **Reflection:** Used sensibly where performance matters.
- **Vaadin:** All `BO` beans inside Vaadin components must be marked `transient`.
- **Ignite:** New constants in an `Enum` used in persisted entities **must be added at the end** of the enum to preserve ordinal stability.

### 8. Security
- **Authorization:** New `BO` methods are properly annotated with security SpEL expressions.
- **Auditing:** Required log events are present.

### 9. Testing & Maintainability
- **Test coverage:** Unit tests cover core paths, corner cases, and code limitations; test code is commented where non-obvious.
- **Architectural/regression checks:** Assertions that can be enforced via unit or ArchUnit tests are covered; flag if integration tests are needed or if changes risk breaking printing templates, DB schemas, or workflows.

### 10. Integrations via web services
- **Logging:** Make abundant use of logging at debug and trace levels.
- **Error handling:** Handle errors gracefully and log them appropriately. 

## Output Format
- Group findings by severity (**Blocker**, **Major**, **Minor / Nit**), referencing exact file paths and line numbers.
- Briefly explain *why* each issue matters and suggest a concrete fix.
- Call out what looks good or if no issues were found.
