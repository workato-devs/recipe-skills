# Demo Data Recipes (Seed, Check, Remove)

Use this pattern when a recipe, genie, or MCP server needs sample data in a third-party system to be tried or tested. Ship three small callable recipes next to the solution so that anyone, human or agent, can create the data, inspect it, and clean it up without touching the vendor's UI.

## When to Use

- A sample or tutorial needs records that exist in a vendor account (contacts, tickets, pages, rows).
- A test must be repeatable: seed, test, remove, then seed again with the same result.
- An agent has to set up and clean up data on its own. Anything the API can do must not be left as a manual UI step.

Do NOT use this pattern against production accounts. State in the README that the recipes create and delete data and must only run in a demo or test account.

## The Three Recipes

| Recipe | Purpose | Writes? |
|---|---|---|
| `seed_<thing>_demo_data` | Creates the sample data. Safe to run twice. | Yes |
| `check_<thing>_demo_data` | Reports whether the data exists and its state. | No |
| `remove_<thing>_demo_data` | Deletes only what the seed created. | Yes |

All three are callable recipes (see [callable-recipe.md](../triggers/callable-recipe.md)). Keep them in a `demo-data/` folder, apart from the recipes the solution is made of, so a user can tell the two groups apart and can skip them.

## Rules

1. **Mark everything the seed creates.** Use a marker the remove recipe can match exactly: a title prefix such as `[demo]`, a custom property, or a fixed set of titles. The remove recipe must delete only records that carry the marker.
2. **Make seed idempotent.** Look for the marker first. If the data exists, return its state and create nothing, or update it in place. Running seed twice must not create duplicates.
3. **Match exactly, never by prefix or contains.** If remove looks up a container by name (a database, a folder, a project), match the full title. A loose match can delete a user's real data.
4. **Check never writes.** It returns counts and ids so a caller can decide what to do next.
5. **Return only what the next step needs.** Seed returns ids that later recipes or tests depend on (for example a database id) and a short count summary. Return no secrets and no full records. Keep the response small when the caller is an agent (see [genie-skill.md](../triggers/genie-skill.md)).
6. **Use obviously fictional data.** Invented names, invented companies, and `example.com` addresses. Never copy real customer data, and never use the author's own email address.
7. **Do not depend on UI steps.** If the vendor needs a setting turned on or a permission granted that the API cannot change, add a read-only probe recipe that tests for it and tells the user which setting is missing.
8. **Keep timestamps meaningful.** If the sample needs old or future dates, compute them relative to today in the seed so the data does not go stale.

## Return Shape

Use the same fields in every recipe so a caller can read them without a recipe-specific schema.

```json
{
  "status": "seeded",
  "created": 15,
  "already_present": 0,
  "ids": { "primary": "abc123" },
  "error": ""
}
```

- `status`: `seeded`, `present`, `absent`, `removed`, or `error`.
- On failure set `status` to `error` and put the vendor's own error text in `error` (see the try/catch pattern in [try-catch.md](../control-flow/try-catch.md)). A bare "failed" tells the caller nothing.

## Running the Recipes

As of `wk` 1.1.0 the CLI has no command that runs a recipe. An agent that has the `wk` MCP tools can run a callable recipe with `test_recipe` and read the result with `get_recipe_test_status`:

```json
{
  "recipe_id": 12345,
  "trigger_event": {
    "context": { "calling_job_id": "seed", "calling_recipe_id": "seed" },
    "parameters": { "example_input": "value" }
  }
}
```

Without those tools, run the recipe from the Workato UI with **Test recipe**.

Large test output is the caller's problem, not the recipe's: summarize it and do not paste job output, which can contain account data.

## Order of a Full Cycle

1. `seed` then `check` (expect data present).
2. Run the solution's own tests.
3. `remove` then `check` (expect nothing left).
4. `seed` again to prove the cycle repeats.

## Validation Checklist

- [ ] Three recipes exist, named `seed_*`, `check_*`, `remove_*`, and live in `demo-data/`
- [ ] All three are callable recipes with documented inputs
- [ ] Everything seeded carries a marker, and remove matches the marker exactly
- [ ] Seed run twice creates no duplicates
- [ ] Check performs no write actions
- [ ] Return fields follow the shape above, with the vendor's error text on failure
- [ ] All sample values are fictional, with `example.com` addresses
- [ ] README tells users to use a demo account and warns that seed and remove change data
