# Exploration Workflow

1. **Discover the feature.** Skim project instructions and structure. Search for the user's terms, visible behavior, and related symbols. Identify actual entry points such as a browser event, desktop callback, kernel dispatch table, or exported function. Ask only if materially different interpretations remain.
2. **Trace execution.** Follow the trigger to the relevant outcomes. Find the call, registration, binding, or configuration that connects each important step. For indirect dispatch, inspect how the target is selected. Matching names alone cannot establish a connection.
3. **Trace data.** Follow the values that affect the outcome. Identify transformations, conditions, state changes, and side effects. Follow error paths when they change what the caller or user experiences.
4. **Ground the explanation.** Expand into related files only when they could change the explanation. Use tests as examples of expected behavior. Check comments and documentation for stated design reasons. Label any other reasoning as inference.
5. **Guide the reader.** Cite the relevant path, symbol, and line when available. Order the reading list so each stop explains what to look for and how to find the next step.

For example, a publisher emitting `PaymentCompleted` and a worker calling `sendEmail()` establish two local paths. If the subscription mapping is unavailable, describe each separately and name the missing mapping in **What Remains Unknown**.
