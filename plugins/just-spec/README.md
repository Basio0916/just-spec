# Just Spec plugin

This directory is the installable Claude Code plugin exposed by the repository marketplace.

Commands:

- `/just-spec:spec <request>` — dynamically resolve material ambiguity, persist one behavioral contract whose acceptance criteria are observable, and end with the `/just-spec:impl` line that runs it. It has no fixed question limit and splits only on semantic capability boundaries. A question can be put on hold, which blocks the spec until someone answers it.
- `/just-spec:impl <spec-path>` — implement a ready spec in the current session, verify every acceptance criterion against the contract, and write the per-AC evidence to `.just-spec/evidence/<slug>.md`.

The spec carries the rules of the run in its Completion section, so the same spec can also be handed to Claude Code's `/goal` for a long or unattended run.

Core testing rule:

> Tests come from the contract, not the implementation.

Project documentation: https://github.com/Basio0916/just-spec
