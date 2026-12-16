---
name: triage-issue
description: >
  Triage BBox YouTrack issues via YouTrack MCP, reachable Confluence specs, and Wrike tasks. Use when asked to analyze an issue/bug, interpret stack traces/user reports, suggest fixes, or categorize fields (e.g., Subsystem, Type, Priority).
---

# YouTrack Issue Triage

## Triggers
- User asks to triage, investigate, or fix a YouTrack issue (ID like `BB-1234` or URL), or asks how to categorize it.

## Process

1. **YouTrack Context (YouTrack MCP):**
   - `get_issue` for summary, description, custom fields, tags, links, and comments (`get_issue_comments` if truncated).
   - `search_issues` (optional) for duplicates or similarly categorized issues.
   - `get_issue_fields_schema` for the project (e.g., `BB`); suggest only exact schema-defined field names and values.

2. **Linked Confluence & Wrike Context:**
   - Scan description, comments, fields, and links for **Confluence** pages and **Wrike** tasks.
   - **Confluence MCP:** Use `getConfluencePage` (ID or `/wiki/x/...`), `searchConfluenceUsingCql`, and comments/descendants as needed. Use linked TEC/DEV feature specs to check expected behavior, corner cases, and whether the issue is a bug or an unspecified case/CR.
   - **Wrike:** Inspect via Wrike MCP or web-fetch if available; otherwise note the link and use requirements quoted in YouTrack.

3. **User Reports & Stack Traces:**
   - Extract repro steps, expected vs. actual behavior, screen/workflow, customer/env, version, and missing info to request.
   - Trace deepest `Caused by:` root exception, separate BBox frames from framework frames, and inspect `file:line` in the local codebase.
   - Check BBox pitfalls: **Vaadin** (non-`transient` `BO`, detached entities, session state), **Hibernate/DB** (lazy init, tx boundaries, query-in-loop, missing constraints/indexes, cross-DBMS SQL), **Ignite** (serialization, enum ordinal shifts, mutable `static` state), **Reflection/Templates** (`ClassProperties`, printing templates, workflows).

4. **Suggestions (Read-Only):**
   - Propose fix (`file:line`, change, edge cases, tests) aligned with any linked spec.
   - Recommend YouTrack updates (`Subsystem`, `Type`, `Priority`, tags, links) with brief rationale.
   - **Do not modify** YouTrack, Confluence, Wrike, or code unless explicitly asked.

## Output Format
- **Issue Overview:** ID, summary, key fields, Confluence/Wrike links, and problem summary.
- **Analysis & Root Cause:** User report, spec/Wrike expectations, root exception + `file:line`, and missing info.
- **Suggested Fix:** Concrete code/config/data fix, edge cases, and regression risks.
- **Suggested Categorization:** Schema-valid fields (`Subsystem`, `Type`, `Priority`, tags, links).
