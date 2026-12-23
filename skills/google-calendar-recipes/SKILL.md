---
name: google-calendar-recipes
description: Google Calendar integration recipes for Workato. Enables AI agents to generate valid recipe JSON for creating, searching and deleting events, checking availability, and calling the Calendar API with adhoc HTTP, including time-zone and primary-calendar handling.
license: MIT
metadata:
  author: Workato
  version: "1.0.0"
---

# Google Calendar Recipes Skill - Agent Instructions

> **DEPENDENCY: Load the `workato-recipes` base skill first if not already loaded.**
> This skill requires the base Workato knowledge for triggers, control flow, datapills, formulas, and recipe structure.

This skill provides Google Calendar knowledge for generating Workato recipes. It extends the **workato-recipes** base skill and covers the native Google Calendar connector (`provider: "google_calendar"`) and adhoc HTTP for Calendar API calls the native actions do not cover.

---

## CRITICAL: Pre-Generation Checklist

### ALWAYS:
1. **Ask for the connection name.** It is the exact name of the Google Calendar connection in Workato.
2. **Ask which calendar to use.** Default to `primary` (the connected user's own calendar), and never put an email address in a path.
3. **Ask for the time zone** as an IANA name, and use it when you build time windows.
4. **Mark demo events** with a title marker so they can be found and removed later.

---

## When to Use This Skill

Use this skill when building Workato recipes that create, read, update, search or delete calendar events, check availability, or react to calendar events.

**Prerequisites:** the `workato-recipes` base skill loaded and a Workato workspace with a Google Calendar connection authorized against a test or demo account.

---

## Google Calendar Config Requirements

The connection signs in with Google OAuth. The user approves the permissions in Google, then Workato tests the connection.

```json
{
  "keyword": "application",
  "provider": "google_calendar",
  "skip_validation": false,
  "account_id": {
    "zip_name": "connections/google_calendar.connection.json",
    "name": "Google Calendar",
    "folder": "connections"
  }
}
```

Adhoc HTTP steps use the same `google_calendar` config entry. Do not add a separate HTTP connector.

If the Google consent succeeds but the Workato connection fails its test, see "Connection Problems" in the pattern doc.

---

## Native Connector Guidance

See `lint-rules.json` for the authoritative list of valid action and trigger names.

### Choosing the Right Trigger
- **`new_event`** / **`updated_event`**: poll for new or changed events.
- **`event_start`** / **`event_end`**: fire around an event's start or end time. Use for reminders and follow-ups.

### Choosing the Right Action
- **`create_event`** for timed events, **`create_allday_event`** for all-day events.
- **`search_events`** to find events in a window or by text. Use it for lookups and for marker-based cleanup.
- **`get_availability`** to test whether a window is free.
- **`update_event`**, **`delete_event`** when you already have the event id.

For calls the native actions do not cover, or when you need the raw events list for a window, use `__adhoc_http_action` with a relative path such as `calendar/v3/calendars/primary/events`.

---

## Common Patterns

- **Primary calendar by default.** Use `primary`, not an email address.
- **Windows in the user's time zone.** Do not build a "day" from UTC.
- **Marker-based cleanup.** Search for the marker, then delete exactly those events.
- **Surface Google's error text** in failure results so the caller can see the cause.

See [patterns/calendar-windows-and-demo-events.md](patterns/calendar-windows-and-demo-events.md) for the details.

---

## Validation

Run the base checklist first, then [validation-checklist.md](validation-checklist.md).

---

## Templates

- [templates/search-events.json](templates/search-events.json): Searches the primary calendar for events containing a marker, the first step of a marker-based cleanup.

Every template was pushed to a Workato workspace with `wk push` and run with **Test recipe**, and it succeeded. Replace `account_id.name` and `zip_name` in `config` with the connection in your own project. Templates are callable (function) recipes that return a fixed status, so keep them as starting points and replace the return with your own result.

---

## References

- [lint-rules.json](lint-rules.json): valid action and trigger names
- [patterns/calendar-windows-and-demo-events.md](patterns/calendar-windows-and-demo-events.md)
- [Workato Google Calendar connector documentation](https://docs.workato.com/connectors/google-calendar.html)
- [Google Calendar API reference](https://developers.google.com/calendar/api/v3/reference)
