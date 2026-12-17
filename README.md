# Follow Along marketplace

`addons.json` lists the add-ons that [Follow Along](https://github.com/followalong/www.followalong.com) shows next to its built-in ones. The app reads it from the `main` branch, so a merge here reaches readers with no app release.

An add-on here is settings, never code. It names an engine that the app already has and gives its options.

| Field | What it is |
| --- | --- |
| `id` | Lowercase words joined by `-`. Never change it: installed add-ons refer to it. |
| `title`, `preview` | Plain text. |
| `description` | Simple HTML, which the app sanitizes. |
| `labels` | Extra filters for the Add-ons page. The app adds `Registry` and what the engine does. |
| `engine` | `summarize` or `stories` |
| `options` | What the engine needs. |

The app skips an add-on with a missing field, an unknown engine or an option out of range. If the file is not valid JSON, or `version` is not `1`, the app keeps the last good copy.

## `summarize`

Shows the sentences in an entry whose words come up most in the rest of it.

| Option | What it is |
| --- | --- |
| `sentences` | How many to show, from 1 to 5. |
| `lead` | How much to favour early sentences, from 0 to 1. |
| `stopWords` | Lowercase words to ignore, such as "the". For another language, copy the English add-on and change these. |

## `stories`

Groups entries from two or more sources that report the same story. For English headlines, it also shows the tone and marks loaded words.

| Option | What it is |
| --- | --- |
| `hours` | The longest time between the first and last entry in a story, from 1 to 168. |
| `similarity` | How alike every two entries in a story must be, from 0.2 to 1. Higher makes fewer, safer groups. |
| `sharedWords` | How many uncommon headline words every two entries in a story must share. A whole number from 2 to 5. |
| `loadedWords` | Lowercase words to mark in a headline, such as "slams". Only exact matches count, so list each form. |
| `stopWords` | Lowercase words to ignore when comparing entries. Keep these English: the app also uses them to tell if an entry is English when its feed does not say. |
