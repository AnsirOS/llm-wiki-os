# llm-wiki-os

An LLM-managed, LLM-operated knowledge base — local-first, with SQLite at the core.

Inspired by Andrej Karpathy's idea of an LLM-maintained personal wiki, with one deliberate departure: the source of truth is a **SQLite database**, not a folder of Markdown files — the Markdown wiki is still there, but as a deterministic, lossless **export**.

- **SQLite as the single source of truth** — your whole library in one portable file; agents read and write it through commands, never raw SQL.
- **Exportable Markdown wiki** — a git-friendly, lossless projection of the database: diff it, back it up, rebuild from it, take your data anywhere.
- **Agent-native CLI** — built for coding agents (e.g. Claude Code): `brain` commands cover ingest, dedupe, claim, digest, search and more, with concurrency safety built in.
- **Web UI kanban** — your knowledge pipeline (inbox → sources → candidates → wiki) as a board, plus a wiki renderer with backlinks; humans click, agents type.
- **One-command install & upgrade** — distributed via npm; schema migrations never touch your data or customizations.

**Status: pre-alpha, design phase.** No releases yet.
