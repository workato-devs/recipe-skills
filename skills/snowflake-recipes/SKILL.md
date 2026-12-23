---
name: snowflake-recipes
description: Snowflake integration recipes for Workato. Enables AI agents to generate valid recipe JSON for running SQL, selecting and writing rows, and reacting to row changes, with guidance for read-only agent access, separate roles and key-pair authentication.
license: MIT
metadata:
  author: Workato
  version: "1.0.0"
---

# Snowflake Recipes Skill - Agent Instructions

> **DEPENDENCY: Load the `workato-recipes` base skill first if not already loaded.**
> This skill requires the base Workato knowledge for triggers, control flow, datapills, formulas, and recipe structure.

This skill provides Snowflake knowledge for generating Workato recipes. It extends the **workato-recipes** base skill and covers the native Snowflake connector (`provider: "snowflake"`). Snowflake is a SQL connector: it has no adhoc HTTP action, so every operation uses a native action.

---

## CRITICAL: Pre-Generation Checklist

### ALWAYS:
1. **Ask for the connection name.** It is the exact name of the Snowflake connection in Workato.
2. **Ask which role the connection uses.** For agent tools it must be read-only.
3. **Ask for the database, schema and warehouse** and use them consistently.
4. **Never put a private key or password in a recipe or in the repository.**

---

## When to Use This Skill

Use this skill when building Workato recipes that run SQL against Snowflake, read or write rows, react to row changes, or expose a warehouse to an agent.

**Prerequisites:** the `workato-recipes` base skill loaded and a Snowflake account with a role, warehouse and user set up for the solution.

---

## Snowflake Config Requirements

The connection uses the Snowflake account identifier, a user, a warehouse, a database and a role. Key-pair authentication is the recommended way to sign in for unattended use.

```json
{
  "keyword": "application",
  "provider": "snowflake",
  "skip_validation": false,
  "account_id": {
    "zip_name": "connections/snowflake.connection.json",
    "name": "Snowflake",
    "folder": "connections"
  }
}
```

This connector has no `__adhoc_http_action`. Everything goes through its native actions (see `lint-rules.json`).

Create one Snowflake user and one key pair per solution, and keep the private key outside source control.

---

## Native Connector Guidance

See `lint-rules.json` for the authoritative list of valid action and trigger names.

### Choosing the Right Trigger
- **`new_row`** / **`updated_row`**: one row per job. **`new_rows_batch`** / **`updated_rows_batch`**: many rows per job.
- **`scheduled_select`**: run a query on a schedule and process the result.

### Choosing the Right Action
- **`run_custom_sql`**: arbitrary SQL, including schema discovery and agent queries. **`run_custom_sql_async_v2`** for long queries.
- **`search_rows`** / **`search_rows_sql`**: select rows from a table or with SQL.
- **`insert_row`**, **`update_rows`**, **`upsert_rows_batch`**, **`merge_action`**, **`delete_rows`**: row writes when the table and columns are known.
- **`bulk_load_s3`**, **`upload_to_internal_stage`**, **`export_csv_v2`**: file loading and export.

There is no `__adhoc_http_action` for this connector.

---

## Common Patterns

- **Role-based read-only access** for agent tools, plus a keyword guard as a second layer.
- **Separate connections** for tools and for demo data.
- **Schema discovery** through `INFORMATION_SCHEMA` before the agent writes SQL.
- **Bounded results**: add a row limit and return a small response.

See [patterns/read-only-agent-queries.md](patterns/read-only-agent-queries.md) for the details.

---

## Validation

Run the base checklist first, then [validation-checklist.md](validation-checklist.md).

---

## Templates

- [templates/run-custom-sql.json](templates/run-custom-sql.json): Runs one read-only SQL statement with `run_custom_sql`.

Every template was pushed to a Workato workspace with `wk push` and run with **Test recipe**, and it succeeded. Replace `account_id.name` and `zip_name` in `config` with the connection in your own project. Templates are callable (function) recipes that return a fixed status, so keep them as starting points and replace the return with your own result.

---

## References

- [lint-rules.json](lint-rules.json): valid action and trigger names
- [patterns/read-only-agent-queries.md](patterns/read-only-agent-queries.md)
- [Workato Snowflake connector documentation](https://docs.workato.com/connectors/snowflake.html)
- [Snowflake key-pair authentication](https://docs.snowflake.com/en/user-guide/key-pair-auth)
