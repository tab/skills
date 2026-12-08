# Model selection

The orbiter selects the model and effort for each assignment from the current host and account's available options.
Select the smallest available model that can complete the assignment reliably.
Assess the research question, not the prompt length or source count.
Respect the user's model and effort choices and the host's restrictions on models, effort and delegation.
Never change the main session's model or effort.

| Assignment | Work required                                                       | Model tier             | Effort preference            |
| ---------- | ------------------------------------------------------------------- | ---------------------- | ---------------------------- |
| Simple     | Retrieve a fact, find a decision or extract explicit requirements   | Small                  | Low or medium                |
| Medium     | Trace a flow, compare contracts or reconcile related sources        | General-purpose        | High when supported          |
| Hard       | Resolve conflicting authority or analyze a complex cross-system gap | Most capable available | High or xhigh when supported |

An architecture review does not require the largest model for every assignment.
An agent that extracts requirements can use a smaller model than an agent that resolves a contract conflict.

## Use model families

Use family names as examples, not as fixed model identifiers:

- Codex: Luna, Terra, Sol or Astra
- Claude Code: Haiku, Sonnet or Opus

Do not assume that a family is available with the user's subscription.
Family names do not establish a fixed capability ranking or price.
Compare the available models against the assignment's needs.
Consider visual input and source tools when selecting a model for browser research.

Before each assignment, verify the host's available models and supported effort controls.
Resolve the chosen family to an available model identifier when starting the agent.
Do not invent an identifier, assume a version or pass another provider's identifiers to the host.
Report the selected model, effort and reason.

## Handle unavailable options

If a preferred family is unavailable, select a suitable available model and report the substitution.
Keep any explicit user requirement for a particular model or effort.
If no available option meets that requirement, report the limit and continue independent work.

Use low effort for direct extraction and medium effort when a simple assignment needs comparison, if supported.
Use high effort for medium and hard assignments when supported.
Use xhigh only when supported and the unresolved question requires deeper reasoning.
If the host cannot set effort per agent, report the effective value when known or state that it is unknown.
Do not claim that a model or effort setting took effect without host evidence.

If an agent needs a stronger model, retain its evidence.
Assign only the unresolved question to a stronger available model.
A larger model does not resolve missing source access.
