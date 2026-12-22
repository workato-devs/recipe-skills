# Notion API via Adhoc HTTP

All Notion calls go through `__adhoc_http_action` with the workspace's Notion provider (see [SKILL.md](../SKILL.md#provider-name)). Paths are relative, for example `v1/search`. Bodies are JSON, sent with `request_type: "raw"`, and responses are read with `response_type: "json"`. See [adhoc-http-actions.md](../../workato-recipes/patterns/adhoc-http-actions.md) for the step structure.

The endpoints below are the ones the Notion demo-data recipes in the sample gallery rely on. Confirm request shapes against the [Notion API reference](https://developers.notion.com/reference/intro), since Notion changes them across API versions.

| Goal | Verb and path |
|---|---|
| Find a page or database by title | `POST v1/search` |
| Create a page | `POST v1/pages` |
| Create a database | `POST v1/databases` |
| Read rows of a database | `POST v1/databases/{database_id}/query` |
| Archive a page | `PATCH v1/pages/{page_id}` with `{"archived": true}` |

---

## Search Is Fuzzy: Match the Title Yourself

`POST v1/search` with a `query` returns anything that resembles the text, not only exact matches. A recipe that takes the first result can pick the wrong item.

```json
{
  "query": "Help Center (demo)",
  "filter": { "property": "object", "value": "database" },
  "page_size": 20
}
```

After the call, compare the full title of each result to the title you want, and use only an exact match. If none match, treat the item as absent.

This matters most in cleanup recipes. A remove recipe that archives "whatever search found" can archive a user's real page.

---

## Check, Then Create

1. Search for the container by its exact title.
2. If found, return its id and create nothing.
3. If not found, create it.

This makes seed recipes safe to run twice.

---

## Creating Pages and Databases

A page needs a `parent`. In one trial workspace with an internal integration token, a recipe created a top-level page without a parent being supplied, so a seed recipe could create its own container instead of asking the user to make one. This behavior was observed in a single workspace and may depend on the integration type and API version, so test it and fall back to asking for a parent page that has been shared with the integration.

A database is created under a page with a `title`, and a `properties` object that defines its columns. Every database needs exactly one title property.

Rows are pages whose `parent` is the database. Their property values must match the property types defined on the database. A type mismatch returns a validation error with the offending property name in the message.

When seeding many rows, each row is one `POST v1/pages` call, so keep demo datasets small.

---

## Archiving

Notion's API archives rather than permanently deletes. `PATCH v1/pages/{page_id}` with `{"archived": true}` moves the page to Notion's trash. Whether and for how long it can be restored was not verified here. In the sample gallery, archiving the page that held a demo database made that database unreachable by the API afterward.

To remove demo data:
1. Find the container by exact title.
2. Archive that one page.
3. Confirm afterward that a search for the title finds nothing.

---

## Sharing

An internal integration can only read pages and databases that have been shared with it. If a call returns `object_not_found` for an id you know exists, the cause is usually that the item was not shared with the integration, not that the id is wrong. Say so in the error message you return.
