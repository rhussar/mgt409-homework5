# Campus Customs Operations Desk

Five AI agents help run a fictional shop. They coordinate customer requests, inventory, and cash, while a person approves payments.

![The Campus Customs operations dashboard showing cash, agent roles, and resolved tickets.](docs/media/operations-desk.webp)

## Get started

[![Download demo reports](docs/media/get-started.svg)](https://github.com/rhussar/mgt409-homework5/archive/refs/heads/codex/homework5.zip)

Unzip the download and open `output/desk_tickets.html` in your browser. You can trace each ticket through the team and see how approved payments affect the cash balance. Open `output/resolved_board.html` for the finished dashboard. The reports need no API key.

## How it works

The local React dashboard talks to FastAPI. Five PydanticAI agents use FastMCP tools to read and update the shop’s SQLite data. Model-powered tickets use Portkey. See the [harness notes](output/harness.md) for the agent roles and approval rules.

## Run the three tickets

1. Use **Reset desk** before a full run. This restores the working copy and starts a fresh evidence session. It preserves the complete audit history and Expected plans.
2. Note the starting checking balance. Run each ticket from the board. Fixed obligations deserve priority; the supplied data has $2,400 rent and an $840 vendor invoice competing with purchases for $3,400 cash.
3. When a gold approval card appears, review the amount and projected balance. A human approves or declines. Preparation does not pay; only the human route can execute. The approver name is self-attested for this local simulation.
4. After the decision, click **Continue ticket**. Agents read persisted state, finish the appropriate draft/decision and close the operational task. A closed task does not mean stock arrived or a customer accepted an offer.
5. Review Team summary and Customer draft. Drafts are never sent, no vendor is contacted, and no customer revenue is credited.
6. Use **Export evidence**. The backend also refreshes reports automatically after each run and human decision.

`output/desk_tickets.html` opens directly in a browser and compares the original Expected plan with actual recorded delegations and tools. Its Cash tab reconciles every approved payment to checking. Its Reflection tab evaluates all three recorded ticket runs, including the corrections found during verification. `output/resolved_tickets.json` includes final statuses, outcomes, individual contributions and human decisions. `output/resolved_board.html` holds the final board screenshots when the recorded run is complete.

An error or interruption leaves the real audit trail intact. Continue the unresolved ticket after fixing the cause, or reset for a new full run. No mock agent results replace failed model calls. The working database and evidence files are included for grading; `.venv`, `node_modules`, secrets and local runtime state are excluded.

## Run locally

You’ll need **Python 3.12+** and **Node.js 20.19+** (or 22.12+). Clone the repo and set up the backend:

```bash
git clone https://github.com/rhussar/mgt409-homework5.git
cd mgt409-homework5
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

You can open the board and run the MCP smoke test without a key. For model-powered tickets, copy `.env.example` to `.env` at the repository root and enter your own `PORTKEY_API_KEY`. Keep `.env` private.

### Start the backend and board

In one terminal, with the virtual environment active:

```bash
cd backend
uvicorn main:app --reload --port 8000
```

The backend starts and manages its **own MCP stdio subprocess** and shares that client with all five agents. You do not need to keep a separate manually launched MCP server running. Backend health is at `http://localhost:8000/health`; API docs are at `http://localhost:8000/docs`.

In another terminal, start at the repository root:

```bash
cd frontend
npm ci
npm run dev
```

Open `http://127.0.0.1:5173/`. The board calls `http://localhost:8000`; CORS accepts the localhost and 127.0.0.1 Vite origins on port 5173. Both development servers should remain bound to the local machine. This is a single-operator homework app, not a production authentication system.

### MCP connection and smoke test

The server speaks stdio:

```bash
python mcp_server/server.py
```

A standalone stdio server waits for an MCP client, so it is normal for it not to print a web URL. `.mcp.json` configures compatible clients. Codex uses `.codex/config.toml`; start Codex in this folder after setup so its relative paths resolve here. Private approval and reset tools are disabled in that Codex connection. A trusted project/new client session may be required to load changed MCP configuration. The connection is project-local rather than a change to global servers.

Run the reproducible protocol smoke test:

```bash
python scripts/mcp_smoke.py
```

It starts a subprocess over real MCP stdio, invokes the three original tools and checks returned values against the database. Evidence is written to `output/mcp_smoke.json`. This evidence identifies programmatic MCP calls honestly; it does not pretend that a screenshot or native-tool transcript was captured.

### Reset the sample database

The supplied `data/campus_customs.db` is the original. The working file is `data/campus_customs_new.db`. To start completely fresh with servers stopped:

```bash
cp data/campus_customs.db data/campus_customs_new.db
```

The MCP server adds five small workflow tables to the working copy for approvals, decisions, drafts, exact price quotes and incoming purchase orders. The original is never modified.

## Checks

```bash
python -m pytest tests -q
python scripts/mcp_smoke.py
cd frontend
npm run build
```

The financial tests use temporary database copies and real MCP transport, with no model calls. They cover human authorization, duplicate approvals, insufficient cash at preparation and payment time, the vendor block, incoming stock, resolution prerequisites and reset. Live model runs use the same bounded team as the board. See `output/harness.md` for models, tools, routes, safeguards and limits.

## Submission

Review the prompt log, reflection, screenshots and cash reconciliation before publishing. Include both databases, code, `requirements.txt`, `frontend/package-lock.json`, `.env.example`, `.gitignore`, `.mcp.json`, `.codex/config.toml`, and output evidence. Exclude all real credentials and dependency directories. Publishing and Canvas submission are separate final steps; `output/github_url.txt` is populated only after a real public repository exists.

## References

- [PydanticAI multi-agent applications](https://pydantic.dev/docs/ai/guides/multi-agent-applications/)
- [FastMCP client](https://gofastmcp.com/clients/client)
- [Codex MCP configuration](https://developers.openai.com/codex/mcp)

## Use a coding agent

<details>
<summary><strong>Show the setup prompt</strong></summary>

```text
Set up https://github.com/rhussar/mgt409-homework5 in a fresh local clone.
Run the MCP smoke test with the bundled database, then start the API and dashboard.
Show me the ticket list and where a person reviews approvals.
Ask me to enter my own Portkey key if I want to run the model-powered tickets.
```

</details>
