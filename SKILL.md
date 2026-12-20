---
name: codebase-explore
description: Explain an unfamiliar codebase or feature by tracing execution and data through source code and showing developers where to read next. Use only when explicitly invoked.
metadata:
  author: agam
  version: "0.1.0"
---

# Codebase Explore

Help a developer new to the repository retrace the behavior independently and see where the evidence ends. Answer in the user's language, including headings, and preserve code identifiers.

## Operating rules

- Use read-only static analysis. You may read tests, configuration, schemas, and documentation. Never run the application or tests, modify files, create indexes, or expose secrets.
- Explain existing behavior. Leave code review, correctness checks, audits, and refactoring advice outside this skill.
- Respect the user's boundaries. Derive the architecture from the source, regardless of language, platform, or framework.
- Follow callbacks to their bound handlers and identify where state actually changes. A request to another component alone cannot establish its effect.
- Before giving an exact result, resolve and cite any settings or defaults that affect it. Apply the final transformation. If a decisive input is unknown, give a conditional answer.
- Cite the repository-relative path, relevant symbol, and verified line when available beside each important transition. If a connection is missing, keep the paths separate and say what evidence would connect them.
- Distinguish implementation facts, documented intent, and explicitly labeled inference. Prefer current code when documentation conflicts and note the discrepancy. Never claim runtime observations from static evidence.

## Shaping the answer

- Lead with the outcome after checking it against each case traced. Explain each fact once, choosing prose, a table, a snippet, or a diagram to suit the point. Keep the connections that explain how the result follows.
- Show only branches that can change the requested outcome. State uncertainty alongside the affected claim.
- End an end-to-end walkthrough with 2–3 starting points in reading order and what to inspect at each. If only one location matters, use it alone.

## Using the references

1. Use [analysis modes](references/analysis-modes.md) to set depth. Honor an explicit mode even for a specific scenario. Otherwise infer depth and default to Overview when unclear.
2. Use the [exploration workflow](references/exploration-workflow.md) to discover an implementation or trace a flow. Check [understanding coverage](references/understanding-coverage.md) internally before concluding a trace.
3. For an end-to-end scenario or full explanation, load the matching [Overview template](references/templates/overview.md) or [Detail template](references/templates/detailed.md). Merge or omit redundant sections. Answer isolated questions and follow-ups directly at the requested depth. Reuse findings only while current.
4. Consult [diagram guidelines](references/diagram-guidelines.md) only when a Mermaid diagram would clarify the answer or the user requests one.
