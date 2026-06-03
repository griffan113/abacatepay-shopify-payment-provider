# AGENTS.md

## Project intent
Build a Shopify Payments App that integrates **Abacatepay** (Brazilian PIX/payments provider) as a checkout payment provider. No code exists yet — this repo is a greenfield scaffold.

## Repo state
- No source code, manifests, lockfiles, README, or CI yet. Do not assume a stack; confirm with the user before scaffolding (Node/TS Remix vs. plain Node, etc.).
- Only thing checked in: `skills-lock.json` and skill packs under `.claude/skills/` (Shopify AI toolkit + AbacatePay skill).

## Skills — use them
Load the relevant skill via the `skill` tool rather than guessing API shapes:
- `abacatepay` — AbacatePay API (checkouts, customers, subscriptions, webhooks, payouts, MRR). Covers both code-integration mode (TS/Go) and direct API/agent mode (curl). Use this before fetching `docs.abacatepay.com`.
- `shopify-payments-apps` — primary Shopify skill for this project (Payments Apps API, session/refund/capture/void flows, checkout integration). Start here for anything payment-flow related on the Shopify side.
- `shopify-admin` — Admin GraphQL queries/mutations.
- `shopify-customer` — Customer Account API.
- `shopify-dev` — generic docs search; only use when no API-specific skill applies.

The AbacatePay skill ships extra reference files alongside `SKILL.md` (`rules/`, `examples/`, `tools/`, `tests/`, `utils/`, plus `SKILL-AGENT.md` and `SKILL-CONSOLIDATED.md`); read them on demand from `.claude/skills/abacate-pay/` — they are not auto-injected.

## Abacatepay
The `abacatepay` skill covers most needs. Public API docs at `https://docs.abacatepay.com` are a fallback — do not invent endpoints.

## Conventions
- Skill packs live under `.claude/skills/`; `skills-lock.json` tracks upstream hashes from `Shopify/shopify-ai-toolkit` and `AbacatePay/skills`.
