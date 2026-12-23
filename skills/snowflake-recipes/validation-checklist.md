# Snowflake Validation Checklist

> **Run the base checklist first:** See [workato-recipes/validation-checklist.md](../workato-recipes/validation-checklist.md) for base recipe validation.

The following checks are specific to Snowflake recipes.

---

## Config & Connection

- [ ] Config includes the `snowflake` provider with a connection reference
- [ ] Connection name matches the connection in the workspace

## Actions

- [ ] Action `name` matches a valid name in `lint-rules.json`
- [ ] `keyword` is `"action"` for all non-trigger steps

## Snowflake-Specific

- [ ] Agent-facing connections use a role that can only read
- [ ] Recipes that take agent SQL reject write and DDL statements before sending, and the role also blocks them
- [ ] Agent queries have a row limit and return a bounded response
- [ ] Demo-data recipes use a separate connection and role limited to the demo schema
- [ ] No private key, passphrase or password appears in a recipe or file in the repository
- [ ] Each SQL step runs one statement

## Naming

- [ ] Recipe name describes the operation clearly
