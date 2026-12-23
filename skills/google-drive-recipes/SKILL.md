---
name: google-drive-recipes
description: Google Drive integration recipes for Workato. Enables AI agents to generate valid recipe JSON for uploading, searching, moving and deleting files and for managing sharing permissions, including returning a link instead of file contents.
license: MIT
metadata:
  author: Workato
  version: "1.0.0"
---

# Google Drive Recipes Skill - Agent Instructions

> **DEPENDENCY: Load the `workato-recipes` base skill first if not already loaded.**
> This skill requires the base Workato knowledge for triggers, control flow, datapills, formulas, and recipe structure.

This skill provides Google Drive knowledge for generating Workato recipes. It extends the **workato-recipes** base skill and covers the native Google Drive connector (`provider: "google_drive"`) and adhoc HTTP for Drive API calls the native actions do not cover.

---

## CRITICAL: Pre-Generation Checklist

### ALWAYS:
1. **Ask for the connection name.** It is the exact name of the Google Drive connection in Workato.
2. **Ask which folder files go in**, and take it as an input or setting, never a hardcoded id.
3. **Ask who may open generated files.** Do not default to a public link.
4. **Return a link, not file contents,** when a recipe's result goes to an agent.

---

## When to Use This Skill

Use this skill when building Workato recipes that upload, find, share, move or delete Drive files, or that react to new files.

**Prerequisites:** the `workato-recipes` base skill loaded and a Workato workspace with a Google Drive connection authorized against a test or demo account.

---

## Google Drive Config Requirements

The connection signs in with Google OAuth. The user approves the permissions in Google, then Workato tests the connection.

```json
{
  "keyword": "application",
  "provider": "google_drive",
  "skip_validation": false,
  "account_id": {
    "zip_name": "connections/google_drive.connection.json",
    "name": "Google Drive",
    "folder": "connections"
  }
}
```

Adhoc HTTP steps use the same `google_drive` config entry. Do not add a separate HTTP connector.

Use a demo account and a dedicated folder for generated files.

---

## Native Connector Guidance

See `lint-rules.json` for the authoritative list of valid action and trigger names.

### Choosing the Right Trigger
- **`new_file_or_folder`**: files or folders added to one folder. **`new_file_in_subfolder`**: the same across a folder hierarchy.
- **`new_csv_file_batch`**: CSV files, processed as rows in batches.
- **`new_activity`**: activity events such as edits and shares.

### Choosing the Right Action
- **`upload_file_stream`** to create a file, then **`add_permission`** to share it.
- **`search_file_or_folder`** to find files. Match exact names when you will change or delete the result.
- **`move_rename_file`**, **`copy_file`**, **`create_folder`**, **`delete_file`** for file management.
- **`download_file_contents`** and **`export_file`** to read file data or convert Google-native files.
- **`get_permission`**, **`list_permission`**, **`update_permission`**, **`remove_permission`** to inspect or change sharing.

---

## Common Patterns

- **Upload, share, return a link.** Do not return file contents to an agent.
- **Parameterize the folder id.** Ids belong to one account.
- **Say when links are public** and prefer narrower shares when the audience is known.
- **Match exact names** before deleting.

See [patterns/share-generated-files.md](patterns/share-generated-files.md) for the details.

---

## Validation

Run the base checklist first, then [validation-checklist.md](validation-checklist.md).

---

## Templates

- [templates/search-files.json](templates/search-files.json): Searches Drive files by a name fragment. The name filter matches part of a name.

Every template was pushed to a Workato workspace with `wk push` and run with **Test recipe**, and it succeeded. Replace `account_id.name` and `zip_name` in `config` with the connection in your own project. Templates are callable (function) recipes that return a fixed status, so keep them as starting points and replace the return with your own result.

---

## References

- [lint-rules.json](lint-rules.json): valid action and trigger names
- [patterns/share-generated-files.md](patterns/share-generated-files.md)
- [Workato Google Drive connector documentation](https://docs.workato.com/connectors/google-drive.html)
- [Google Drive sharing guide](https://developers.google.com/drive/api/guides/manage-sharing)
