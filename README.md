# Paybond Cursor plugin

Agents don't get paid until the work is proven.

[Paybond](https://paybond.ai) adds its MCP server to Cursor so agents authorize every AI purchase against budget and policy before it happens, then release or refund based on signed completion evidence. Your rails, your runtime, one portable receipt that verifies offline.

Use Paybond for paid tool calls, vendor API calls, and checkout steps where payment should depend on both permitted spend and delivered work. Provider-native controls remain the right fit for plain LLM token caps.

## What this plugin includes

- **MCP server** (`mcp.json`): a stdio entry that launches the public [`paybond-mcp-server`](https://paybond.ai/docs/kit/mcp-server) via `npx -y -p @paybond/kit paybond-mcp-server`, using a `PAYBOND_API_KEY` you configure through Cursor's plugin variables (no secrets committed to this repo).
- **Skill** (`skills/paybond-agent-spend-controls/`): high-level guidance for agents on the authorize → execute → evidence → proof-gated release flow, and when to reach for Paybond instead of provider-native token caps.

Nothing else — no rules, hooks, or commands are needed for this integration.

## Install

1. In Cursor, open **Plugins** and add **Paybond** (or install this repository directly from the marketplace listing).
2. When prompted, set the **Paybond API key** variable (`PAYBOND_API_KEY`). Get a free sandbox key in about a minute:

   ```bash
   npx -p @paybond/kit paybond login
   ```

   This opens a browser device-approval step and prints a sandbox key (`paybond_sk_sandbox_...`) — no account, credit card, or production setup required. Paste that value into the Cursor plugin configuration; Cursor stores it for you, not this repo.
3. Ask the agent to add spend controls to a paid tool, or try the tools directly — Cursor will suggest the `paybond_*` tools once the server is running.

No account is needed to explore Paybond Kit itself first if you'd rather try the local offline loop before wiring up MCP:

```bash
npm install @paybond/kit
npx -p @paybond/kit paybond dev loop --offline
npx -p @paybond/kit paybond dev trace
```

## Required configuration

| Variable | Required | Description |
| --- | --- | --- |
| `PAYBOND_API_KEY` | Yes | Sandbox (`paybond_sk_sandbox_...`) or production (`paybond_sk_live_...`) service-account API key. Sandbox keys come from `paybond login`; production keys are created in [Console](https://console.paybond.ai). |

The MCP session is bound to exactly one tenant, derived from this key. Never pass a tenant ID by hand.

## Tool surface

The server exposes read-only discovery/compliance tools (for example `paybond_get_principal`, `paybond_list_intents`, `paybond_get_budget_remaining`) and spend/mutation tools (for example `paybond_authorize_agent_spend`, `paybond_bootstrap_sandbox_guardrail`, `paybond_submit_sandbox_guardrail_evidence`). Live-money tools such as `paybond_fund_intent` and `paybond_confirm_settlement` stay blocked unless explicitly allowlisted for your tenant. See the [MCP server guide](https://paybond.ai/docs/kit/mcp-server) for the full catalog and tool-policy flags.

## Links

- [Paybond](https://paybond.ai) · [Docs](https://paybond.ai/docs) · [Kit docs](https://paybond.ai/docs/kit)
- [Plugin source](https://github.com/nonameuserd/paybond-cursor-plugin)
- [MCP server guide](https://paybond.ai/docs/kit/mcp-server)
- [Coding-agent setup](https://paybond.ai/docs/kit/coding-agent-setup)
- [`@paybond/kit` on npm](https://www.npmjs.com/package/@paybond/kit) · [`paybond-kit` on PyPI](https://pypi.org/project/paybond-kit/)
- [Free sandbox signup](https://paybond.ai/signup)

## License

MIT — see [LICENSE](./LICENSE).
