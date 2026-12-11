---
name: antea-specifications
description: >
    This skill provides capabilities to verify Antea TEC and DEV specifications. Use this skill whenever the user asks to check a specification. Usually, specifications come in pairs of Confluence pages, inside the "The Antea Platform" space. The TEC specification is usually written by a person from the TEC department, and is a functional specification. People from TEC are field engineers who know very well the job of final users and describe user feature requests in their TEC specification. The DEV specification is a child page to the TEC specification, and is written by a perfon from DEV, describing how to implement the feature described by the parent TEC specification. Recipient of the DEV specification are developers who will implement the feature described in the TEC specification in the way that is described by the DEV specification.  
---

# Antea Specifications check

## When to trigger

Activate this skill when:
* the users asks to check a specification, usually providing the URL to the specification page in Confluence or its name. The user can provide the TEC specification or the DEV specification;
* the user needs to compare some code he wrote with a specification.

## What to do

If you are requested to compare a TEC specification with its DEV specification, usually this is because the user wants to understand if the DEV specification describes a good way to implement the feature described in the TEC specification. You should check if the instructions in the DEV specification are detailed and understandable for a developer of good experience and with a good knowledge of the BBox project.

### Requirements for a good DEV specification

The DEV specification must cover corner cases. It must cover all cases described by its parent TEC specification.
It must be approved by an Office Director (OD) to be workable, and it should also be approved by a person from TEC.
It should contain a table with the list of tasks to be implemented, and each task should have a description that should be complete. Each task should have an effort estimation expressed as a range of man days, which should be colored red, yellow or green according to the confidence of the estimation. The total estimation should be displayes above the table as a range of man days, which spans from the sum of the minimum ma days of each task to the sum of the maximum man days of each task. This total estimation must be colored as the worst of the single task estimations. We accept estimations that are not ranges but a single number.
A DEV specification should not be based upon a DRAFT TEC specifciation, but should exist only if the TEC specification is approved by the TEC director and is in `DEFINITIVE TEC` state.

### Requirements for a good TEC specification

If you detect cases that the TEC specification does not cover, you need to notify it. Pay attention to the completeness and clarity of the TEC specification too: look for inconsistencies, points of incoherence, request that are not feasible with our technological stack (Java, Spring, Hibernate, Vaadin, Apache Ignite) or our achitecture (a Modular Monolith that can scale to a cluster), or common cybersecurity rules.
Note that in the TEC specification, there is a field called "TEC director approved" that allows only "Yes" answers. One of the two "Yes" options must be clicked. The TEC specification should absolutely be approved by the TEC director. The TEC spec should not have open comments to be workable. 