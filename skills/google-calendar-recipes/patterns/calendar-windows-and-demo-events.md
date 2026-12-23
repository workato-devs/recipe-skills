# Calendar Windows, Time Zones and Demo Events (Google Calendar)

## Use `primary`, Never an Email Address

The API path `calendar/v3/calendars/primary/events` addresses the connected user's own calendar. Use `primary` instead of an email address in a path or default, so a recipe works for whoever authorizes it and carries no personal address. Parameterize the calendar id when a recipe must write to a shared calendar, and make sure the input is actually used in the path.

## Build Day Windows in the User's Time Zone

A recipe that lists "today's events" must turn a date into `timeMin` and `timeMax`. Using the UTC day around the date misses events near midnight for users in other time zones, because their local day does not match the UTC day.

- Accept an IANA time zone input (for example `America/New_York`) and compute the window from it.
- Send RFC 3339 timestamps with an offset, and set `timeZone` on events you create.
- Pass the same time zone to every tool in one flow. Otherwise events land on the wrong hour.

## Check Availability Before Creating

Use the availability action, or search events for the window, before creating events. Treat the result as a snapshot: another event can be added before yours is created.

## Creating Several Events

Creating several events is one call per event. If one fails, the events created before it stay on the calendar. Return the count created and the first error, and tell the caller to check the calendar after a failure.

## Marker-Based Cleanup

Demo or test events should carry a marker in the title or description, for example `[demo]`. A cleanup recipe then does two steps:

1. Search events for the marker, over a bounded date range.
2. Delete exactly the events returned.

The search covers only the calendar you query. Say in the README which calendar the cleanup touches. See the base skill's demo-data pattern for the seed, check and remove convention.

## Connection Problems

A Google sign-in can succeed while the Workato connection still fails its test. If that happens, check that Google Calendar is available to the account that authorized it: a Google Workspace administrator can switch the Calendar service off, and the API must be enabled for the project behind a custom OAuth app. Reauthorize after changing either.
