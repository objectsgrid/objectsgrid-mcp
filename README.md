# ObjectsGrid MCP server

ObjectsGrid stores your app's business objects (products, offers, orders, carts, reservations, events, people,
messages and more), shaped after [Schema.org](https://schema.org/), behind one API in the EU or the US. Its MCP
server lets an AI agent find the object types, read and change your data, and administer your account, with your
access policy applied.

```
https://mcp.objectsgrid.com/mcp
```

The server is hosted: there is nothing to install or run. It speaks MCP over Streamable HTTP and adds no rights of
its own, since every tool call becomes ordinary API requests with your key, so your access policy, spending cap and
billing apply as to any caller.

Full guide: **[Connect an AI agent](https://objectsgrid.com/docs/guides/connect-an-ai-agent/)**.

## Connect

### claude.ai and ChatGPT

Add a custom connector with the URL above and **OAuth** as the sign-in. ObjectsGrid's sign-in page opens: sign in
with Google or Apple and choose your Organization Account, or create one there. The
[guide](https://objectsgrid.com/docs/guides/connect-an-ai-agent/#connect) has the steps for each.

### Claude Code

```bash
claude mcp add --transport http objectsgrid https://mcp.objectsgrid.com/mcp \
  --header "Authorization: Bearer <API key>"
```

### Cursor

In `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "objectsgrid": {
      "url": "https://mcp.objectsgrid.com/mcp",
      "headers": { "Authorization": "Bearer <API key>" }
    }
  }
}
```

### VS Code

In `.vscode/mcp.json`, asking for the key instead of storing it:

```json
{
  "inputs": [
    { "type": "promptString", "id": "objectsgrid-key", "description": "ObjectsGrid API key", "password": true }
  ],
  "servers": {
    "objectsgrid": {
      "type": "http",
      "url": "https://mcp.objectsgrid.com/mcp",
      "headers": { "Authorization": "Bearer ${input:objectsgrid-key}" }
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/objectsgrid/objectsgrid-mcp
```

It asks for your API key and keeps it in your system keychain; change it with
`gemini extensions config objectsgrid`.

### Any other client

Give it the URL and an API key as a bearer token. Give the agent the `user` key, or a service account's with a
narrower policy, rather than the admin key, and keep keys out of files you commit.

## No account yet?

Connect without a key. The server lists every tool, and four work without one: `list_types`, `describe_type`,
`lookup_reference_data` and `create_organization_account`. The agent can look through the object types and create
an Organization Account in the EU or the US, then use the API keys it gets back. The account's binding link goes to
the person who will own it: opening it and signing in with Google or Apple makes them its administrator. See
[Start without signing in](https://objectsgrid.com/docs/get-started/start-without-signing-in/).

## Tools

| Tool | Needs a key | What it does |
|---|---|---|
| `list_types` | no | Lists the object types; `search` finds one by its purpose |
| `describe_type` | no | A type's fields, rules and enumerations |
| `create_organization_account` | no | Creates an account in the EU or the US and returns its API keys |
| `lookup_reference_data` | no | Countries, subdivisions, languages, currencies, time zones, locales and units |
| `get_account` | yes | The account: region, spending cap, this month's usage, billing |
| `get_binding_link` | admin key | A new binding link for an unverified account |
| `get_object` | yes | One object by type and id, or an earlier version |
| `query_objects` | yes | Objects of one type, filtered, sorted and paged |
| `aggregate_objects` | yes | Counts, sums, averages, minimums and maximums by group |
| `create_objects` | yes | Creates 1 to 100 objects of one type, all or none |
| `update_object` | yes | Changes one object, if it is still at the version the agent read |
| `delete_object` | yes | Deletes one object, if it is still at the version the agent read |
| `checkout_cart` | yes | Turns a Cart into an Order |
| `find_free_slots` | yes | A provider's free appointment times |
| `get_json_ld` | yes | An object's Schema.org JSON-LD document |
| `evaluate_feature_flags` | yes | An application's feature flags for one user |
| `run_graphql` | yes | Any GraphQL query or mutation |
| `check_access` | yes | Whether a request would be allowed, without sending it: the policy's decision, the rules that held, the hidden fields; administrators also check others and draft policies |
| `get_usage` | yes | This month's billable requests and the spending cap |
| `search_logs` | yes | Access log entries, or the LogEvents your apps sent |
| `get_error_detail` | yes | What went wrong behind an error |

Resources: the object catalog (`objectsgrid://catalog`), each type's JSON Schema (`objectsgrid://schema/{type}`) and
the GraphQL schema (`objectsgrid://graphql/schema`).

## Regions

You don't choose a region when you connect: each key belongs to an account in the EU or the US, and your requests
are handled, and your data processed, in that region.

## Pricing

A tool call is billed as the API requests it makes: the first 50,000 requests a month are free, then $0.0001 per
request, never more than your spending cap. `list_types`, `describe_type` and `lookup_reference_data` are free. See
[Pricing](https://objectsgrid.com/pricing/).

## Skills

Skills teach an agent to build on ObjectsGrid well; the server gives it the tools. Each is a `SKILL.md` in
[`skills/`](skills):

| Skill | Teaches |
|---|---|
| [`objectsgrid-modeling`](skills/objectsgrid-modeling/SKILL.md) | Choosing Schema.org types for a business, references or embedded values, GenericObject, JSONObject or Enum |
| [`objectsgrid-commerce`](skills/objectsgrid-commerce/SKILL.md) | Products, offers, stock, carts, checkout, discount codes, payments, returns, return and shipping policies |
| [`objectsgrid-app-integration`](skills/objectsgrid-app-integration/SKILL.md) | Calling the API from app code: tokens and API keys, GraphQL and REST, concurrency, webhooks, errors, usage |
| [`objectsgrid-bookings`](skills/objectsgrid-bookings/SKILL.md) | Services, staff and working hours, free slots, appointments without double bookings, events, tickets, memberships, check-ins |
| [`objectsgrid-hospitality`](skills/objectsgrid-hospitality/SKILL.md) | Restaurant menus with diets and allergens, tables, hotel rooms and rentals, nightly prices, stays without double bookings |
| [`objectsgrid-messaging`](skills/objectsgrid-messaging/SKILL.md) | Conversations and messages, questions and answers, wishlists and curated lists |
| [`objectsgrid-access-control`](skills/objectsgrid-access-control/SKILL.md) | Tags on accounts and objects, ABAC policy rules at both stages, retag, hidden fields, and checking every policy change with `check_access` before it goes live |

In Claude Code, copy a skill's folder into `~/.claude/skills/` or your project's `.claude/skills/`.

## This repository

It holds the server's listing: `server.json` for the
[MCP Registry](https://registry.modelcontextprotocol.io) (`com.objectsgrid/mcp`) `gemini-extension.json` with
`GEMINI.md` for Gemini CLI, and the skills. The server itself is hosted by ObjectsGrid.

## Support

[support@objectsgrid.com](mailto:support@objectsgrid.com). Security reports:
[security.txt](https://objectsgrid.com/.well-known/security.txt).

## License

[MIT](LICENSE)
