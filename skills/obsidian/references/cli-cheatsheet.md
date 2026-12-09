# `obsidian` CLI cheatsheet

Snapshot of `obsidian help` (CLI 1.15.1) grouped by task. Global option: `vault=<name>`.
Conventions: `file=<name>` resolves like a wikilink, `path=<path>` is exact, omitted `file`/`path`
defaults to the active file, quote values containing spaces, use `\n` / `\t` in `content=`.

## Discovery

| Command | Flags |
|---|---|
| `vaults` | `total`, `verbose` |
| `vault` | `info=name\|path\|files\|folders\|size` |
| `version` | — |
| `help` | — |
| `files` | `folder=`, `ext=`, `total` |
| `folders` | — |
| `folder` | `path=` (required) |
| `file` | `file=`, `path=` |

## Read

| Command | Flags |
|---|---|
| `read` | `file=`, `path=` |
| `outline` | `file=`, `path=`, `format=tree\|md\|json`, `total` |
| `wordcount` | `file=`, `path=` |
| `recents` | `total` |
| `random` / `random:read` | — |
| `daily` / `daily:read` / `daily:path` | — |

## Search

| Command | Flags |
|---|---|
| `search` | `query=` (required), `path=<folder>`, `limit=<n>`, `total`, `case`, `format=text\|json` |
| `search:context` | same as `search`, returns `path:line: text` |
| `search:open` | `query=` (opens the search view in the app) |

Query syntax is Obsidian's: multi-word AND, `"exact phrase"`, `-exclude`, `tag:#x`, `path:folder`,
`file:name`, `/regex/`, `line:(...)`, `section:(...)`.

## Links and structure

| Command | Flags |
|---|---|
| `backlinks` | `file=`, `path=`, `counts`, `total`, `format=json\|tsv\|csv` |
| `links` | `file=`, `path=`, `total` |
| `orphans` | `total` |
| `deadends` | `total` |
| `aliases` | `file=`, `path=`, `total`, `verbose`, `active` |

## Tags, properties, bases

| Command | Flags |
|---|---|
| `tags` | `file=`, `path=`, `total`, `counts`, `sort=count`, `format=json\|tsv\|csv` |
| `properties` | `file=`, `path=`, `name=`, `total`, `sort=count`, `counts`, `format=yaml\|json\|tsv`, `active` |
| `property:read` / `property:set` / `property:remove` | `name=` (required), `file=`, `path=`, `value=` for set |
| `bases` / `base:views` / `base:query` / `base:create` | see `obsidian help` |
| `bookmarks` / `bookmark` | see `obsidian help` |

## Write commands — FORBIDDEN in this skill

Listed only so the agent recognises them and refuses. This skill is read-only: it never runs these,
with no "confirm first" exception. Asked to change a note, return the proposed text for the user to
apply.

| Command | Flags |
|---|---|
| `create` | `path=`, `name=`, `content=`, `template=`, `overwrite`, `open`, `newtab` |
| `append` | `file=`, `path=`, `content=`, `heading=`, `inline` |
| `prepend` | `file=`, `path=`, `content=`, `heading=`, `inline` |
| `daily:append` / `daily:prepend` | `content=`, `heading=`, `inline` |
| `property:set` / `property:remove` | `name=`, `file=`, `path=`, `value=` |
| `move` / `rename` / `delete` | see `obsidian help` |

## History and sync

| Command | Flags |
|---|---|
| `history` / `history:list` / `history:read` / `history:restore` / `history:open` | file-scoped |
| `diff` | list or diff local/sync versions |
| `sync` / `sync:deleted` / `sync:history` | pause/resume and inspect sync state |

## App-level — FORBIDDEN in this skill

`open`, `daily`, `search:open`, `random`, `reload`, `restart`, `command`, `commands`, `hotkey`,
`hotkeys`, `plugin*`, `plugins*`, `snippet*`, `snippets*`, `devtools`, `eval`, `dev:errors`,
`dev:mobile`, `dev:screenshot`, `dev:startup`.

These change app state, run JavaScript, or capture the screen. Read-only means read-only.

## Behaviour notes

- Errors can print to stdout with exit code `0` (e.g. `Vault not found.`). Parse text.
- `tag:#x` sees real Obsidian tags only; `Tags: [[x]]` in a body is a wikilink, not a tag.
- Only registered vaults can be targeted with `vault=<name>`; check `obsidian vaults`.
