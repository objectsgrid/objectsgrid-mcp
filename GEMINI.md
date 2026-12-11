# ObjectsGrid

The `objectsgrid` MCP server works with an ObjectsGrid Organization Account: a store of business objects (products,
offers, orders, carts, reservations, events, people, messages and more), shaped after Schema.org.

- Find the type for a task with `list_types` (`search` by purpose: "appointment" finds Reservation), then read its
  fields with `describe_type` before you create or query objects. Never guess field names.
- `query_objects` filters, sorts and pages one type; `aggregate_objects` counts and sums by group; `run_graphql` is
  for what the other tools don't cover.
- `update_object` and `delete_object` take the version you read: read the object first, and read it again if a write
  is refused because it changed.
- Personal fields are left out of lists: read them with `get_object`.
- Before changing the access policy, check the requests that matter with `check_access` and the draft: who must
  still get in, and who must not.
- Every error carries a `hint` with what to do next, and a `traceId` that `get_error_detail` explains.
- Tool calls are billed as the API requests they make, up to the account's spending cap. `list_types`,
  `describe_type` and `lookup_reference_data` are free.

Without an API key, only `list_types`, `describe_type`, `create_organization_account` and `lookup_reference_data`
work. If the user has no account, `create_organization_account` makes one and returns its API keys and a binding
link: give the binding link to the person who will own the account, and tell them to keep the keys safe. Set the key
with `gemini extensions config objectsgrid`.

Docs: https://objectsgrid.com/docs/guides/connect-an-ai-agent/
