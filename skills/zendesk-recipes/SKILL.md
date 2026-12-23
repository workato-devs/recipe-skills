---
name: zendesk-recipes
description: Zendesk integration recipes for Workato. Enables AI agents to generate valid recipe JSON for searching and updating tickets, users and organizations, working with Help Center articles and custom objects, and calling the Zendesk API with adhoc HTTP, including tag-based queues and demo data.
license: MIT
metadata:
  author: Workato
  version: "1.0.0"
---

# Zendesk Recipes Skill - Agent Instructions

> **DEPENDENCY: Load the `workato-recipes` base skill first if not already loaded.**
> This skill requires the base Workato knowledge for triggers, control flow, datapills, formulas, and recipe structure.

This skill provides Zendesk knowledge for generating Workato recipes. It extends the **workato-recipes** base skill and covers the native Zendesk connector (`provider: "zendesk"`) and adhoc HTTP for Zendesk API calls the native actions do not cover.

---

## CRITICAL: Pre-Generation Checklist

### ALWAYS:
1. **Ask for the connection name.** It is the exact name of the Zendesk connection in Workato.
2. **Ask which tags and statuses define the queue.** Do not use the assignee as queue state.
3. **Expect search to lag** a few minutes behind writes.
4. **Use a demo account.** Seed and remove recipes create and delete tickets, users and organizations.

---

## When to Use This Skill

Use this skill when building Workato recipes that read or change Zendesk tickets, users, organizations, articles or custom objects, or that react to ticket events.

**Prerequisites:** the `workato-recipes` base skill loaded and a Workato workspace with a Zendesk connection authorized against a test or demo account.

---

## Zendesk Config Requirements

The connection signs in with OAuth. The user approves access in Zendesk and Workato tests the connection.

```json
{
  "keyword": "application",
  "provider": "zendesk",
  "skip_validation": false,
  "account_id": {
    "zip_name": "connections/zendesk.connection.json",
    "name": "Zendesk",
    "folder": "connections"
  }
}
```

Adhoc HTTP steps use the same `zendesk` config entry. Do not add a separate HTTP connector.

Tickets created through the connection are assigned to the connected agent.

---

## Native Connector Guidance

See `lint-rules.json` for the authoritative list of valid action and trigger names.

### Choosing the Right Trigger
- **`new_ticket_webhook`** / **`updated_ticket_webhook`**: event-driven, no polling delay.
- **`new_ticket_polling`** / **`updated_ticket_polling`**: polling alternatives.
- **`new_updated_object_batch`**: batches of new or changed records.
- User, organization and deleted-object triggers cover those object types.

### Choosing the Right Action
- **`search_ticket`**, **`search_user`**, **`search_organization`**: find records. Results lag writes by a few minutes.
- **`get_ticket_by_id`**, **`get_user_by_id`**, **`get_organization_by_id`**: read one record by id.
- **`create_ticket`**, **`update_ticket`**, **`close_ticket`**, **`bulk_ticket_update`**: ticket writes.
- **`create_user`**, **`create_organization`**, **`add_organization_member`**: people and accounts.
- Article and custom-object actions cover Help Center content and custom records.

For endpoints the native actions do not cover (a search query string, tag replacement, deleting users or organizations), use `__adhoc_http_action` with a relative path such as `search.json`.

---

## Common Patterns

- **Tags, not assignee, for queue state.**
- **Wait and retry** when a search right after a write returns nothing.
- **Explicit write-back.** Say whether a flow changes tickets.
- **Marker-based seed and remove.**

See [patterns/ticket-queues-and-demo-data.md](patterns/ticket-queues-and-demo-data.md) for the details.

---

## Validation

Run the base checklist first, then [validation-checklist.md](validation-checklist.md).

---

## Templates

- [templates/search-tickets.json](templates/search-tickets.json): Searches tickets by tag, the building block of a tag-based queue.

Every template was pushed to a Workato workspace with `wk push` and run with **Test recipe**, and it succeeded. Replace `account_id.name` and `zip_name` in `config` with the connection in your own project. Templates are callable (function) recipes that return a fixed status, so keep them as starting points and replace the return with your own result.

---

## References

- [lint-rules.json](lint-rules.json): valid action and trigger names
- [patterns/ticket-queues-and-demo-data.md](patterns/ticket-queues-and-demo-data.md)
- [Workato Zendesk connector documentation](https://docs.workato.com/connectors/zendesk.html)
- [Zendesk Tickets API reference](https://developer.zendesk.com/api-reference/ticketing/tickets/tickets/)
