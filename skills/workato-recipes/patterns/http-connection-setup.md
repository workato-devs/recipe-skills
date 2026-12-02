# HTTP (`rest`) Connection Setup and Provisioning

How to create and configure the **connection** behind the generic HTTP connector (`rest` provider, action `make_request_v2`), and how to provision connections from a script instead of the UI. Recipe JSON for the actions themselves is in [adhoc-http-actions.md](adhoc-http-actions.md).

A recipe only *references* a connection (`account_id` in the `config` section). Importing recipe JSON never sets credentials, so something has to create the connection and fill in its `input`. This page records what works, verified against a live workspace (EU data center, 2026-12-02).

---

## Connection `input` fields for the `rest` provider

These keys were captured from the request the Workato UI sends when a `rest` connection is saved (`account_data.input`) and then verified by creating connections through the public API and running a recipe against them.

| Key | Value | Notes |
|---|---|---|
| `base_url` | `"https://app.eu.workato.com/api/"` | The base URL. **This is the only key the HTTP connector reads.** `base_uri`, `url` and `url_prefix` are silently ignored (see below). Trailing `/` rules: [Path Rules](adhoc-http-actions.md#path-rules). |
| `auth_type` | `"headers"` | Header auth. Other auth types exist in the UI; capture the request for the one you need (see [Learning the field names](#learning-the-field-names-of-any-connector)). |
| `header_pair` | `[{"param": "Authorization", "value": "Bearer <token>"}]` | One object per header. Use this for bearer tokens and API keys. |
| `ssl_params` | `"false"` (default) / `"true"` | Switches on the TLS fields below. |
| `ssl_ca_cert`, `ssl_client_cert`, `ssl_client_key`, `ssl_client_intermediate_chain` | PEM text | Only with `ssl_params: "true"`. They must be valid PEM; otherwise the connection ends with `authorization_status: "exception"` and an error such as `SSL Client certificate invalid: PEM_read_bio_X509: no start line (Expecting: CERTIFICATE)`. |
| `verifyHost` | `"true"` | Booleans are sent as **strings** (`"true"` / `"false"`). |
| `trustAll` | `"false"` | |
| `allow_legacy_md5` | `"false"` | |
| `case_sensitive_headers` | `"false"` | |
| `azure_endpoint_version` | `"2.0"` | UI default, leave as is. |

Minimal working `input` for a bearer-token API:

```json
{
  "base_url": "https://app.eu.workato.com/api/",
  "auth_type": "headers",
  "header_pair": [
    { "param": "Authorization", "value": "Bearer <token>" }
  ]
}
```

This three-key `input` was enough for working connections (verified with recipe jobs); the TLS and legacy keys were not needed.

---

## Provisioning a connection through the API

```
POST https://app.eu.workato.com/api/connections
{
  "name": "Workato API (Test)",
  "provider": "rest",
  "folder_id": 123456,
  "input": { "base_url": "...", "auth_type": "headers", "header_pair": [ ... ] }
}
```

The response contains the new `id`. Use that id as `account_id` in the recipe's `config` entry (see [config-section.md](../fundamentals/config-section.md)). The API client's role needs the connection privileges; without them calls fail with `missing_privilege`.

```
PUT https://app.eu.workato.com/api/connections/<id>
{ "input": { ... } }
```

### Behavior that is easy to get wrong

| Behavior | Consequence |
|---|---|
| **Unknown `input` keys are accepted silently.** The API answers `200` and the connection shows `authorization_status: "success"` even when every credential key was ignored. | `success` does not prove the login works. Verify with a real request (for example a recipe job that calls the API) and look for an HTTP 401 or `URL must be absolute or a URL prefix must be defined` in the job. |
| **`PUT` replaces the whole `input`, it does not merge.** | Send the complete `input` (base URL, auth type, headers) on every update. Sending only the changed key drops the others and the next job fails with `URL must be absolute...`. |
| **Rapid successive writes return `429`.** | Space `PUT` calls a few seconds apart when updating several connections. |
| **`wk connections create` takes only `--name`, `--provider` and `--folder`; `wk connections update` only `--name`.** | They create an empty shell. Credentials and `base_url` must be set through the API call above or in the UI. |
| **`GET /connections` and `wk connections get` do not return `input`.** A package export of a connection contains only `name` and `provider`. | You cannot read the field names or values of an existing connection. Use the DevTools method below. |

---

## Learning the field names of any connector

The public API does not document the `input` keys of a connection and does not return them. The reliable way to find them is to look at what the UI sends:

1. Open (or create) the connection in the Workato UI.
2. Open the browser DevTools, **Network** tab, keep **Preserve log** on.
3. Fill in the fields you need and click **Connect** / **Save**.
4. Open the request to `.../connections/<id>` and copy the JSON body. The keys under `account_data.input` are the keys of the public API's `input`. The UI body also carries read-only data (`id`, `created_at`, `authorization_status`, `authorization_error`, counters), which the public API does not need.
5. Replace every secret with a placeholder before sharing or committing the body.
6. Fill **all** optional fields once in a throwaway connection to see the complete key set, then delete the connection.

The `authorization_status` and `authorization_error` fields in the same body are also the quickest way to see why a connection was rejected.

---

## Two HTTP connections in one recipe: `rest_secondary`

A recipe can use two different `rest` connections (for example the Workato API and the GitHub API) only if the second one uses the separate app **"HTTP (secondary)"**, provider `rest_secondary`.

Giving two connections the same `rest` provider with a config alias (for example `rest_1`) does not work: on import Workato silently strips the `input` of every action whose provider is `rest_1` (verified by exporting the imported recipe).

Config entries:

```json
[
  { "keyword": "application", "provider": "rest", "skip_validation": false, "account_id": 1111111 },
  { "keyword": "application", "name": "rest_secondary", "provider": "rest_secondary", "skip_validation": false, "account_id": 2222222 }
]
```

Actions on the second connection use `"provider": "rest_secondary"` with the same `"name": "make_request_v2"` and the same input structure. The connection itself is the app "HTTP (secondary)" and shows the same fields in the UI. (Creating a `rest_secondary` connection through the API with the `input` keys above was not tested.)

---

## Validation checklist

- [ ] The connection `input` uses `base_url` (not `base_uri`, `url` or `url_prefix`)
- [ ] `auth_type` and `header_pair` match what the UI sends for the same setup
- [ ] Updates send the complete `input`, not a single key
- [ ] A second `rest` connection in the same recipe uses provider `rest_secondary` (no aliases)
- [ ] The login was verified with a real request; `authorization_status: "success"` alone was not treated as proof
- [ ] No secrets in committed JSON or docs
