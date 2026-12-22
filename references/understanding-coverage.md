# Understanding Coverage

Check the following internally at the requested depth.

- Does the explanation directly answer every relevant part of the user's question?
- Are the relevant components, responsibilities, boundaries, and relationships?
- Does each cited location support the claim or connection it is used to explain
- When behavior matters, are the triggers, execution paths, data transformations, state changes, and side effects accounted for?
- Which conditions, constraints, dependencies, and exceptions could materially change the answer
- Where does direct evidence end, and which conclusions depend on inference or unverified behavior
- Can the reader follow and verify the explanation from the suggested starting points without guessing a missing connection?

Assign each item a status.

| Status | Meaning |
|---|---|
| Satisfied | The available evidence supports the explanation at this depth. |
| Not Applicable | The item has no bearing on the question. |
| Unresolved | The item matters, but the evidence is missing or inconclusive. |

Follow a remaining lead if it could materially change the answer. Stop once the question is answered or more reading is unlikely to close a gap. Report only relevant gaps and what evidence would resolve them. Keep the checklist and statuses private and give no score.
