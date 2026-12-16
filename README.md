# Follow Along marketplace

`addons.json` lists the add-ons that [Follow Along](https://github.com/followalong/www.followalong.com) shows next to its built-in ones. The app reads it from the `main` branch, so a merge here reaches readers with no app release.

An add-on here is settings, never code. It names an engine that the app already has and gives its options.

| Field | What it is |
| --- | --- |
| `id` | Lowercase words joined by `-`. Never change it: installed add-ons refer to it. |
| `title`, `preview` | Plain text. |
| `description` | Simple HTML, which the app sanitizes. |
| `labels` | Extra filters for the Add-ons page. The app adds `Registry` and what the engine does. |
| `engine` | `summarize` |
| `options` | What the engine needs. |

The app skips an add-on with a missing field, an unknown engine or an option out of range. If the file is not valid JSON, or `version` is not `1`, the app keeps the last good copy.

## `summarize`

Shows the sentences in an entry whose words come up most in the rest of it.

| Option | What it is |
| --- | --- |
| `sentences` | How many to show, from 1 to 5. |
| `lead` | How much to favour early sentences, from 0 to 1. |
| `stopWords` | Lowercase words to ignore, such as "the". For another language, copy the English add-on and change these. |
