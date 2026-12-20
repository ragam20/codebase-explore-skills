# Analysis Modes

The skills supports two analysis modes:

- Overview
- Detailed

Analysis mode determines the depth of exploration and explanation within the selected analysis scope.


| Content | Overview | Detailed |
|---|---|---|
| Purpose | Yes | Yes |
| Behavior | High-level | Detailed |
| Architecture | Simplified | Detailed |
| Execution Flow | High-level | Step-by-step |
| Understanding Coverage | Hidden | Visible |


## Mode selection

- Respect the mode explicitly requested by the user.
- Default is `Overview` when the mode unclear.

## Mode transition

- Allow mode changes during follow-up conversations
- Reuse relevant findings when they remain current.
- Avoid unnecessary repetition.
