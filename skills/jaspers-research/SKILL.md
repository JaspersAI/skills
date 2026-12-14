---
name: jaspers-research
description: Run institutional equity and credit research over SEC filings, XBRL fundamentals, ownership, insider forms, and earnings transcripts with verified loc:v1 and calc citations using the Jaspers Research MCP server at https://research-api.jsprai.com/mcp. Use when asked to analyze a company, bridge financial statements, audit debt covenants or management claims, compare peers, or verify SEC quotes and derived calculations.
license: MIT
metadata:
  author: Jaspers
  version: 2.0.0
  homepage: https://jsprai.com/agents.md
---

# Jaspers Research MCP

A hosted MCP server (`jaspers-research`) over Research Core for institutional equity and credit research: SEC filings (10-K, 10-Q, 8-K, DEF 14A, Forms 3/4/5, 13D/G, 13F), XBRL fundamentals, earnings call transcripts, custom `@agent_id` personas, read-merged Evidence Ledgers (with explicit conflict and coverage-gap tracking), verifiable `calc:` derivations, durable artifacts, and `loc:v1:` source citation resolution.

Not for: trade execution, companies outside the US SEC registrant universe, live tick-level market data, or investment advice.

## Connect

- Endpoint: `https://research-api.jsprai.com/mcp`, MCP Streamable HTTP.
- Auth: OAuth 2.0 bearer token with scope `mcp`, issued by `https://account.jsprai.com` for the resource `https://research-api.jsprai.com/mcp`. Protected resource metadata: `https://research-api.jsprai.com/.well-known/oauth-protected-resource/mcp`. Authorization server metadata: `https://account.jsprai.com/.well-known/oauth-authorization-server` (authorization code with PKCE `S256`, refresh tokens, public clients, dynamic client registration at `/oauth/register`, and client ID metadata documents).
- An unauthenticated request answers `401` with `WWW-Authenticate: Bearer ... resource_metadata="https://research-api.jsprai.com/.well-known/oauth-protected-resource/mcp"`.
- Accounts without an active Research entitlement receive HTTP `403`; point the user to https://account.jsprai.com/auth/account.

## Tools

`research_ask`, `research_view`, `research_sessions`, `research_session`, `research_events`, `research_execution_status`, `research_inspect_step`, `research_ledger`, `research_artifact`, `research_citation`, `research_skills`, `research_session_update`, `research_cancel_turn`, `research_plan`, `research_revise_plan`, `research_approve_plan`, `research_reject_plan`, `research_cancel_execution`, `research_retry_execution`, `research_agent_list`, `research_agent_save`, `research_agent_delete`. The live `tools/list` is authoritative; read each tool's description and annotations before calling it.

## Interactive MCP App

`research_view(session_id)` is a read-only, idempotent tool bound to the MCP App resource `ui://jaspers-research/workspace-view.html` (`text/html;profile=mcp-app`). In UI-capable MCP hosts (Claude, ChatGPT, VS Code, Jaspers Terminal), calling `research_view` opens the interactive monochrome Research Workspace showing the cited report, Evidence Ledger (with Conflicts and Coverage Gaps), live Core DAG steps, durable artifacts, and a dual Source Verification and Calculation Inspector drawer.

## Workflow

1. Call `research_ask(message, session_id?, agent_ids?, workflow_skill?)` to start a research turn. Auto-created MCP sessions default to `approval_policy="auto"` so runs execute directly on account credits unless an explicit `approval_policy` is passed.
2. In UI-capable MCP hosts, call `research_view(session_id)` right after `research_ask` so the user can follow live Core steps and inspect cited passages and calculations directly in the workspace.
3. In headless or CLI hosts, poll `research_session(session_id, wait_seconds=30)` (or `research_execution_status(session_id, execution_id, wait_seconds=30)`) or stream incremental updates with `research_events(session_id, after_seq)` until the turn completes.
4. Inspect the session's read-merged Evidence Ledger (entries, conflicts, coverage gaps, calculations) with `research_ledger(session_id)`, materialized step rows with `research_inspect_step`, and saved memos or tables with `research_artifact(session_id, artifact_id?)`.
5. Call `research_citation(locator, session_id?)` to verify any `loc:v1:` filing or transcript quote in context or inspect a `calc:` derivation formula and its source locators.
6. Use `research_skills` and `research_agent_list` / `research_agent_save` to discover workflow, planner, and reader skills or manage custom `@agent_id` personas.

## Reporting

- Every number, derivation, and quote must trace to a tool result; never fill gaps from memory.
- Quote the filing or transcript verbatim, name the form and date, and state the fiscal period for every metric.
- Surface any conflicts or coverage gaps recorded in the Evidence Ledger rather than smoothing them over.

## More

- Agent instructions for all of Jaspers: https://jsprai.com/agents.md
- Server card: https://jsprai.com/.well-known/mcp/research-server-card.json
- The same server inside Jaspers Terminal: https://github.com/JaspersAI/plugin-research-agents
