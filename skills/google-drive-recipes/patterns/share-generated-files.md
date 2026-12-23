# Share a Generated File as a Link (Google Drive)

Use this pattern when a recipe produces a file (an audio clip, a report, an export) and the caller should get a link to it instead of the file contents.

## Why a Link

Returning file contents, especially base64, puts a large payload into the caller's context. Upload the file, share it, and return the link plus a short text summary. See the base skill's [genie-skill.md](../../workato-recipes/triggers/genie-skill.md) for response size guidance.

## Steps

1. **Upload** the file with the upload action. Pass the target folder as an input or a setting, never as a hardcoded id (see below).
2. **Share** it by adding a permission. A link anyone can open uses permission type `anyone` with role `reader`. A narrower share names a user or a domain.
3. **Return** the link and a plain-text fallback. Read the link field from the upload action's output schema rather than guessing its path.

## Public Links

`anyone` with the link means anyone who has the link can open the file, with no sign-in. That is convenient for a demo and wrong for private content.

- State in the README that generated files are shared by link.
- Prefer a user or domain share when the audience is known.
- Use a demo account, and put generated files in a dedicated folder that is easy to review and delete.

## Folder and File Ids Belong to One Account

A folder id from one Drive does not exist in another. A recipe copied between accounts that still contains the author's folder id fails, or worse, writes to someone else's space. Take the folder as an input or as a documented setting, and check the recipe for hardcoded ids before publishing.

## Finding Files

Searching by name matches more than one file when names repeat. When a recipe will change or delete what it finds, match the exact name inside a known folder, and act only on files the recipe created.

## Cleanup

Delete generated files by id, or search a dedicated folder for files with the expected name pattern and delete exactly those. Deleting is permanent from the recipe's point of view, so confirm the target first.

## Failure Handling

Common failures are an unauthorized connection, an account that cannot create files, and a missing folder. Return Google's error text so the caller can tell which one it is. See [try-catch.md](../../workato-recipes/control-flow/try-catch.md).
