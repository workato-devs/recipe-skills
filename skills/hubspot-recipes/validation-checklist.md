# HubSpot Validation Checklist

> **Run the base checklist first:** See [workato-recipes/validation-checklist.md](../workato-recipes/validation-checklist.md) for base recipe validation.

The following checks are specific to HubSpot connector recipes.

---

## Config & Connection

- [ ] Config includes the `hubspot` provider with a connection reference
- [ ] If using adhoc HTTP, the `hubspot` provider is still in config (not a separate HTTP connector)
- [ ] Connection name matches the connection in the workspace

## Actions

- [ ] Action `name` matches a valid name in `lint-rules.json` or is `__adhoc_http_action`
- [ ] `keyword` is `"action"` for all non-trigger steps

## HubSpot-Specific

- [ ] Property references use internal names (`firstname`), not display labels
- [ ] Recipes that create properties assume the connection has the schema write scope, and say so in the README
- [ ] Adhoc paths use the full `https://api.hubapi.com/...` URL
- [ ] Batch requests stay within the API's per-call input limit, splitting larger lists
- [ ] Create-property steps are guarded by a `list_properties` check so reruns do not fail
- [ ] Cleanup steps act only on records or properties the recipe created
- [ ] Failure paths return HubSpot's error `message`, not a generic text

## Datapill Paths

- [ ] Native action datapill paths were read from the action's output schema, not guessed
- [ ] Datapill paths for adhoc HTTP steps follow the base skill's adhoc rules

## Naming

- [ ] Recipe name describes the operation clearly
