# Exploration Workflow

1. **Discover the feature.** Skim project instructions and structure. Search for the user's terms, visible behavior, and related symbols. Identify actual entry points such as a browser event, desktop callback, kernel dispatch table, or exported function. Ask only if materially different interpretations remain.
2. **Trace execution.** Follow the trigger through wrappers to the definition that owns each action. For indirect calls, match the invocation to the registration, binding, or dispatch rule and read the selected handler. Matching names alone cannot establish a connection.
3. **Trace data.** For supplied inputs, apply each relevant transformation through the final consumer. Check conditions, failures, and side effects across asynchronous boundaries. If the trace stops early, leave the downstream result open.
4. **Ground the explanation.** Expand into related files only when they could change the explanation. Use tests as examples of expected behavior. Check comments and documentation for stated design reasons. Label any other reasoning as inference.
5. **Guide the reader.** Keep the locations that prove each connection. Select starting points where the reader can follow the trigger, inspect the decisive logic, and find the outcome.
