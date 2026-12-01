# Legacy Undocumented Database Natural-Language Gateway

> Role: Forward Deployed AI Engineer (FDE) · Project 2
> Build order: 2 of 40 · Status: not started

## Goal
Spin up a deliberately messy legacy SQL database (cryptic column names, missing foreign keys), expose read-only and approval-gated write tools via MCP, and build a schema-discovery LangGraph agent over it.

## Stack
PostgreSQL (or SQLite), MCP TypeScript SDK, LangGraph, Docker Compose

## Build plan
1. Create the messy legacy DB with seed script (cryptic names, no FKs, mixed types)
2. MCP server exposing read-only tools: list_tables, describe_table, run_select (with row/time limits)
3. Approval-gated write tool that returns a diff preview and requires a confirmation token
4. Schema-discovery LangGraph agent that infers relationships and answers NL questions

## Definition of done
Agent answers 20 NL questions over the legacy DB correctly; writes are impossible without an approval token; all queries logged.

## Working rules for Claude
- Never commit secrets. Keep keys in `.env` and commit `.env.example` only.
- Use synthetic or public data. Do not use real customer data or PHI.
- Keep a `README.md` in this folder updated with setup, run, and test commands once built.
- Add tests for the core logic and an evaluation or benchmark where the goal says measurable.
- Log decisions in a `DECISIONS.md` file when you choose between approaches.
