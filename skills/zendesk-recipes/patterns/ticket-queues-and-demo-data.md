# Ticket Queues, Tags and Demo Data (Zendesk)

## Do Not Use the Assignee as Queue State

Zendesk assigns every ticket created through the API to the connected agent, and seeded tickets arrive open. A queue that means "unassigned" or "assigned to nobody" will therefore always look empty or always look full. Track queue state with tags instead. For example, a triage flow can mark handled tickets with a `triaged` tag and select tickets that are below `solved` and do not carry it.

## Search Has an Index Delay

Search results can lag behind writes by a few minutes. A queue read right after seeding or updating tickets may return nothing, or return stale tickets. When a test depends on fresh writes, wait and retry. Do not treat an empty result straight after a write as a failure of the recipe.

## Native Actions and Adhoc HTTP

- Use the native search and lookup actions for tickets, users and organizations.
- Use `__adhoc_http_action` with relative paths for what they do not cover. Examples of calls that go through it: `search.json` with a query string, creating tickets with tags, updating a ticket, and replacing a ticket's tags (`tickets/{id}/tags.json`).
- A tag update that must not erase existing tags needs care: read how the endpoint treats the list you send before relying on it.

## Writing Results Back

Make write-back an explicit step the caller asks for. A read-only triage run that writes nothing will return the same tickets on every run, because nothing was tagged. If the solution is read-only by default, say so in the README.

## Seeding Demo Data

- Give seeded tickets, users and organizations a recognizable marker (a `seed` tag, and fictional names with `example.com` addresses).
- Make the seed idempotent: look for existing seed tickets first, and return "skipped" when they exist.
- Remove by marker: find the tickets, users and organizations the seed created, and delete exactly those, tickets first.
- A new Zendesk account comes with a sample onboarding ticket. Decide whether your queue should ignore or delete it.

See the base skill's demo-data pattern for the seed, check and remove convention.

## Account Lifetime

Zendesk trial accounts expire. The sample gallery README for this scenario says its trial stops responding after about two weeks, so a demo account used for a solution may need to be replaced and its connection re-authorized. State this in the README of any solution that depends on a trial.

## Failure Handling

Return Zendesk's own error text on failure so the caller sees whether the cause is authorization, a bad id, or a validation error. See [try-catch.md](../../workato-recipes/control-flow/try-catch.md).
