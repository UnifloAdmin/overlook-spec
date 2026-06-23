# overlook-spec

> Spec-Driven Development repo for the Uniflo / Overlook Me ecosystem.
> **Every agent working on any sub-project reads from here first.**

---

## How This Repo Works

1. **Specs live in `/specs/<domain>/`** — one file per feature/module.
2. **Cursor agents always read `.cursor/rules/`** — rules loaded automatically per file type.
3. **Use Spec Kit slash commands** to create, plan, and execute work:

| Command | When to use |
|---|---|
| `/speckit-specify` | Defining a new feature |
| `/speckit-plan` | Picking tech approach |
| `/speckit-tasks` | Breaking into tasks |
| `/speckit-implement` | Executing tasks |
| `/speckit-converge` | Checking remaining work |

---

## Repo Structure

```
overlook-spec/
├── specs/
│   ├── auth/          ← CAMA — passkeys, 2FA, sessions, device trust
│   ├── backend/       ← uniflo.api — finance, health, productivity, AI endpoints
│   ├── ui/            ← overlookme.Client — Angular + Ionic + Capacitor web/mobile
│   ├── ios/           ← overlook-me.ios — Swift native iOS
│   ├── ai/            ← omi — LangGraph multi-agent intelligence
│   ├── deployment/    ← Docker, CI/CD, infra, environments
│   └── admin/         ← backrail — Angular admin panel
├── .specify/          ← Spec Kit config, templates, scripts
│   └── memory/
│       └── constitution.md  ← Project principles (fill with /speckit-constitution)
└── .cursor/
    ├── rules/         ← Agent rules loaded per domain
    └── skills/        ← Spec Kit skills
```

---

## Adding a Spec

```bash
# 1. Create the file in the right domain folder
touch specs/auth/passkey-registration.md

# 2. Use the spec template
/speckit-specify Describe the feature here

# 3. Plan it
/speckit-plan

# 4. Tasks → implement
/speckit-tasks && /speckit-implement
```

---

## Sub-Project Map

| Domain | Repo folder | Stack |
|---|---|---|
| Auth | `CAMA` | .NET 10, EF Core, SignalR |
| Backend | `overlookme.api` | .NET 10, MediatR, CQRS, Plaid, Hangfire |
| Web/Mobile UI | `overlookme.Client` | Angular 20, Ionic, Capacitor, PrimeNG |
| iOS | `overlook-me.ios` | Swift, SwiftUI, SPM |
| AI Intelligence | `omi` | Python, FastAPI, LangGraph, pgvector |
| Deployment | all | Docker, docker-compose, GitHub Actions |
| Admin | `backrail` | Angular 21 |

---

## Constitution

Fill this in with `/speckit-constitution` before writing any specs:
→ `.specify/memory/constitution.md`
