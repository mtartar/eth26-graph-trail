# AGENTS.md — eth26-graph-trail

Stablecoin transfer ledger with on-chain provenance and NL query layer.

## Security Guardrails

- Never read, display, or commit real `.env` files, private keys, or secrets (only `.env.example`).
- Never push directly to `main`: use a feature branch and PR.

## Essential Commands

```bash
ruff check backend frontend
pytest -q
```
