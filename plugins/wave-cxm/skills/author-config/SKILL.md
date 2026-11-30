---
name: author-config
description: Use when creating, updating or deleting Wave CXM configuration — rules, reward schemes, redemption options, coupon groups, contests and more — on the stage environment.
---

# Author Wave CXM Configuration

Build and adjust configuration by conversation instead of clicking through screens. Changes go through the same permission checks, validation, lifecycle and audit as a change made by hand in the admin panel.

Use the `wave-cxm-context` skill first, and its write guard in particular.

## Hard precondition: stage only

This skill operates on the **`wave-cxm-stage`** connector.

The production connector exposes no write tools at all. If asked to create, update or delete on production, say plainly that the write tools do not exist on the production connector, and offer to do it on stage. Do not frame this as a policy you are enforcing or a risk you are declining — it is what the surface is. There is nothing to override.

Because a tenant id does not identify an environment, confirm you are on stage from the **connector**, never from the tenant.

## Output header

Every step of an authoring session states where it is happening:

```
Environment: stage (wave-cxm-stage) · Tenant: Acme (64f0c2a1b3d4e5f6a7b8c9d0)
```

## Procedure

### 1. Confirm the tenant

`list_tenants` on the stage connector. Echo name and id, and say the word "stage" out loud in your confirmation. If more than one tenant is available, ask which — never infer.

### 2. Find the operation and learn the payload

Writes go through one generic executor, not per-entity tools. Find the operation, then read it, before drafting anything:

1. `list-api-reference` to find the operation for the entity and the change (create, update or delete). An operation the MCP policy refuses is shown as not callable. Say so and stop; do not look for a way around it.
2. `get-api-operation` for that operation. It returns its permission and its payload: field names, types, required flags, enums and descriptions.

- Never guess a payload. Read `get-api-operation` first.
- Never adapt a payload from a different operation or entity type — the shapes differ in ways that validate but behave wrongly.
- Read what is callable from `list-api-reference` rather than assuming it.
- Check the permission `get-api-operation` names against the caller's permissions from `list_tenants`, and report a gap instead of attempting the call.

For an update, read the entity first with `get-entity` so you know what you are changing from.

### 3. Draft and echo for approval

Present the intended change and **wait for explicit human approval before writing**. The echo names:

- the connector and the environment
- the tenant name and id
- the entity type and the operation
- for a create, every field being set
- for an update, only the fields changing, each as `before → after`
- for a delete, what will be removed and what depends on it — run `get-associations` first and say what else references it

Show the payload as JSON. A reader who cannot see the payload cannot approve it meaningfully.

### 4. Write

- **Create** — `call-api-write` with `POST` and a full payload.
- **Update** — `call-api-write` with `PATCH` and a partial patch carrying **only the fields that change**. Sending unchanged fields risks overwriting concurrent edits. Prefer `PATCH`; `PUT` is refused wherever a `PATCH` exists for the same resource.
- **Delete** — `call-api-delete` with `confirm: true`, and only after explicit human confirmation. It fails closed without the flag; that is the design, not a bug to work around.

One entity at a time. If a task needs several changes, do them in sequence with an echo before each, rather than batching them past the reader.

### 5. Read back and link

`get-entity` on what you just wrote, and `get_url` for the link — with the tenant printed beside it, since the link resolves against whichever tenant the reader is switched into.

Read-back is not ceremony. It confirms what the gateway actually stored, which is not always what you sent: defaults get applied, rates resolve to amounts, and a new record starts in a lifecycle state you did not specify. Report what came back, and flag any difference from what you sent.

Note the lifecycle state explicitly. Most configuration is created **inactive** and does nothing until activated — a rule, a contest, a referral program all start that way. Say whether the thing you just built is live, and say how to activate it if not.

### 6. Offer verification

Offer to run `verify-config` on what was built. Authoring confirms the record saved; verification confirms it will behave as intended. They are different questions, and the second is the one that matters before anything reaches customers.

## What this skill does not do

- It adds **no second safety layer**. Writes ride the caller's bearer token, so the gateway enforces permissions, validation, lifecycle and audit exactly as it does for the admin panel. This skill's job is to make the change legible before it happens, not to re-implement those checks or imply it has.
- It does not touch users, roles, credentials, connections, authentication, tenant administration, four-eyes approvals or exports. `McpOperationPolicy` refuses those operations, and `list-api-reference` shows them as not callable. Writes are limited by that policy and by the caller's own permissions.
- It does not write on production.
