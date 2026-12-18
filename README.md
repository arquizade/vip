# VIP: Vault-Index-Priority

**What this folder is:** a small, beginner-friendly knowledge base for working with AI agents. It gives the agent one entry file and a short route to the right notes, so the agent does not need to read everything.

**Who it helps:** beginners who are learning to work with AI coding agents and want a simple folder layout they can understand and maintain.

**First step:** open this folder in Claude Code (or another tool that reads `CLAUDE.md`). If you use a chat app, paste `CLAUDE.md` at the start of the conversation. Then follow **Quick start** below.

## How it is organized

The template separates two jobs:

1. **Direction (root `CLAUDE.md`, `router/`):** The entry file and small status cards tell the AI agent where to look and what to do next.
2. **Memory (`vault/main/`):** An Obsidian vault holds project entry points, session logs, and short notes.

The framework combines two methods:

* **ICM (Interpretable Context Methodology):** The folder structure is the instruction set.
* **PARA (Projects, Areas, Resources, Archive):** Organizes the vault by how active each item is. This beginner version keeps only the folders a new user needs: projects, notes, and archive.

### Why this structure

A large knowledge base can make an AI agent slower and less accurate: reading unrelated files adds noise, and stale notes can compete with the current status. This template is designed to reduce that noise by routing the agent through a known reading order. It is a design goal, not a measured result. No token counts or page counts have been benchmarked in this repository.

## Quick start

### Requirements

* [Claude Code](https://docs.claude.com/en/docs/claude-code) or another AI coding CLI that reads `CLAUDE.md`
* A chat app where you can paste text, if you are not using a coding CLI
* [Obsidian](https://obsidian.md) (optional, but recommended for the vault)

No Python installation or graph tool is needed.

### Setup

```bash
git clone https://github.com/arquizade/vip.git
cd vip
```

Create a project from the template with a plain copy. Choose the version for your shell:

```bash
# macOS / Linux / Git Bash / WSL
cp -r vault/main/01-projects/_template vault/main/01-projects/my-first-project
cp router/_templates/project-card-template.md router/projects/my-first-project-card.md
```

```powershell
# Windows PowerShell
Copy-Item -Recurse vault/main/01-projects/_template vault/main/01-projects/my-first-project
Copy-Item router/_templates/project-card-template.md router/projects/my-first-project-card.md
```

Then:

1. Open the `vip/` folder in your AI tool. Claude Code reads the root `CLAUDE.md` automatically. `AGENTS.md` links to the same file.
2. Open `vault/main/` as a vault in Obsidian.
3. Fill in the new project README and card. Replace every remaining `{{PLACEHOLDER}}`.
4. Start a session. Ask the agent for the project status. It should open only the card, then the project README, then the newest session log.
5. At the end of the session, ask the agent to write a session log using the template.

A filled-in project is included at `vault/main/01-projects/example-project/` if you want to see the finished shape first.

### Windows note

The PowerShell copy commands above work without extra tools. If you run any bash script or bash command from this repository on Windows, use **WSL** or **Git Bash**.

## Folder map

```text
vip/
├── CLAUDE.md                     Entry file: reading order and folder map
├── AGENTS.md                     Symlink to CLAUDE.md for other AI tools
├── README.md                     This file
├── PROMPTS.md                    Sample requests to paste into an agent
├── TESTING.md                    Step-by-step test checklist
├── LICENSE                       MIT license
├── .gitignore                    Files excluded from git
├── router/                       Direction: status cards and card templates
│   ├── README.md                 Guide to the router folder
│   ├── _templates/               Blank cards for new projects and clients
│   ├── projects/                 One status card per project
│   └── clients/                  Optional one status card per client
├── vault/                        Memory
│   ├── README.md                 Guide to the vault
│   └── main/                     Obsidian vault
│       ├── README.md             Vault folder guide
│       ├── 01-projects/          Active projects, one folder each
│       │   ├── _template/        Starting point. Copy it, do not edit it.
│       │   └── example-project/  Filled-in example
│       ├── 02-notes/             Short notes, one idea per note
│       ├── 03-archive/           Finished or inactive work
│       └── _templates/           Session log and note templates
└── _archive/                     Copies of files removed in this revision
```

## The "Single Source of Truth" rule

Every fact lives in exactly one place. For example, status and the next step live in `router/projects/<project>-card.md`, while the project story and decisions live in `vault/main/01-projects/<project>/`. If a fact needs a second home, link to the first home instead of copying it.

## Typical session flow

1. The agent reads the root `CLAUDE.md`.
2. It opens `router/projects/<project>-card.md` and reads the `next` field.
3. It follows the card's `Vault folder` path and reads that folder's `README.md`.
4. It reads the newest session log in that folder.
5. It works on the task using only the files the task needs.
6. It writes a session log and updates the card's `next` and `updated` fields.

## Tool notes

* **Claude Code** reads the root `CLAUDE.md` automatically when you open the folder. Other coding agents may read `AGENTS.md`, which links to the same file.
* **Chat apps** (for example, ChatGPT or Claude in a browser) do not read files from your computer automatically. Paste the contents of `CLAUDE.md` at the start of a conversation, then ask your question.

## Why this works

This section describes the intended effect, not a measured benchmark.

**Before:** A beginner asks, "What is the next step on the website project?" There is no routing file, so the agent searches the whole vault. It opens old projects, archived notes, templates, and unrelated files before finding the current status. Some of what it reads is stale, and the answer may mix old and new decisions.

**After:** With this template, the agent reads `CLAUDE.md`, opens `router/projects/website-card.md`, reads the `next` field, then opens only `vault/main/01-projects/website/README.md` and the newest session log. It stops when it has what the task needs. Reading fewer unrelated files is the design goal; no token counts or page counts have been measured here.

## Privacy warning

Do not store client data, personal data, passwords, API keys, or other secrets in this template. The included `.gitignore` ignores real notes, project folders, session logs, cards, client files, and common secret files by default, but `.gitignore` is not a guarantee: check `git status` before you commit or push. Keep real work in a private copy or a private repository. If you intentionally want to version a project in a private repo, remove or adjust the matching `.gitignore` pattern.

## Adapting VIP to your work

* Edit `vault/main/01-projects/_template/README.md` to change the sections every project gets.
* Add a card for each project or client. Keep cards short.
* Rename folders if your vault uses a different structure, and update `CLAUDE.md` and the READMEs to match.

## Credits

VIP builds on these projects and ideas:

* PARA method: [heyitsnoah/claudesidian](https://github.com/heyitsnoah/claudesidian)
* ICM folder structure: [RinDig/Interpretable-Context-Methodology](https://github.com/RinDig/Interpretable-Context-Methodology/tree/main)
* "Single Source of Truth" concept, originally "One Home Per Fact": Kenneth, [BrewedOps](https://brewedops.com/about/)

## License

MIT. See `LICENSE`.
