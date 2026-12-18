---
type: project_hub
status: active
tags: [project, example-project]
date: 2026-11-18
summary: "Build a one-page reading list that saves links in the browser."
---

# Example Project: Reading List Page

> AI agents: read this file first. It is the entry point for this project.

## Read order

1. This README: purpose, architecture, and links.
2. The project card at `router/projects/example-project-card.md`: the current next step.
3. The newest session log in this folder (`2026-11-20-session.md`).
4. Other files only when this README or a session log links to them.

Status lives in the card, not here. Do not copy the next step into this file.

## Purpose

A small practice project for learning the folder routing workflow. The page lets me paste a link, give it a short title, and keep the list in the browser's local storage. It has no accounts and no server.

## Scope

* In scope: adding links, marking links as read, deleting links, keeping data after a page reload.
* Out of scope: login, sharing lists, syncing between devices, fetching page titles automatically.

## Architecture

One static HTML page, one CSS file, and one JavaScript file. All state lives in a single array saved under the local-storage key `reading-list`. The page redraws the list from that array after every change.

## Key decisions

* Store data in local storage instead of a backend: the project stays simple and runs from a single folder. See [[2026-11-20-session]].
* Fetch page titles later, not in the first version: cross-origin requests add failure cases that are not needed for practice.

## Open questions

* Should the list keep the order links were added, or sort unread links first?

## Related notes

* [[zettel-one-home-per-fact]]

## Session logs

Each working session writes one log in this folder, named `YYYY-MM-DD-session.md`.
