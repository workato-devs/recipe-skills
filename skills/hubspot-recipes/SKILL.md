---
name: hubspot-recipes
description: HubSpot integration recipes for Workato. Enables AI agents to generate valid recipe JSON for HubSpot CRM operations including searching, creating and updating records, custom properties, lists, associations and batch endpoints, with adhoc HTTP for API calls the native connector does not cover.
license: MIT
metadata:
  author: Workato
  version: "1.0.0"
---

# HubSpot Recipes Skill - Agent Instructions

> **DEPENDENCY: Load the `workato-recipes` base skill first if not already loaded.**
> This skill requires the base Workato knowledge for triggers, control flow, datapills, formulas, and recipe structure.

This skill provides HubSpot-specific knowledge for generating Workato recipes. It extends the **workato-recipes** base skill and covers:

- **Native HubSpot connector** (`provider: "hubspot"`) for common CRM operations
- **Adhoc HTTP** (`__adhoc_http_action` on the same `hubspot` provider) for HubSpot API endpoints the native actions do not expose, such as creating custom properties and the batch upsert, read and archive endpoints

---

## CRITICAL: Pre-Generation Checklist

### For EXISTING projects:
1. **Read existing HubSpot `.recipe.json` files** to learn the local conventions
2. **Check the config section** for the HubSpot connection name already in use

### For GREENFIELD projects:
1. **Use descriptive UUIDs**, for example `search-contacts-001`
2. **Check `lint-rules.json`** before choosing a native action

### ALWAYS:
1. **Ask for the connection name.** It is the exact name of the HubSpot connection in Workato.
2. **Ask which HubSpot account it targets.** Recipes must run against a test or demo account while developing.
3. **Check the connection's scopes** before writing a recipe that creates properties or objects (see [HubSpot Config Requirements](#hubspot-config-requirements)).
4. **Use internal property names** (`firstname`, `workshop_rsvp`), not display labels, in every input and filter.

---

## Table of Contents

1. [When to Use This Skill](#when-to-use-this-skill)
2. [HubSpot Config Requirements](#hubspot-config-requirements)
3. [Native Connector Guidance](#native-connector-guidance)
4. [HubSpot Datapill Paths](#hubspot-datapill-paths)
5. [Adhoc HTTP for Extended API Coverage](#adhoc-http-for-extended-api-coverage)
6. [Common Patterns](#common-patterns)
7. [Validation](#validation)
8. [References](#references)

---

## When to Use This Skill

Use this skill when building Workato recipes that:
- Read, search, create, update, or archive HubSpot CRM records (contacts, companies, deals, tickets, custom objects)
- React to new or changed records, form submissions, or list membership
- Create or inspect custom properties
- Move many records at once through the batch endpoints
- Manage lists, associations, owners, pipelines, or marketing objects

**Prerequisites:**
- `workato-recipes` base skill loaded
- A Workato workspace with a HubSpot connection, authorized against a test or demo HubSpot account

---

## HubSpot Config Requirements

The connection uses OAuth 2.0, so there is no API key to create. The person who owns the account authorizes it in the Workato UI and approves the permissions.

```json
{
  "keyword": "application",
  "provider": "hubspot",
  "skip_validation": false,
  "account_id": {
    "zip_name": "connections/hubspot.connection.json",
    "name": "HubSpot",
    "folder": "connections"
  }
}
```

Adhoc HTTP steps use the same `hubspot` config entry. Do not add a separate HTTP connector.

**Scopes.** Keep the connector's default scopes. Creating a custom property needs `crm.schemas.contacts.write` (or the matching schema scope for another object), and that scope is part of the defaults. If a recipe that creates properties returns a permissions error, reconnect with the default scopes before debugging the recipe.

---

## Native Connector Guidance

See `lint-rules.json` for the authoritative list of valid action and trigger names.

### Choosing the Right Trigger
- **`new_object` / `new_or_updated_object`**: one record per job. Use for event-style flows.
- **`new_object_batch` / `new_or_updated_object_batch`**: a batch of records per job. Use when volume is high or the recipe summarizes many records.
- **`new_form_submission`**: use for lead capture from a HubSpot form.
- **`new_contact_in_list_v3`**: use when a list is the trigger condition.

### Choosing the Right Action

**Single records:**
- **`create_object`**, **`update_object`**, **`get_record`**, **`delete_record`**: use for one record when you know the object type and, for reads and updates, the record id.
- **`search_record`**: use to find records by property values. Filter on internal property names. For custom properties or complex filter groups, check that the filter works with a test run, and fall back to adhoc HTTP (below) if it does not.

**Many records:**
- **`create_object_batch`**, **`update_object_batch`**: use when the input is a list. Prefer these over a loop of single calls.
- **`bulk_import_crm`**: use for large imports that come from a file.

**Schema:**
- **`list_properties`**: use to test whether a property exists before creating or reading it. It is a read, so it is safe in check recipes.

**Relationships:**
- **`associate_records`** and the association actions link records to each other. Use `list_association_types` when you need the valid type ids.

Anything the native connector cannot do goes through `__adhoc_http_action`. See [patterns/custom-properties-and-batch-endpoints.md](patterns/custom-properties-and-batch-endpoints.md).

---

## HubSpot Datapill Paths

The native actions' output paths have not been audited for this skill. Do not guess them. Read each action's output schema (for example with the recipe builder's datapill listing) and use the exact path it returns. For adhoc HTTP responses, follow the base skill's [adhoc HTTP patterns](../workato-recipes/patterns/adhoc-http-actions.md).

---

## Adhoc HTTP for Extended API Coverage

The HubSpot API base is `https://api.hubapi.com`. Use the full URL as the `path`. Typical uses:

- Create or delete custom properties
- Batch upsert, read and archive of CRM records
- Search with a request body the native action does not accept

Details and request bodies are in [patterns/custom-properties-and-batch-endpoints.md](patterns/custom-properties-and-batch-endpoints.md).

---

## Common Patterns

- **Check before create.** Call `list_properties`, find the property by internal name, and create it only when it is missing. This makes a recipe safe to run twice.
- **Upsert by email.** For contacts, the batch upsert endpoint keyed on `email` avoids duplicates without a search step.
- **Remove only what you created.** When cleaning up demo data, read the records back by the marker you set, then archive exactly those ids. The base skill's demo-data pattern describes this seed, check and remove convention.
- **Surface HubSpot's error text.** HubSpot returns a JSON body with a `message`. Return it in the failure path so a caller can see why a call failed.

---

## Validation

Run the base checklist first, then [validation-checklist.md](validation-checklist.md).

---

## Templates

- [templates/list-properties.json](templates/list-properties.json): Lists the contact properties. Use it to check whether a custom property exists before creating it.

Every template was pushed to a Workato workspace with `wk push` and run with **Test recipe**, and it succeeded. Replace `account_id.name` and `zip_name` in `config` with the connection in your own project. Templates are callable (function) recipes that return a fixed status, so keep them as starting points and replace the return with your own result.

---

## References

- [lint-rules.json](lint-rules.json): valid action and trigger names
- [patterns/custom-properties-and-batch-endpoints.md](patterns/custom-properties-and-batch-endpoints.md)
- [Workato HubSpot connector documentation](https://docs.workato.com/connectors/hubspot.html)
- [HubSpot CRM API documentation](https://developers.hubspot.com/docs/api/crm/understanding-the-crm)
