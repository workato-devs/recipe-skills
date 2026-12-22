# Notion Validation Checklist

> **Run the base checklist first:** See [workato-recipes/validation-checklist.md](../workato-recipes/validation-checklist.md) for base recipe validation.

The following checks are specific to Notion recipes built on the community-library connector.

---

## Config & Connection

- [ ] Config uses the workspace's own `notion_connector_<number>_<number>` provider, copied from a recipe or connection in that workspace
- [ ] Connection name matches the connection in the workspace
- [ ] The connector is installed **and released** in the workspace

## Actions

- [ ] Every Notion step is `__adhoc_http_action` (see `lint-rules.json`), with the same provider as the config entry
- [ ] Paths are relative (for example `v1/search`), with no host
- [ ] JSON bodies use `request_type: "raw"`, and JSON responses use `response_type: "json"`

## Notion-Specific

- [ ] Lookups by name compare the full title and do not take the first search result
- [ ] Cleanup steps act only on items the recipe created, found by exact title
- [ ] Deletion is done by archiving (`archived: true`), not by assuming a hard delete
- [ ] Property values in create calls match the property types defined on the database
- [ ] Failure paths return Notion's error `message`, and mention sharing when the error is `object_not_found`
- [ ] Formulas use no block methods such as `select { }`

## Naming

- [ ] Recipe name describes the operation clearly
