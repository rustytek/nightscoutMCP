# AGENTS.md — nightscoutMCP

This is the authoritative project and agent-instruction file for this repository. It is self-contained; do not rely on `CLAUDE.md` for project details.

## Project Overview

**nightscoutMCP** is a small experimental Python Model Context Protocol (MCP) server that exposes read-only data from a user-supplied Nightscout instance to a local MCP-compatible AI client. It wraps selected Nightscout API v1 GET endpoints as MCP resources and adds one simple heuristic analysis tool named `suggest_settings`.

- Repo: https://github.com/rustytek/nightscoutMCP
- Language/runtime: Python 3; exact supported version range is not specified.
- Dependencies: `mcp`, `requests`, `python-dotenv` (unpinned in `requirements.txt`).
- No packaging metadata, test suite, CI, license file, or release process is present.
- This is diabetes-adjacent software. Document and modify software behavior only. Do not provide medical advice or represent the heuristic output as clinically validated guidance.

## Architecture and Repository Layout

| Path | Role |
|------|------|
| `server.py` | MCP entry point. Loads environment variables, constructs `NightscoutClient`, defines four fixed resources and the `suggest_settings` tool, then calls `mcp.run()`. |
| `nightscout.py` | Minimal HTTP client for Nightscout API v1. Builds the `api-secret` header and performs GET requests for entries, treatments, profile, and device status. |
| `analysis.py` | Pure-Python statistics and heuristic message generation for the fetched data. |
| `verify_connection.py` | Live-network smoke check that fetches one entry and the profile. |
| `verify_tools.py` | Live-network exercise of the analysis logic using up to 288 recent records per endpoint. |
| `inspect_data.py` | Live-network troubleshooting helper that prints device-status keys, sample Loop data when present, and OpenAPS keys when present. |
| `.env.example` | Placeholder template for `NIGHTSCOUT_URL` and `API_SECRET`. |
| `requirements.txt` | Runtime dependency list, unpinned. |
| `.gitignore` | Ignores `.env`, virtual environments, Python caches, and macOS metadata. |

### Data and control flow

1. `server.py` calls `load_dotenv()` at import/startup, reads `NIGHTSCOUT_URL` and optional `API_SECRET`, and raises immediately if `NIGHTSCOUT_URL` is missing.
2. `NightscoutClient` strips a trailing slash from the base URL. If an API secret is supplied, it sends its SHA-1 hex digest in Nightscout's `api-secret` header.
3. Fixed MCP resources return pretty-printed JSON strings:
   - `nightscout://entries` — latest 10 entries.
   - `nightscout://treatments` — latest 10 treatments.
   - `nightscout://profile` — profile endpoint response as-is.
   - `nightscout://device_status` — device-status endpoint response with `count=1`.
4. `suggest_settings(hours=24)` converts hours to a count with `hours * 12`, then fetches that many entries, treatments, and device-status records plus the profile. It is a count-based query, not a timestamp-bounded query.
5. `analysis.calculate_statistics` uses entries with an `sgv` field to compute average glucose and the inclusive 70–180 time-in-range percentage. The code labels these values mg/dL but performs no unit detection or conversion.
6. `analysis.analyze_settings` receives profile, entries, treatments, and device statuses. Only entries and compatible Loop device-status data currently influence the output; profile and treatments are unused.
7. Loop IOB/COB handling expects nested shapes equivalent to `loop.iob.iob` and `loop.cob.cob`. Other uploader schemas may not parse as intended.
8. The tool returns a JSON array of strings. If one of the Nightscout fetches raises inside the tool, the tool catches it and returns an error-message string instead.
9. `mcp.run()` uses the Python MCP SDK default local server behavior; there is no project-specific remote hosting or authentication layer.

## Build, Run, and Verification Commands

There is no build step. Setup:

```bash
python -m venv .venv
source .venv/bin/activate   # macOS/Linux; use .venv\Scripts\activate on Windows
pip install -r requirements.txt
cp .env.example .env        # then edit placeholders locally
```

Run the MCP server:

```bash
python server.py
```

MCP clients normally launch it as a local stdio server with a command equivalent to `python /path/to/nightscoutMCP/server.py`. Ensure `NIGHTSCOUT_URL` is available through the client environment or an accessible `.env` file.

Cheap offline syntax verification:

```bash
python -m py_compile server.py nightscout.py analysis.py verify_connection.py verify_tools.py inspect_data.py
```

Live-network smoke checks, requiring a configured `.env` and a reachable Nightscout instance:

```bash
python verify_connection.py
python verify_tools.py
```

`inspect_data.py` is only a manual payload-shape troubleshooting helper. All three live scripts can print sensitive real health or device data; do not copy their output into public documentation, tickets, logs, or prompts.

