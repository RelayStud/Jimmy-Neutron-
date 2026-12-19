# AGENTS.md — Relay Studio shared brain

This repo is the single source of truth for every AI tool used at Relay Studio
(Claude, ChatGPT, coding agents). Read this file first, then open only the
docs you need.

## Layout
- `docs/projects/` — one file per active project (goal, status, decisions, people)
- `docs/clients/` — one file per client (contacts, preferences, deliverables)
- `docs/how-to/` — recurring workflows and SOPs
- `docs/decisions.md` — running log of decisions and the reasons behind them

## Rules for any AI tool
1. Keep one copy of each fact. Link to the file instead of repeating it.
2. Propose changes through a pull request (branch `ai/<topic>`); don't push to `main`.
3. Keep files short and scannable. One topic per file.
4. No secrets, passwords, API keys, or payment details in this repo.
5. Put dates (YYYY-MM-DD) on status updates and decisions.

## Updating
When you learn something durable (a decision, a client preference, a workflow
change), add it to the matching file in `docs/` and note it in `docs/decisions.md`
if it was a choice.
