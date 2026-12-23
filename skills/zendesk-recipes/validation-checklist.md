# Zendesk Validation Checklist

> **Run the base checklist first:** See [workato-recipes/validation-checklist.md](../workato-recipes/validation-checklist.md) for base recipe validation.

The following checks are specific to Zendesk recipes.

---

## Config & Connection

- [ ] Config includes the `zendesk` provider with a connection reference
- [ ] Connection name matches the connection in the workspace

## Actions

- [ ] Action `name` matches a valid name in `lint-rules.json` or is `__adhoc_http_action`
- [ ] `keyword` is `"action"` for all non-trigger steps

## Zendesk-Specific

- [ ] Queue state uses tags and statuses, not the assignee
- [ ] Flows that read right after writing tolerate search lag
- [ ] Tag updates are checked so they do not erase existing tags unintentionally
- [ ] Seeded records carry a marker, and remove deletes only marked records
- [ ] Write-back to tickets is explicit and documented
- [ ] Failure paths return Zendesk's error text

## Naming

- [ ] Recipe name describes the operation clearly
