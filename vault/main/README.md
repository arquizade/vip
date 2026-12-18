# Obsidian Vault

This beginner version keeps only the folders you need.

| Folder | What goes here |
| :--- | :--- |
| `01-projects/` | Active work with an end point, one folder per project. |
| `02-notes/` | Short notes with one idea per note. |
| `03-archive/` | Finished or inactive work you want to keep but not read every day. |
| `_templates/` | Templates for session logs and notes. |

## Project folders

The `01-projects/_template/` folder is the starting point for every project. Do not work inside it. Copy it from the repository root:

```bash
cp -r vault/main/01-projects/_template vault/main/01-projects/my-first-project
cp router/_templates/project-card-template.md router/projects/my-first-project-card.md
```

Each project folder contains:

* `README.md`: the entry point. The AI agent reads it first. It holds purpose, architecture, decisions, and links.
* `YYYY-MM-DD-session.md`: one log per working session.

## Rules

* Use the templates in `_templates/` for session logs and notes.
* Keep one idea per note in `02-notes/`.
* Link related notes with wikilinks, such as `[[zettel-one-home-per-fact]]`.
* When a project ends, move its folder to `03-archive/` and set the card's `status` to `done`.
