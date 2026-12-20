# Mermaid diagrams

Include at most one fenced `mermaid` diagram when it helps or is requested. Place it under **Execution Flow** in a full explanation. Skip it if declined or unsupported by the evidence.

- Choose flowchart for branching, transformations or component boundaries, sequenceDiagram for ordered interactions, stateDiagram-v2 for lifecycles, classDiagram for type relationships and erDiagram for schema relationships.
- Use stable unique node IDs and short labels preserving real names. Quote flowchart labels containing punctuation. Prefer top-down layouts for wide graphs. Keep the main path readable.
- Match the selected depth. Show known conditions and distinguish asynchronous handoffs from synchronous returns.
- Check each arrow against the cited implementation and the text. Where evidence ends, keep the paths separate and explain the gap in prose. Avoid version-specific syntax when renderer support is unknown.
