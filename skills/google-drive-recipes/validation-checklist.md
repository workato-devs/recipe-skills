# Google Drive Validation Checklist

> **Run the base checklist first:** See [workato-recipes/validation-checklist.md](../workato-recipes/validation-checklist.md) for base recipe validation.

The following checks are specific to Google Drive recipes.

---

## Config & Connection

- [ ] Config includes the `google_drive` provider with a connection reference
- [ ] Connection name matches the connection in the workspace

## Actions

- [ ] Action `name` matches a valid name in `lint-rules.json` or is `__adhoc_http_action`
- [ ] `keyword` is `"action"` for all non-trigger steps

## Google Drive-Specific

- [ ] No hardcoded folder or file ids that belong to another account
- [ ] Public (`anyone`) shares are intentional and stated in the README
- [ ] Results returned to agents contain a link and a short summary, not file contents
- [ ] Deletes match exact names or ids that the recipe created
- [ ] The link field is read from the upload action's output schema
- [ ] Failure paths return Google's error text

## Naming

- [ ] Recipe name describes the operation clearly
