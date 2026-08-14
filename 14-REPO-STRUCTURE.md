# Agent OS — Recommended Repository Structure

```text
agent-os/
├─ apps/
│  ├─ web/
│  │  ├─ app/
│  │  ├─ components/
│  │  ├─ features/
│  │  │  ├─ agents/
│  │  │  ├─ runs/
│  │  │  ├─ approvals/
│  │  │  ├─ evaluations/
│  │  │  └─ artifacts/
│  │  └─ lib/
│  │
│  └─ api/
│     ├─ routes/
│     ├─ services/
│     ├─ runtime/
│     ├─ policies/
│     ├─ evaluations/
│     └─ persistence/
│
├─ packages/
│  ├─ shared/
│  ├─ agent-contracts/
│  ├─ runtime-adapter/
│  └─ ui/
│
├─ db/
│  ├─ migrations/
│  └─ seeds/
│
├─ tests/
│  ├─ integration/
│  ├─ e2e/
│  └─ golden/
│
├─ docs/
│
├─ AGENTS.md
├─ README.md
└─ .env.example
```

Keep agent definitions separate from runtime implementation.
