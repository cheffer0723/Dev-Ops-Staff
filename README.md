# Dev-Ops-Staff

An [Agency Swarm](https://github.com/VRSEN/agency-swarm) agency with two agents, running on Claude through LiteLLM and deployed on Railway as its own service. The web chat UI is called **Desk**.

Started from the [Agency Swarm GitHub template](https://github.com/agency-ai-solutions/agency-github-template); the template's example agents have been replaced.

## Agents

| Agent | Audience | Model | What it does |
| --- | --- | --- | --- |
| `chief_of_staff` | Internal (founder) | Claude Opus 4.8 | Scope and release manager for a multi-project portfolio. Sorts every idea into Must-have for beta / Cut for now / Out of scope, writes a one-line beta definition and the next 3 actions. `SaveScopePlan` writes plans to `plans/`. |
| `beta_support` | External (testers) | Claude Haiku 4.5 | Support for testers of Asymmetry's pre-beta (asymmetria.io). Answers from `knowledge/` and the pre-beta disclosure only, logs bugs/questions/ideas to `feedback/beta-feedback.jsonl`, and can check Asymmetry's public status plus Railway deploys and logs. |

Shared background for both is in `shared_instructions.md`. For a public tester deployment, expose only `beta_support`.

### Beta Support tools

- `SearchKnowledgeBase` – searches `knowledge/*.md`
- `LogBetaFeedback` – appends to the feedback log
- `CheckAsymmetryStatus` – public HTTP status check (`ASYMMETRY_STATUS_URL`)
- `CheckRailwayStatus`, `FetchRailwayLogs` – read-only Railway visibility (needs `RAILWAY_TOKEN`)

## Run locally

```bash
pip install -r requirements.txt
cp .env.template .env      # set ANTHROPIC_API_KEY at minimum
python agency.py           # terminal demo
python main.py             # FastAPI: Desk chat UI at /, agency API under /my-agency/*
```

## Environment

See `.env.template`.

- `ANTHROPIC_API_KEY` – required
- `APP_TOKEN` – optional bearer token for the HTTP API
- `RAILWAY_TOKEN`, `RAILWAY_PROJECT_ID` – optional, for Beta Support's Railway tools
- `ASYMMETRY_STATUS_URL` – optional status check override
- `PORT` – set by the host; defaults to 8080

## Deploy

Railway builds the `Dockerfile` (`railway.toml`) and runs `python -u main.py`. Connect the repo in the Railway dashboard; no GitHub token needed. This is its own Railway service, separate from Asymmetry.

## Building more agents

`AGENTS.md`, `CLAUDE.md`, `.claude/agents/` and `.cursor/` are the template's agency-builder workflow (PRD → tools → agents → testing). Start from `.cursor/rules/workflow.mdc`.
