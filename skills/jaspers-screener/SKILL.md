---
name: jaspers-screener
description: Screen US public companies on SEC XBRL fundamentals, 13F institutional holdings, insider trades, 13D/G ownership, and qualitative filing or transcript criteria with the Jaspers Screener MCP server at https://screener-api.jsprai.com/mcp. Use when asked to find US SEC registrants matching quantitative or qualitative criteria, inspect funnel steps, diff screen revisions, or verify loc:v1 SEC citations.
license: MIT
metadata:
  author: Jaspers
  version: 2.0.0
  homepage: https://jsprai.com/agents.md
---

# Jaspers Screener

A hosted MCP server (`jaspers-screener`) over US SEC registrants on Research Core: XBRL financial statement fundamentals, 13F institutional holdings, insider transactions from Forms 3, 4 and 5, 13D/G beneficial ownership, SEC filings (10-K, 10-Q, 8-K, DEF 14A), and earnings call transcripts. The Screening Guide turns a plain-English request into a multi-step quantitative and qualitative plan, runs it, reuses unchanged parent steps across edits, and attaches verifiable `loc:v1:` citations.

Not for: trade execution, companies outside the US SEC registrant universe, live tick-level market data, or investment advice.

## Connect

- Endpoint: `https://screener-api.jsprai.com/mcp`, MCP Streamable HTTP.
- Auth: OAuth 2.0 bearer token with scope `mcp`. An unauthenticated request answers `401` with `WWW-Authenticate: Bearer ... resource_metadata="https://screener-api.jsprai.com/.well-known/oauth-protected-resource/mcp"`.
- Protected resource metadata names the authorization server `https://account.jsprai.com`. Its RFC 8414 metadata is at `https://account.jsprai.com/.well-known/oauth-authorization-server`: authorization code grant with PKCE `S256`, refresh tokens, public clients, dynamic client registration at `/oauth/register`, and client ID metadata documents (`client_id_metadata_document_supported: true`).
- Send `Authorization: Bearer <access_token>` on every request. A Jaspers account is created on first sign-in. Accounts without an active Screener entitlement receive HTTP `403`; point the user to https://account.jsprai.com/auth/account.

## Tools

`screen_guide`, `screen_view`, `screen_session`, `screen_events`, `screen_run_status`, `screen_results`, `screen_inspect_step`, `screen_edit`, `screen_run`, `screen_cancel`, `screen_retry`, `screen_citation`, `screen_skills`. The live `tools/list` is authoritative; read each tool's description and annotations before calling it.

## Interactive MCP App

`screen_view(session_id, screen_run_id?, diff_against_run_id?)` is a read-only, idempotent tool bound to the MCP App resource `ui://jaspers-screener/screen-view.html` (`text/html;profile=mcp-app`). In UI-capable MCP hosts (Claude, ChatGPT, VS Code, Jaspers Terminal), calling `screen_view` opens the interactive monochrome Screener ledger with live step-funnel progress, clickable intermediate step inspection, revision diff markers, CSV export, and a side-by-side SEC source verification drawer.

## Workflow

1. Call `screen_guide(message, session_id?, guide_skill?)` to plan and run a screen (or explain an existing one). It returns immediately with `session_id` and the running `turn`.
2. In UI-capable MCP hosts, call `screen_view(session_id)` right after `screen_guide` so the user can follow live step progress and inspect cited matches directly in the widget.
3. In headless or CLI hosts, follow progress with `screen_events(session_id, after_seq)` or `screen_run_status(session_id, screen_run_id, wait_seconds=30)` and retrieve every cited row with `screen_results(session_id, screen_run_id, wait_seconds=30)`.
4. To inspect who passed or was filtered out at an intermediate funnel stage, call `screen_inspect_step(session_id, screen_run_id, step_id)`.
5. To refine filters, columns, or qualitative questions while automatically reusing unchanged parent steps, call `screen_edit(...)` and then `screen_run(session_id, revision_id)`. Pass `diff_against_run_id` to `screen_results` or `screen_view` to see added and removed tickers.
6. Call `screen_citation(locator)` on any `loc:v1:` locator to retrieve the exact source filing or transcript passage in context. Use `screen_cancel` or `screen_retry` to control active or partial runs.

## Reporting

- Every figure, verdict, and quote must trace to a tool result; never fill gaps from memory.
- Preserve `null` as not reported, never zero, and state the fiscal period or filing date returned by the tool.
- Cite verifiable `loc:v1:` locators and source filing details from `screen_citation`.

## More

- Agent instructions for all of Jaspers: https://jsprai.com/agents.md
- Server card: https://jsprai.com/.well-known/mcp/server-card.json
- The same server inside Jaspers Terminal: https://github.com/JaspersAI/plugin-screener-mcp
