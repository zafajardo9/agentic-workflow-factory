---
name: harness-workflow
description: Plan implementation and verification, bound to a DESIGN.md design for user-facing frontend work, for an approved Harness Factory spec when the user calls harness-workflow.
disable-model-invocation: true
---

# harness-workflow

Read [HARNESS.md](references/HARNESS.md) relative to this skill before proceeding. Apply its stage boundary, work-item conventions, and approval rules. Run this stage only when the user explicitly requests it.

Prepare and recall from the project knowledge graph as HARNESS.md describes, using [harness-graph.sh](scripts/harness-graph.sh) or [harness-graph.mjs](scripts/harness-graph.mjs) on Windows. Prefer the host's Graphify MCP tools for recall when they are available. Verify the selected spec approval. Read the actual integration points, existing conventions, available checks, the project's design system, and any existing design document. When the spec includes a user-facing surface, require a current `DESIGN.md` section for the feature. If it is missing, stop and ask the user to run `/harness-design` for this feature, then re-run this stage; do not author the design here. Link the section and record its path and SHA-256 in `workflow.md`. If the change has no user-facing surface, say so and skip the design file. Build an ordered workflow with requirement IDs, affected components, proposed changes, dependencies, and verification actions. Address compatibility, rollout, and recovery where the change warrants it. Include user-facing acceptance checks for QA, including the design checks, and concrete expected observations. Write `workflow.md` using the [workflow template](references/workflow-template.md).

For an approved greenfield spec, plan workspace setup and root task orchestration before wiring the first end-to-end flow. Verify the agreed commands from a clean checkout with the documented prerequisites, including startup and access to every in-scope component, build and checks, and deployment verification if authorized. Give the exact commands, expected output, and reachable URLs or health endpoints in the check table.

Check that every requirement has a step and a verification action, each step traces to scope, and the planned checks can exercise the normal entry points. For a linked design, check that its section follows the shared [design template](references/design-template.md), traces to requirements, covers the states and responsive behavior the change needs, and gives QA observable checks. Return ambiguities or scope changes to spec. Before handing back, link the new notes into the knowledge graph and refresh it. When the work item links a GitHub issue, post a one-line status comment with [harness-issue.sh](scripts/harness-issue.sh). Present the workflow revision, including the bound design, for approval and stop before implementing.
