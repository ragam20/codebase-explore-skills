# Understanding Coverage

Check the following internally at the requested depth.

- What triggers the behavior, and which components handle it?
- What evidence connects the important transitions to their outcomes?
- Which data changes, state updates, and side effects matter?
- Which rules, branches, and failures affect the result?
- Can the reader retrace the explanation using the cited locations?

Assign each item a status.

| Status | Meaning |
|---|---|
| Satisfied | The available evidence supports the explanation at this depth. |
| Not Applicable | The item has no bearing on the question. |
| Unresolved | The item matters, but the evidence is missing or inconclusive. |

Follow a remaining lead if it could materially change the answer. Stop once the question is answered or more reading is unlikely to close a gap. Report only relevant gaps and what evidence would resolve them. Keep the checklist and statuses private and give no score.