There is no automated test command. Do not claim that tests pass merely because syntax compilation succeeds.

## Implemented vs Experimental vs Absent

### Implemented

- Read-only GET access to Nightscout entries, treatments, profile, and device-status endpoints.
- Fixed-count MCP resources returning raw endpoint JSON as text.
- SHA-1 hashing of a configured API secret for the `api-secret` header.
- Basic average-glucose and inclusive 70–180 in-range percentage calculations over fetched `sgv` values.
- Count-derived coverage text that assumes five-minute glucose spacing.
- Best-effort average IOB/COB summary for one expected nested Loop device-status schema.
- Simple threshold-based heuristic strings in `suggest_settings` output.

### Experimental or partial

- `suggest_settings` is heuristic and unvalidated despite its name. It neither calculates a validated settings change nor applies a change.
- The `hours` argument is approximate because records are selected by count rather than timestamp.
- Device-status compatibility is narrow and schema-dependent.
- Profile and treatment records are fetched but currently ignored by the analysis logic.
- The verification scripts are manual live-network smoke checks, not tests with fixtures or assertions beyond simple success/failure flow.

### Absent / non-goals in the current repository

- No automated tests, mocks, fixtures, CI, packaging, CLI arguments, scheduler, persistence, caching, or release automation.
- No Nightscout write, update, delete, or dosing-control operations.
- No remote deployment, reverse proxy, authentication layer, or multi-user support.
- No unit conversion, data-quality validation, exact time-window filtering, retry policy, timeout configuration, or rate limiting.
- No comprehensive support for OpenAPS, Loop, Trio, xDrip, or other uploader-specific payload variations.

## Project Conventions and Constraints for Agents

- Preserve the lightweight single-purpose design unless the user explicitly asks for a broader architecture.
- Do not add Nightscout write operations, automated therapy-control behavior, or scheduling without explicit user sign-off.
- Do not turn heuristic strings into stronger clinical recommendations. Any analysis change must remain clearly identified as experimental software behavior.
- Do not state or imply medical advice in documentation, examples, comments, or generated sample output. Fixed numeric constants may be documented as implementation behavior, not endorsed as care targets.
- Do not change resource counts, filtering behavior, API authentication behavior, or tool output shape without treating it as a user-visible behavior change and updating documentation.
- Keep dependencies light and preferably limited to the existing small set unless there is a clear need.
- Do not add packaging, CLI parsing, persistence, network server features, or test frameworks unless requested.
- If touching `nightscout.py`, note that requests currently have no explicit timeout and errors are printed before being re-raised.
- If touching analysis, account for missing fields and divergent device-status payloads defensively rather than assuming all Nightscout uploaders share Loop's shape.
- `analyze_settings` currently has a mutable default argument (`device_statuses=[]`); the current implementation does not mutate it, but do not rely on or worsen that pattern.
- Do not commit or push as part of routine edits unless the user explicitly asks; this workspace is managed through a central parent-repository workflow.

## Operational, Privacy, Security, and Safety Notes

- Nightscout data is sensitive health information. Treat every real entry, treatment, profile, device-status payload, log, and helper-script output as potentially identifying and private.
- Never commit or publish real `.env` values, API secrets, hashed secrets, bearer-like credentials, private instance URLs, or raw personal health data. `.env` is gitignored; keep it that way.
- Use only placeholders in documentation and examples.
- The client hashes `API_SECRET` before putting it in the `api-secret` header. Do not log either the raw or hashed value.
- Transport confidentiality depends on the configured Nightscout URL and deployment; recommend HTTPS at a high level without exposing exact private infrastructure details.
- Live verification scripts query the real configured instance and can print raw health/device data. Run them only when live access is intended.
- Be a good API citizen: avoid repeated polling loops or automation that multiplies request volume against a personal Nightscout instance.
- The server performs no local persistence itself, but MCP clients, terminal scrollback, logs, or transcripts may retain returned data.
- Write documentation so it remains safe if this repository is public.

## Agent Quick Reference

| Task | Where |
|------|-------|
| Change MCP resources/tools | `server.py` |
| Change Nightscout endpoint or auth behavior | `nightscout.py` |
| Change statistics or heuristic output | `analysis.py` |
| Check syntax | `python -m py_compile server.py nightscout.py analysis.py verify_connection.py verify_tools.py inspect_data.py` |
| Verify live connectivity | `python verify_connection.py` with configured `.env` |
| Inspect device-status schema | `inspect_data.py`, treating output as sensitive |
| Update human documentation | `README.md` |
| Update canonical agent/project documentation | `AGENTS.md` |
