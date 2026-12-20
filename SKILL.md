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
- Cite the source near each important transition. Keep unconnected paths separate when the evidence for a handoff is missing. Disclose relevant gaps.
- Distinguish implementation facts, documented intent, and explicitly labeled inference. Prefer current code when documentation conflicts and note the discrepancy. Never claim runtime observations from static evidence.

## Using the references

Load only what the question needs. Answer focused questions and follow-ups directly without a full template. Reuse earlier findings while current and revisit source when it may have changed.

1. For a full explanation, use [analysis modes](references/analysis-modes.md) to select depth. Honor explicit requests, infer depth otherwise, and default to Overview when unclear.
2. Use the [exploration workflow](references/exploration-workflow.md) to discover an implementation or trace a flow. Check [understanding coverage](references/understanding-coverage.md) internally before concluding a trace.
3. For a full answer, load only the [Overview template](references/templates/overview.md) or the [Detail template](references/templates/detailed.md). Omit sections that add no information.
4. Consult [diagram guidelines](references/diagram-guidelines.md) only when a Mermaid diagram would clarify the answer or the user requests one.
