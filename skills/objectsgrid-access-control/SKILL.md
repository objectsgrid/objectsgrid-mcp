---
name: objectsgrid-access-control
description: Write and safely change an ObjectsGrid ABAC access policy in Rego, with tags on accounts and objects, allow and deny rules at both stages, retag, hidden fields, and administrators; check every change with check_access and a draft before it goes live. Use when deciding who may read or change which objects or fields, when someone is refused or sees too much, or before replacing the policy.
---

# Access control on ObjectsGrid

Every request to an Organization Account is decided by its **ABAC policy**, a Rego module in `package abac`, on the
**tags** of the account making it and of the objects it touches. Administrators are never decided by it: they may do
everything. A new account's policy gives everyone else **no access** (`default allow := false`).

The rule of this skill: **never replace the policy without checking it first.** `check_access` with the draft answers
what it would decide, and nothing changes until the policy is written.

## 1. Tags

Accounts (UserAccount, ServiceAccount) and objects carry tags, name and value pairs:

```json
"tags": [{"name": "department", "val": "marketing"}, {"name": "role", "val": "buyer"}]
```

- A name may repeat (`role: buyer`, `role: approver`): read a name as a set of values. Values compare exactly, case
  included. Names: lowercase letters, digits and `-`, parts separated by `.`.
- `security.*` tags are the platform's. `security.role` = `organization-account-administrator` makes an
  administrator; only administrators add or remove `security.*` tags. Never write a rule that relies on a
  `security.*` tag being missing to keep someone out: grant with your own tags instead.
- Every account has `organization_account_id`, set by the platform.

Design the tags before the rules: one name per dimension that decides access (`department`, `role`, `region`,
`customer`), the same names on accounts and on the objects they should reach.

## 2. How a request is decided

Twice, with the same policy:

1. **Operation stage**: may this subject do this action on this type at all? `input.object` is `null`.
2. **Object stage**: once per object read or written, with `input.object` the stored object. A `create` is decided at
   the operation stage, on `input.newObject`.

Allowed when an `allow` rule holds and no `deny` rule holds, at both stages. A list leaves out the objects refused.

The input: `input.subject` (`id`, `objectType`, `tags`), `input.action` (`create`, `retrieve`, `list`, `update`,
`patch`, `delete`, `retag`), `input.objectType` (the catalog name, such as `Product`), `input.object`,
`input.newObject` and `input.changedFields` (for create, update and patch).

**The most common mistake:** a rule that reads `input.object` can't hold at the operation stage, so everything is
refused before any object is looked at. Give it a companion rule for `input.object == null`:

```rego
package abac

import rego.v1

default allow := false

has_tag(x, name, val) if {
    some t in x.tags
    t.name == name
    t.val == val
}

# operation stage: marketing may work on brands at all
allow if {
    input.action in {"retrieve", "list", "update", "patch"}
    input.objectType == "Brand"
    input.object == null
    has_tag(input.subject, "department", "marketing")
}

# object stage: only on their department's brands
allow if {
    input.action in {"retrieve", "list", "update", "patch"}
    input.objectType == "Brand"
    has_tag(input.subject, "department", "marketing")
    has_tag(input.object, "department", "marketing")
}
```

## 3. Patterns

- **Public catalog**: `allow if { input.action in {"retrieve", "list"}; input.objectType in {"Product", "Offer"} }`.
  It needs no companion: it doesn't read `input.object`. The account's anonymous key (`role: anonymous`) is a subject
  too; restrict with `has_tag(input.subject, "role", "anonymous")` when only visitors should get it.
- **Owners**: `input.object.meta.createdBy == input.subject.id` at the object stage, with the companion rule.
- **A guard on one field**: `deny` overrides every `allow`, so write it once:
  `deny if { input.objectType == "Brand"; "name" in input.changedFields; not has_tag(input.subject, "role", "brand-manager") }`.
- **Changing tags** is its own action: an update or patch that changes `tags` is also decided as `retag`, so
  allowing `update` doesn't allow moving an object between departments. Allow `retag` only toward tags the subject
  holds: `every t in input.newObject.tags { has_tag(input.subject, t.name, t.val) }`.
- **Hiding fields**: `redact contains "cost" if { input.objectType == "Brand"; not has_tag(input.subject, "role", "buyer") }`.
  Paths reach nested fields and lists (`brand.url`, `offers.price`). `visible contains "<field>"`, once any exists,
  shows only the fields named. Hidden fields are left out of REST, GraphQL (`null`) and webhooks, listed in
  `meta.redactedFields`, and can't be set, filtered or sorted on by that subject.

## 4. Change the policy safely

1. **Read the live policy** (administrator): `get_object` with type `ABACPolicy` and id
   `abac-policy--<organization account id>` (`get_account` gives the id). Keep its text: putting it back is the
   rollback. Note `meta.objectVersion`.
2. **Write the draft** as the whole module: start from the live text, add or change rules.
3. **Check the draft** with `check_access`, passing it as `policy`, for the requests that matter, both those that
   must be allowed and those that must not:

   ```json
   {"action": "update", "type": "Brand", "object_id": "<id>", "changes": {"name": "New name"},
    "subject": {"tags": [{"name": "department", "val": "marketing"}]}, "policy": "<the draft>"}
   ```

   The answer gives `allowed`, each stage with the rules that held (their line and first line of text), and
   `redactedFields`. A draft that doesn't compile is refused with `VALIDATION_FAILED` and says where. Check a real
   account with `"subject": "<account id>"`, or yourself with no `subject`.
4. **Show the user the outcome**, refusals included, before writing it.
5. **Replace the policy** with `run_graphql`, bound to the version read in step 1 so a change made meanwhile isn't
   overwritten (the object tools don't write policies):

   ```json
   {"query": "mutation($id: ID!, $policy: String!, $v: String) { updateABACPolicy(input: {id: $id, policy: $policy}, expectedVersion: $v) { id meta { objectVersion } } }",
    "variables": {"id": "abac-policy--<organization account id>", "policy": "<the draft>", "v": "<objectVersion>"}}
   ```

   The policy's tags are kept. A policy that doesn't compile is refused and the old one stays; a stale version is
   refused: read the policy again and redo the check.
6. **Check again under the live policy** (`check_access` without `policy`): `policyVersion` is now the new version.

Only administrators check others or drafts, and replace the policy. Anyone may check their own access under the live
policy, which is how to answer "why can't I see this?": `check_access` for the request, and read which stage refused
it.

## 5. What a check doesn't cover

`check_access` answers the policy's decision only. The real request can still be refused for the platform's own
rules (`security.*` tags, the administrator role and the policy itself are administrators' alone), for its data
(validation), or for a version that changed meanwhile. The access log (`search_logs`, administrators) shows for each
real request what was granted or denied and the policy version that decided.

Docs: https://objectsgrid.com/docs/guides/access-control/
