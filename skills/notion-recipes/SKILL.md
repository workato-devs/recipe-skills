---
name: notion-recipes
description: Notion integration recipes for Workato. Enables AI agents to generate valid recipe JSON for Notion pages and databases using the community-library Notion connector with adhoc HTTP, including provider-name discovery, exact-title matching and safe cleanup.
license: MIT
metadata:
  author: Workato
  version: "1.0.0"
---

# Notion Recipes Skill - Agent Instructions

> **DEPENDENCY: Load the `workato-recipes` base skill first if not already loaded.**
> This skill requires the base Workato knowledge for triggers, control flow, datapills, formulas, and recipe structure.

Notion is not a built-in Workato connector. It is a **community-library connector** that a workspace admin installs and releases. This skill covers what is different about it:

- The provider name is specific to the workspace.
- The recipe builder lists no operations for it.
- Recipes call the Notion API with `__adhoc_http_action`.

---

## CRITICAL: Pre-Generation Checklist

### ALWAYS:
1. **Confirm the connector is installed and released.** In Workato: Community Library, Custom Connectors, Notion, **Install**, then **Release**. Installing alone is not enough, and a push fails until it is done.
2. **Find the provider name** with `wk connectors list --json` (see [Provider Name](#provider-name)). Never copy a provider name from another workspace.
3. **Ask for the connection name.** It is the exact name of the Notion connection in Workato.
4. **Do not search the recipe builder for Notion actions.** It returns none. Hand-write the HTTP steps.
5. **Use exact title matching** whenever a recipe looks something up by name and then changes it.

---

## Table of Contents

1. [When to Use This Skill](#when-to-use-this-skill)
2. [Provider Name](#provider-name)
3. [Notion Config Requirements](#notion-config-requirements)
4. [Native Connector Guidance](#native-connector-guidance)
5. [Common Patterns](#common-patterns)
6. [Validation](#validation)
7. [References](#references)

---

## When to Use This Skill

Use this skill when a recipe, genie skill, or demo-data recipe needs to read or write Notion pages and databases.

**Prerequisites:**
- `workato-recipes` base skill loaded
- The Notion community connector installed and released in the workspace
- A Notion integration token (see [Authorizing the Connection](#authorizing-the-connection))

---

## Provider Name

A community connector's provider name looks like `notion_connector_<workspace id>_<connector id>`. Every workspace and region that installs the connector gets its own copy with its own ids, so a Notion recipe built in one region will not import into another until its provider string is rewritten.

Find the right value in the target workspace with `wk connectors list --json` (the entry whose `title` is `Notion`; its `name` is the provider), then replace the old string in every recipe and connection file. The base skill's [custom-connector-actions.md](../workato-recipes/patterns/custom-connector-actions.md) has the full procedure.

Because the provider is workspace-specific, `wk lint` cannot apply `lint-rules.json` to Notion steps. Expect `ACTION_NAME_UNVERIFIED` on each of them.

---

## Notion Config Requirements

```json
{
  "keyword": "application",
  "provider": "notion_connector_<number>_<number>",
  "skip_validation": false,
  "account_id": {
    "zip_name": "connections/notion.connection.json",
    "name": "Notion",
    "folder": "connections"
  }
}
```

Replace the provider with the workspace's real value. The same config entry serves adhoc HTTP steps.

### Authorizing the Connection

The connection takes a Notion **internal integration token**, so the user creates it in Notion, not in Workato.

1. Create an integration in Notion's developer portal and copy its token.
2. In Workato, open the connection, choose the internal integration (API key) option, paste the token, keep the default API version, and connect.
3. Share any existing page or database the recipe must read with the integration (the integration's **Content access** setting). Pages the integration creates itself need no sharing.

Create one token per sample or solution, named after the Workato connection, so its scope can be reviewed on its own.

---

## Native Connector Guidance

The recipe builder shows no Notion operations, so `lint-rules.json` lists only `__adhoc_http_action`. The connector's own code defines operations, but this skill has not validated them in recipe JSON. For anything beyond the patterns here, read the connector's code (it comes down with `wk pull`) and test a hand-written step before relying on it.

Use `__adhoc_http_action` with a **relative path** such as `v1/search`. The connector supplies the host, and the API version comes from the connection's setting. See [patterns/notion-api-via-adhoc-http.md](patterns/notion-api-via-adhoc-http.md) for the endpoints and their gotchas.

---

## Common Patterns

- **Exact-title match before changing anything.** Notion's search is fuzzy. Fetch the results, then compare the full title in the recipe. Never act on the first search hit.
- **Check before create.** Search for the database by its exact title and create it only when absent, so reruns do not duplicate.
- **Archive, do not hard-delete.** The API archives pages (`archived: true`), which moves them to the Notion trash. Archive only items your own recipe created.
- **Keep formulas simple.** Workato rejects block-style Ruby (such as `select { }`) in formulas. Use the allowed array methods from the base skill.
- **Return Notion's error text.** Notion error bodies carry a `message`. Pass it back so the caller sees whether the cause is a missing share, a bad id, or a bad property name.

---

## Validation

Run the base checklist first, then [validation-checklist.md](validation-checklist.md).

---

## Templates

- [templates/search-database.json](templates/search-database.json): Searches Notion for a database by title through adhoc HTTP. Compare the returned titles yourself. The provider string in this file belongs to the validation workspace and must be replaced.

Every template was pushed to a Workato workspace with `wk push` and run with **Test recipe**, and it succeeded. Replace `account_id.name` and `zip_name` in `config` with the connection in your own project. Templates are callable (function) recipes that return a fixed status, so keep them as starting points and replace the return with your own result.

---

## References

- [lint-rules.json](lint-rules.json): valid action and trigger names
- [patterns/notion-api-via-adhoc-http.md](patterns/notion-api-via-adhoc-http.md)
- [Notion API reference](https://developers.notion.com/reference/intro)
