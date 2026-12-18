# Test Checklist

Status: **not yet tested**. The maintainer will run the clean-machine test and the non-technical test. This checklist is a guide for that review, not a claim that the template passes.

Run these steps in order on a fresh clone. Each step says what you should see if it works.

- [ ] **1. Clone the repository on a clean machine.** Run `git clone https://github.com/arquizade/vip.git` and `cd vip`. Expected: the folder contains `CLAUDE.md`, `README.md`, `router/`, `vault/`, `PROMPTS.md`, and `TESTING.md`.
- [ ] **2. Check that removed folders are gone.** Expected: there is no graph output folder under `vault/`, no hidden helper-script folder under `vault/main/`, no metadata or references folder under `router/`, and no `scripts/` folder at the root. A search of the active files for the old graph tool names returns no matches (the local `_archive/` folder holds the old copies and is ignored by git).
- [ ] **3. Open the folder in Claude Code.** Start a conversation and ask "What is the next step on example-project?" Expected: the agent reads `CLAUDE.md`, then `router/projects/example-project-card.md`, then the example project README and newest session log, and answers with the card's `next` value.
- [ ] **4. Test a chat app.** Open a chat app that cannot read local files. Paste the contents of `CLAUDE.md` at the start of a conversation, then paste prompt 1 from `PROMPTS.md`. Expected: the reply follows the folder map and does not claim to have read files it was not given.
- [ ] **5. Create a new project from the documented copy step (macOS/Linux/Git Bash/WSL).** Run the two `cp` commands from the README with a new name. Expected: `vault/main/01-projects/<name>/README.md` and `router/projects/<name>-card.md` exist, and both still contain placeholders to fill in.
- [ ] **6. Create a new project on Windows PowerShell.** Run the two `Copy-Item` commands from the README. Expected: the same two files exist.
- [ ] **7. Fill in the new project and card.** Replace every placeholder. Expected: a search for `{{` in those two files finds nothing.
- [ ] **8. Run a session.** Ask the agent for the status of your new project. Expected: it reads only the card, the project README, and the newest session log, then stops.
- [ ] **9. Check the example material.** Open `vault/main/01-projects/example-project/README.md`, `2026-11-20-session.md`, and `router/projects/example-project-card.md`. Expected: all three contain real text with no `{{PLACEHOLDER}}` text, and the card's `next` matches the project's current state.
- [ ] **10. End a session.** Ask the agent to write a session log and update the card. Expected: a date-named session log appears in the project folder, and the card's `next` and `updated` fields change.
- [ ] **11. Privacy check.** Create a dummy file in `vault/main/02-notes/`, a dummy session log in `example-project/`, a dummy card in `router/projects/`, and a `.env` file at the root. Run `git status`. Expected: the dummy note, session log, card, and `.env` are ignored; only the example project and template files are tracked. Delete the dummy files afterward.
- [ ] **12. Windows shell note.** Read the Windows note in the README. Expected: it tells you to use WSL or Git Bash for bash scripts and gives PowerShell copy commands.
- [ ] **13. Credits and license.** Open `README.md` and `LICENSE`. Expected: the three credits are present and unchanged, and `LICENSE` still contains the original copyright holder.
- [ ] **14. No unverified performance claims.** Read the README. Expected: there is no page-count or token-count claim presented as a result, and the "Why this works" section says the benefit is a design goal and not a measurement.
