# Read-Only Agent Queries and Demo Data (Snowflake)

## Two Layers for Agent-Written SQL

When an agent supplies the SQL, assume it will eventually send something you did not expect. Use both layers:

1. **The role is the real control.** Give the connection a role that can only read: `USAGE` on the warehouse, database and schema, and `SELECT` on the tables (and on future tables). That role cannot write even if the SQL tries to.
2. **A recipe-level guard is a second check.** Before sending the SQL, reject statements that contain write or DDL keywords (`INSERT`, `UPDATE`, `DELETE`, `DROP`, `CREATE`, `ALTER`, `TRUNCATE`) and return a clear `forbidden_operation` error. Keyword checks catch mistakes. They are not a security boundary, so never rely on them without the role.

Limit result size as well: add a row limit to agent queries and return a bounded number of rows. See the base skill's [genie-skill.md](../../workato-recipes/triggers/genie-skill.md) for response size guidance.

## One Connection per Purpose

Use separate connections, and separate roles, for the agent tools and for demo-data recipes:

- **Tools connection:** the read-only role.
- **Demo-data connection:** a role that can create and drop tables only in the demo schema.

A seed or remove recipe then cannot touch anything outside the demo schema, and a tool cannot write at all.

## Schema Discovery

Let the agent look at the schema before writing SQL. Query `INFORMATION_SCHEMA` (tables and columns) in the connected database and schema, and return a compact description. This lowers the number of failed queries.

## Dedicated Warehouse and Cost

Use a dedicated small warehouse with a short auto-suspend (for example X-Small with `AUTO_SUSPEND = 60`) for samples and agents. It caps compute cost and keeps agents away from production warehouses. State the cost in the README.

## Key-Pair Authentication

Create the key pair locally, register the public key on the Snowflake user, and keep the private key out of source control (a git-ignored folder). Use one key pair per solution so a key can be rotated or revoked on its own. Name the Snowflake user after the solution.

## Choosing a SQL Action

- **`run_custom_sql`** runs arbitrary SQL and returns rows. Use it for schema discovery, agent queries and demo-data statements.
- **`run_custom_sql_async_v2`** is for queries that run long.
- Use the table actions (`search_rows`, `insert_row`, `update_rows`, `upsert_rows_batch`, `delete_rows`) when you know the table and columns and want Workato to build the SQL.

Run one statement per step. Demo-data seeds are usually several steps, each creating or filling one table.

## Demo Data

Create demo tables with a recognizable name (a prefix or a dedicated schema), use `CREATE OR REPLACE` or `IF NOT EXISTS` so the seed is repeatable, and have the remove recipe drop only those tables. See the base skill's demo-data pattern.
