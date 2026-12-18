# Router (Direction and Routing)

This folder holds the status cards that route the agent to the right notes. The entry file is the root `CLAUDE.md`.

## Contents

| Path | Purpose |
| :--- | :--- |
| `../CLAUDE.md` | Entry file. The agent reads this first in every session. |
| `_templates/` | Blank cards to copy when you start a new project or client. |
| `projects/` | One card per active project. |
| `clients/` | Optional one card per client. |

## Rules

* Keep each card short. Cards point to information; they do not hold it.
* Update `next` and `updated` after every session.
* The required card fields are shown in the templates in `_templates/`.
