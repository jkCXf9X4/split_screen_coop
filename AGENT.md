# AGENT Instructions

This repository is a living record for planning and building a same-PC online co-op game workflow.

## Non-Negotiable Rule

Persistent storage tracking is required for every meaningful task.

Before finishing any implementation, update the state records in `docs/state/`.
If a task changes requirements or design, update the corresponding docs as part of the same work.

## Workflow

1. Read the current state record before starting new work.
2. Capture the task intent in the requirements docs if it changes scope.
3. Record design choices in the decisions log when you make a tradeoff.
4. Update the persistent state file with progress, blockers, and next steps.
5. Leave the repo in a state where the next contributor can continue without re-discovering context.

## Documentation Rules

- Keep entries short and concrete.
- Prefer dated notes for changes, decisions, and open questions.
- Keep the state record current; do not treat it as optional or archival.
- Use the docs as the source of truth for what is planned, decided, and still unknown.

## Definition of Done

A task is not done until:

- the relevant code or content changes are complete,
- the requirements doc reflects the intended behavior,
- the decision log captures any meaningful tradeoffs,
- the persistent state file has been updated.
