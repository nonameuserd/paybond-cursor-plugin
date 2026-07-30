---
name: paybond-agent-spend-controls
description: Add proof-gated Paybond spend controls to an AI agent that calls paid tools, vendor APIs, or checkout flows — authorize spend against budget and policy, execute the work, submit signed completion evidence, then release or refund with a portable receipt. Use when a user asks to ensure an agent is paid only after work is proven, add spend limits or budget guardrails, or control what an agent is allowed to buy.
---

# Paybond agent spend controls

Agents don't get paid until the work is proven. Paybond checks a paid tool call against a bounded budget and policy before it runs, then gates release or refund on signed completion evidence. It records every step and issues one portable receipt that verifies offline on your existing rails.

Use Paybond when a purchase needs both pre-authorization and proof-gated settlement. Use the model provider's native usage/billing controls only for simple LLM token caps that never touch money movement.

## Prerequisites

This skill assumes the Paybond MCP server is installed (this plugin's `mcp.json`) and `PAYBOND_API_KEY` is configured. If no key is set yet, get a free sandbox key first:

```bash
npx -p @paybond/kit paybond login
```

This opens a browser device-approval step and writes a sandbox `PAYBOND_API_KEY`. No credit card or production account required.

## Typical flow

1. **Bootstrap a sandbox guardrail** for the paid operation with `paybond_bootstrap_sandbox_guardrail` (operation name, requested spend in cents, currency). This returns an `intent_id` and `capability_token`.
2. **Authorize the spend** with `paybond_authorize_agent_spend` immediately before the paid API call, vendor action, or checkout step runs. Do not call the paid tool before this succeeds.
3. **Run the guarded action** (your own tool/vendor call — Paybond does not execute it for you).
4. **Validate evidence shape** with `paybond_validate_completion_evidence` before submitting, when using a completion preset (for example `cost_and_completion` or `api_response_ok`).
5. **Submit signed completion evidence** with `paybond_submit_sandbox_guardrail_evidence` (sandbox). Paybond evaluates the proof and releases or refunds the hold.
6. Optionally call `paybond_get_budget_remaining` or `paybond_explain_policy` first for a read-only preflight of remaining budget and expected policy outcome.

For production spend (not sandbox), use `paybond_create_spend_intent`, `paybond_fund_intent`, and `paybond_submit_spend_evidence` with a live `PAYBOND_API_KEY` from Console.

## Rules

- Never pass a tenant ID or account identifier by hand — tenant scope always comes from the configured `PAYBOND_API_KEY`.
- Never call a paid tool, vendor action, or checkout step before `paybond_authorize_agent_spend` (or the sandbox equivalent) succeeds for that operation.
- Treat any mismatch between the requested operation/amount and what Paybond authorized as a hard stop, not a warning.
- Live-money tools (`paybond_fund_intent`, `paybond_confirm_settlement`) require an explicitly configured production key and tenant policy — do not assume they are available by default.

## Reference

- [MCP server guide](https://paybond.ai/docs/kit/mcp-server) — full tool catalog and environment variables
- [Coding-agent setup](https://paybond.ai/docs/kit/coding-agent-setup) — step-by-step sandbox walkthrough
- [Agent quickstart](https://paybond.ai/docs/kit/quickstart-agent)
- [Kit docs](https://paybond.ai/docs/kit)
