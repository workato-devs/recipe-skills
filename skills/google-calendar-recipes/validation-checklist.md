# Google Calendar Validation Checklist

> **Run the base checklist first:** See [workato-recipes/validation-checklist.md](../workato-recipes/validation-checklist.md) for base recipe validation.

The following checks are specific to Google Calendar recipes.

---

## Config & Connection

- [ ] Config includes the `google_calendar` provider with a connection reference
- [ ] Connection name matches the connection in the workspace

## Actions

- [ ] Action `name` matches a valid name in `lint-rules.json` or is `__adhoc_http_action`
- [ ] `keyword` is `"action"` for all non-trigger steps

## Google Calendar-Specific

- [ ] Calendar paths use `primary` or a parameterized calendar id that is actually used in the path, and never a hardcoded email address
- [ ] Time windows are built from an explicit time zone, not the UTC day
- [ ] Created events set `timeZone`
- [ ] Demo events carry a marker, and cleanup deletes only events that match it
- [ ] Multi-event creation reports how many succeeded when one fails
- [ ] Failure paths return Google's error text

## Naming

- [ ] Recipe name describes the operation clearly
