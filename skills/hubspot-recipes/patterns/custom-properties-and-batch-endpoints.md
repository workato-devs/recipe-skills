# Custom Properties and Batch Endpoints (HubSpot)

The native HubSpot connector has no action for creating or deleting a custom property, and its batch actions do not cover upsert, read-by-id, or archive. Use `__adhoc_http_action` on the `hubspot` provider for these. The request shapes below come from the HubSpot CRM API; confirm them against the current [HubSpot API reference](https://developers.hubspot.com/docs/api/crm/understanding-the-crm) before shipping, because HubSpot can change them.

All calls use the full URL `https://api.hubapi.com/...` as the adhoc `path`, with `request_type: "raw"` for JSON bodies and `response_type: "json"` when you read the response. See [adhoc-http-actions.md](../../workato-recipes/patterns/adhoc-http-actions.md) for the step structure and datapill rules.

---

## Check, Then Create a Property

1. Call the native **`list_properties`** for the object type.
2. Look for your property's internal `name` in the result.
3. Only when it is missing, create it.

Creating a property: `POST /crm/v3/properties/contacts`

```json
{
  "name": "workshop_rsvp",
  "label": "Workshop RSVP",
  "type": "string",
  "fieldType": "text",
  "groupName": "contactinformation"
}
```

- `name` is the internal name. It is lowercase with underscores and cannot be renamed later.
- Requires the schema write scope (`crm.schemas.contacts.write` for contacts). A permissions error here usually means the connection was authorized without the default scopes.
- Free HubSpot accounts limit the number of custom properties. If creation fails at a limit, the error message says so.

Deleting a property (cleanup): `DELETE /crm/v3/properties/contacts/{internal_name}`. Delete only a property your own recipe created.

---

## Batch Upsert Contacts

`POST /crm/v3/objects/contacts/batch/upsert`

```json
{
  "inputs": [
    {
      "id": "jordan.lee@example.com",
      "idProperty": "email",
      "properties": {
        "firstname": "Jordan",
        "lastname": "Lee",
        "workshop_rsvp": "yes"
      }
    }
  ]
}
```

- `idProperty: "email"` makes the call create the contact if the email is new and update it if not, so repeated runs do not create duplicates.
- Send many contacts per call. The API caps the number of inputs per request (100 at the time of writing). Split longer lists into chunks and loop.
- Use `example.com` addresses in sample data.

---

## Batch Read and Archive

Read records by id or by a unique property: `POST /crm/v3/objects/contacts/batch/read`

```json
{
  "idProperty": "email",
  "properties": ["email", "workshop_rsvp"],
  "inputs": [ { "id": "jordan.lee@example.com" } ]
}
```

The response lists the records found, each with its HubSpot `id`. Missing records are not an error, so compare counts when you need to know whether all were found.

Archive records: `POST /crm/v3/objects/contacts/batch/archive`

```json
{ "inputs": [ { "id": "12345" } ] }
```

Archive takes HubSpot record ids, not emails, so read first and then archive the ids you got back. The same two-step pattern is how a cleanup recipe removes only the records a seed recipe created.

---

## Search With a Custom Property Filter

`POST /crm/v3/objects/contacts/search`

```json
{
  "filterGroups": [
    {
      "filters": [
        { "propertyName": "workshop_rsvp", "operator": "EQ", "value": "yes" }
      ]
    }
  ],
  "properties": ["email", "firstname", "lastname"],
  "limit": 100
}
```

- Filters in one group are ANDed. Separate groups are ORed.
- Results are paged. When the response has a `paging.next.after` value, repeat the call with `"after"` set to it until it is absent.
- Ask only for the properties you need. Large responses cost time and, for agent skills, context (see [genie-skill.md](../../workato-recipes/triggers/genie-skill.md)).

---

## Return the Error Text

HubSpot error responses carry a JSON `message`. In a try/catch, return it in the failure result so the caller sees the real cause (missing scope, property limit, bad filter), not a generic failure. See [try-catch.md](../../workato-recipes/control-flow/try-catch.md).
