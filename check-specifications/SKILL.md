---
name: check-specifications
description: >
  Verify Antea TEC (functional, by TEC field engineers) and DEV (child page, implementation spec for developers) Confluence specifications in "The Antea Platform" space, or compare code against them.
---

# Antea Specifications Check

## Triggers
- User asks to check a TEC or DEV specification (via Confluence URL or page name).
- User wants to compare code against a specification.

## Verification

When comparing TEC and DEV specs, verify the DEV spec clearly details how an experienced developer (familiar with the BBox project) should implement the TEC feature.

### DEV Specification Requirements
- **Parent TEC state:** Parent TEC must be `DEFINITIVE TEC` and TEC-director approved (not `DRAFT`).
- **Coverage:** Covers all parent TEC cases and corner cases.
- **Approvals:** Must be approved by an Office Director (OD) to be workable, and should be approved by TEC.
- **Task table:** Lists tasks with complete descriptions and effort estimates in man-days (range or single number), colored green/yellow/red by confidence.
- **Total estimate:** Displayed above the table as `sum(min)–sum(max)` man-days, colored as the worst single-task confidence.

### TEC Specification Requirements
- **Quality:** Flag missing cases, inconsistencies, incoherence, or unclear points.
- **Feasibility:** Must align with the stack (Java, Spring, Hibernate, Vaadin, Apache Ignite), architecture (cluster-scalable Modular Monolith), and common cybersecurity rules.
- **Approval & status:** One of the two "Yes" options in "TEC director approved" must be selected. Must have no open comments to be workable.