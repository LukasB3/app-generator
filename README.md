# App Generator

Describe a small web app in a sentence and get a link to a working, deployed version a few minutes later. An AI coding agent writes the app. Plain code decides whether it goes live.

**Live:** [app-generator.lukasbossert.com](https://app-generator.lukasbossert.com)

![The start page: a request field and the six steps every build takes](docs/screenshot.webp)

## What it does

- Builds single-page web apps from a request such as "a sign-up list for our street party" or "a weather dashboard for any city"
- Shows the build while it runs: the step it is in and the files the agent writes
- Apps can share data between their visitors in Postgres tables and show live weather and exchange rates
- Every build ends with a receipt: time per step, tokens, cost and the agent's tool calls
- With an optional e-mail login an app stays online for ten days instead of one and can be changed with another request

## How it works

I built this on one assumption: every request is hostile and the agent can be hijacked completely. So the agent can reach nothing worth stealing, and nothing it writes is published before it has passed checks the agent has no influence on.

```mermaid
flowchart LR
  V[Visitor] --> W[Website]
  W --> O[Orchestrator<br/>limits, queue]
  O --> S[Sandbox container<br/>Claude Code, file tools only]
  S --> P[Key proxy] --> A[Anthropic API]
  S --> D[Database gateway]
  O --> C[Checker<br/>plain code]
  C --> B[Browser check<br/>no network, gVisor]
  B --> G[Publisher] --> H[GitHub Pages]
```

1. The orchestrator applies rate limits and budgets, and a small model turns away gibberish, abuse and requests that carry personal data.
2. Claude Code runs headless in a throwaway container. Its tools are limited to the files of one app, plus three tools to ask for database tables.
3. A checker inspects every file, then the app is opened once in a headless browser. If they find problems, the agent gets one round to fix them.
4. What passes is committed to a separate repository and served by GitHub Pages.

## What keeps it safe

| The agent might try to | What stops it |
| --- | --- |
| run commands or reach the internet | It has no shell and no web tools. The container runs as an unprivileged user on a read-only root filesystem, and its network leads to two addresses only: the key proxy and the database gateway. |
| steal the API key | The key exists only in the proxy. The container gets a signed token that is bound to one job and expires with it. |
| run up a bill | The proxy counts every token against a budget per job. Limits per visitor, per day and per month sit on top. |
| publish something harmful | The checker accepts static files only, rejects external URLs, inline scripts, iframes and password fields, and gives every page a strict Content Security Policy. |
| get at the database | It can only ask a gateway for tables. The gateway builds every statement itself, and only after the app has passed the checker. |
| take over the server | The web-facing process has no Docker access. A root-owned launcher starts containers with fixed settings, and generated code runs in one place only: the browser check, without network, under gVisor. |

The full reasoning and the trade-offs that remain are in [docs/threat-model.md](docs/threat-model.md).

## Measuring the agent

A change to the agent's instructions or its model is measured before the site gets it. An eval run builds 16 fixed requests with the real pipeline and records whether an app came out, how long it took and what it cost. For the looks I compare screenshots of two variants side by side without knowing which is which. That is how the current instructions were chosen (I preferred them for 12 of 16 requests) and Sonnet 5.5 over Opus 5.5 (8 to 2 with 6 ties, at half the cost). The numbers are in [docs/evals.md](docs/evals.md).

## Stack

TypeScript on Node 22 · Fastify · SQLite · Docker and gVisor · Claude Code · Supabase (Postgres, Auth) · Vite · Vercel · GitHub Pages

## Development

```sh
nvm use
cd orchestrator && npm ci && npm test   # checker, key proxy, launcher, API and queue
cd ../dbgate && npm ci && npm test      # database gateway
cd ../web && npm ci && npm run dev      # expects the API on http://localhost:8787
```

The tests cover the parts that carry the security claims, and CI runs the browser check for real under gVisor. See also [limits](docs/limits.md) and [deployment](docs/deployment.md).
