# Nightscout MCP Server

A small, experimental Python [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) server that exposes data from a user-supplied [Nightscout](https://nightscout.github.io/) instance to a local MCP-compatible AI client. It is a thin read-only wrapper around selected Nightscout API v1 endpoints, plus a very simple heuristic analysis tool.

This project handles diabetes-related data, but it is not a medical device and has not been clinically validated. This documentation describes software behavior only; the heuristic output must not be treated as medical advice or automated dosing guidance.

## Capabilities

- Connects to a Nightscout instance with `NIGHTSCOUT_URL` and, when needed, `API_SECRET`.
- Sends the API secret as the SHA-1 hex digest expected by Nightscout's `api-secret` header.
- Exposes fixed MCP resources that return JSON text:
  - `nightscout://entries` — latest 10 glucose entries.
  - `nightscout://treatments` — latest 10 treatment records.
  - `nightscout://profile` — the Nightscout profile endpoint response.
  - `nightscout://device_status` — latest device-status response (`count=1`).
- Provides one MCP tool, `suggest_settings(hours=24)`, which:
  - fetches entries, treatments, device-status records, and the profile;
  - calculates average glucose and the percentage of `sgv` values inclusively between 70 and 180 (labeled mg/dL by the code);
  - estimates coverage from record count, assuming five-minute glucose spacing;
  - summarizes average IOB/COB when compatible Loop data is present in device status;
  - returns a JSON array of human-readable heuristic strings.
- Includes live-network helper scripts for connection verification and inspection of the data shapes returned by a configured Nightscout instance.
- Performs only HTTP GET requests; it does not write to or modify Nightscout data.

## Limitations and non-goals

- Experimental personal utility: no automated test suite, packaging metadata, release process, license file, dependency pinning, or CI.
- `suggest_settings` is a simple heuristic despite its name. It does not calculate a validated settings change and does not apply any change.
- The `profile` and `treatments` inputs are fetched but currently have no effect on the analysis output.
- The requested `hours` value is converted to a record count using `hours * 12`; the API queries are not bounded by timestamp. Sensor gaps, varying upload frequencies, and different treatment/device-status frequencies can make the actual time span differ substantially.
- Coverage estimates assume one entry every five minutes.
- Glucose units are not detected or converted; calculations assume numeric `sgv` values compatible with the hard-coded range constants.
- Loop IOB/COB parsing depends on one expected nested device-status schema. Other uploaders or payload shapes may be absent, incomplete, or fail to parse.
- Resource URIs are fixed and do not expose count, date, or filtering parameters.
- HTTP requests have no explicit timeout, retry, caching, or rate-limit handling.
- The server is intended for local MCP use. It does not provide its own remote-access authentication or deployment machinery.
- The helper scripts query a live Nightscout instance and may print raw health/device data. Do not paste their output into public places.

## Requirements

- Python 3 (the exact supported version range is not specified).
- Network access to a compatible Nightscout instance.
- Python dependencies listed in `requirements.txt`:
  - `mcp`
  - `requests`
  - `python-dotenv`

## Setup

```bash
git clone https://github.com/rustytek/nightscoutMCP.git
cd nightscoutMCP
python -m venv .venv
source .venv/bin/activate   # macOS/Linux
# .venv\Scripts\activate    # Windows
pip install -r requirements.txt
```

Copy the example environment file and edit it for the target instance:

```bash
cp .env.example .env
```

```ini
NIGHTSCOUT_URL=https://your-nightscout-instance.example
API_SECRET=your_api_secret_here
```

`API_SECRET` is optional in the client code, but a private Nightscout instance commonly requires it for API reads. Keep real values in `.env`; that file is gitignored. Use HTTPS for the Nightscout URL where possible.

## Usage

Run directly for a local stdio MCP server:

```bash
python server.py
```

More commonly, configure an MCP client to launch it, using a command equivalent to:

```json
{
  "command": "python",
  "args": ["/path/to/nightscoutMCP/server.py"]
}
```

The client environment must make `NIGHTSCOUT_URL` available through the environment or through an accessible `.env` file. If the server is not launched from the repository directory, verify that the client still loads the intended environment configuration.

## Outputs and operational behavior

- MCP resource responses are pretty-printed JSON strings containing the raw endpoint responses.
- `suggest_settings` returns a pretty-printed JSON array of strings. On a Nightscout request failure inside the tool, it returns an error-message string instead.
- The server does not persist data locally beyond normal process output and MCP transport behavior.
- The helper scripts print information to stdout; depending on the script and instance data, that output can include sensitive health and device details.

## Development and verification

There is no automated test suite. A cheap syntax check is:

```bash
python -m py_compile server.py nightscout.py analysis.py verify_connection.py verify_tools.py inspect_data.py
```

Live-network smoke checks require a configured `.env` and a reachable Nightscout instance:

```bash
python verify_connection.py
python verify_tools.py
```

`inspect_data.py` is a troubleshooting aid that prints top-level device-status keys, sample Loop data when present, and OpenAPS keys when present. Treat all live output as sensitive.

## Project structure

| File | Purpose |
|------|---------|
| `server.py` | MCP entry point; defines resources and the `suggest_settings` tool. |
| `nightscout.py` | Minimal Nightscout API v1 HTTP client. |
| `analysis.py` | Glucose statistics and simple heuristic message generation. |
| `verify_connection.py` | Live-network connectivity smoke check. |
| `verify_tools.py` | Live-network exercise of the analysis logic. |
| `inspect_data.py` | Live-network inspection of device-status payload shape. |
| `.env.example` | Placeholder configuration template. |
| `requirements.txt` | Unpinned Python runtime dependencies. |
