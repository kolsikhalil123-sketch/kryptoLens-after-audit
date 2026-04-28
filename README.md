# KryptoLens

Halal-only, long-only crypto trend prediction + execution system.
Three independent services working together.

## Layers

- **`KryptoLens-ML-main/`** — Python/FastAPI. Data pipeline, model
  training, live prediction, signal emission. Runs on `:8000`.
- **`KryptoLens-UI-main/`** — Angular 21. Dashboard, data lab,
  backtest, live monitor. Runs on `:4200`.
- **`KryptoLens-Bot-main/`** — C# .NET 10. Signal receiver,
  Kraken Pro execution, trade lifecycle, Postgres persistence.
  Runs on `:5000`.

## Quick start

### 1. Folder layout

Put all three projects under one parent folder:

```
KryptoLens/
├── CLAUDE.md                   (system map — read by Claude Code)
├── README.md                   (this file)
├── ECOSYSTEM.md                (cross-layer feature tracker)
├── CHANGELOG.md                (session log)
├── FIRST_SESSION_PROMPT.md     (paste into Claude Code day one)
├── .claude/
│   └── settings.json           (Claude Code permissions)
├── docs/
│   ├── architecture.md
│   ├── data-flow.md
│   └── known-issues.md
├── KryptoLens-ML-main/
│   ├── CLAUDE.md               (ML-specific rules)
│   └── …
├── KryptoLens-UI-main/
│   ├── CLAUDE.md               (UI-specific rules)
│   └── …
└── KryptoLens-Bot-main/
    ├── CLAUDE.md               (Bot-specific rules)
    └── …
```

### 2. Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

Then from the `KryptoLens/` root:

```bash
claude
```

Claude Code will auto-read the root `CLAUDE.md`, then the per-layer
one whenever you start working inside that folder.

### 3. Running the services locally

**ML:**

```bash
cd KryptoLens-ML-main
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn api:app --host 0.0.0.0 --port 8000 --reload
```

**UI:**

```bash
cd KryptoLens-UI-main
npm install --legacy-peer-deps
npm start
# http://localhost:4200
```

**Bot:**

Requires .NET 10 SDK + a reachable Postgres. Copy
`TradingBot/appsettings.exampler.json` to `appsettings.json` and
fill in your values (never commit the real file).

```bash
cd KryptoLens-Bot-main/TradingBot
dotnet restore
dotnet run
# listens on http://localhost:5000
```

## Secrets that must line up

The ML scheduler and the Bot webhook share a secret. Generate once:

```bash
openssl rand -hex 32
```

Put the same value in **both** places:

- ML: `live_config.json` → `bot_webhook_secret`
- Bot: `appsettings.json` → `Signal:SharedSecret`

A mismatch causes all signals to be rejected with `invalid_secret`
and the bot silently does nothing.

## Working with Claude Code on this repo

- Open Claude Code from the **root** so it sees all three layers.
- Start non-trivial tasks in **Plan Mode** (Shift+Tab twice).
- Read `CLAUDE.md`, `docs/architecture.md`, and `docs/known-issues.md`
  before asking Claude to change safety-critical code.
- Update `CHANGELOG.md` at the end of each working session and
  `ECOSYSTEM.md` whenever a change spans more than one layer.

## Deployment

Every push to `main` deploys via GitHub Actions:

- ML → EC2 `/home/ubuntu/backend/` + `systemctl restart kryptolens-api`
- Bot → EC2 `/home/ubuntu/bot_publish/` + `systemctl restart kryptolens-bot`
- UI → EC2 `/var/www/kryptolens/` + `nginx reload`

**Pushing to main is a production deploy.** Use branches + PRs for
anything not ready to run against real capital.

## Project status

See `ECOSYSTEM.md` for the full cross-layer status. Short version:

- ML layer is mature — 5 audit batches + hotfixes + 175 green tests
- UI is feature-complete for the current scope
- Bot has two known open issues (Trade table, signal processing)
  to be discussed before any autonomous fix
- Pending decision: address deferred ML API security findings now,
  or disable deploy workflow until after shadow trade
- Pending milestone: first live fetch → train → backtest cycle

## License & ownership

Private project. Not for redistribution.
