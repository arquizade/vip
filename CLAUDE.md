# Folder Router

You work inside a small knowledge repository. Read only what the task needs, then stop.

## Reading order

1. Read this file.
2. For project status or next step, read `router/projects/<project>-card.md`.
3. Open the card's vault folder. Read its `README.md`, then the newest `YYYY-MM-DD-session.md` in that folder.
4. Open another file only when the README, session log, or task points to it.

Stop after reading the files the task needs. Do not search `vault/main/` broadly.

## Folder map

| Path | What it holds |
| --- | --- |
| `router/projects/` | One status card per project, with `next` and `updated` |
| `router/clients/` | Optional one status card per client |
| `router/_templates/` | Blank cards to copy |
| `vault/main/01-projects/` | One folder per project: README and session logs |
| `vault/main/01-projects/_template/` | Starting point. Copy it, do not edit it. |
| `vault/main/02-notes/` | Short notes, one idea per note |
| `vault/main/03-archive/` | Finished or inactive work |
| `vault/main/_templates/` | Session log and note templates |

## Rules

1. Read the project `README.md` before any other file in its folder, then the newest session log.
2. Status lives in the card. Do not copy the next step into the project README.
3. Do not create a card for a project that has no `README.md`.
4. Use kebab-case for new files and folders. Session logs start with `YYYY-MM-DD`. Cards end with `-card.md`.
5. Do not store client data, personal data, or secrets in this repository.

## Ending a session

1. Write `vault/main/01-projects/<project>/YYYY-MM-DD-session.md` from `vault/main/_templates/session-log-template.md`.
2. Update the card's `next` and `updated` fields.
