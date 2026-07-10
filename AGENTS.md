# Agent Instructions

Read order:

1. `README.md`
2. `docs/operating-model.md`
3. `schemas/agent-trust-ledger.schema.json`
4. `templates/ledger-entry.example.json`
5. `checklists/review-checklist.md`

Allowed tasks:

- Draft a new ledger entry from a completed agent task.
- Validate a ledger entry against the schema.
- Identify missing evidence, missing approvals, or unclear next actions.
- Suggest narrower review checkpoints.

Safety boundaries:

- Do not invent tests, approvals, owners, or evidence.
- Mark unknown fields as `unknown` or add them to `open_questions`.
- Do not include secrets, credentials, private customer data, local absolute paths, or private draft URLs.
- Keep output concise and auditable.
