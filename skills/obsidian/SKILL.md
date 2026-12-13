---
name: obsidian
description: >
  Search and read Obsidian notes without changing them. Use for vault searches, note summaries,
  daily notes, headings, tags, properties and links. Use the desktop CLI when it can access the
  target vault, or read local Markdown directly on headless hosts and when the app is closed.
  For edit requests, return the target path and proposed text without writing to the vault.
---

# Obsidian vault access (read-only)

**Hard rule: this skill is read-only.** Never run `create`, `append`, `prepend`, `daily:append`,
`daily:prepend`, `property:set`, `property:remove`, `move`, `rename`, `delete`, `command`, `eval`,
`plugin:*`, `snippet:*`, `reload`, `restart`, `sync`, or `dev:*`. The user's vault is their
notebook, not agent scratch space. When asked to modify a note: read the target, print the exact
file path and the exact text you propose, and stop — they apply it, or they explicitly tell you to
make the edit outside this skill.

## 1. Choose the read path

Check `command -v obsidian` first. If the desktop CLI is missing, skip straight to **Local Markdown**. If present, confirm the running app can access the target vault:

```bash
obsidian vaults
obsidian vault info=path
```

For a named vault, pass `vault=<name>` to scope CLI commands. If the CLI cannot access the target, use **Local Markdown**. Do not install or launch Obsidian, or run the headless `ob sync` client, to answer a read request.

## 2. Find notes

```bash
obsidian search query=cryptography              # file list, one path per line
obsidian search query=cryptography total        # count only
obsidian search query=cryptography format=json  # JSON array of paths
obsidian search:context query=cryptography      # path:line: matching text (best for scanning)
obsidian search query="path:4_main-notes cryptography"   # limit by folder prefix
obsidian search query="tag:#moc" total          # real Obsidian tags
obsidian files folder=4_main-notes              # folder listing
obsidian files ext=md total
```

Rules that matter:
- `file=<name>` resolves like a wikilink (basename, no folder, no `.md`); `path=<value>` is exact
  (`folder/note.md`). Quote values with spaces: `path="4_main-notes/General Cryptography.md"`.
- Search is Obsidian's own engine: multiple words are AND'ed, `"quoted phrase"`, `-exclusion`,
  `tag:#x`, `path:folder`, `file:name`, and `/regex/` all work.
- Search matches whole words, so `cryptography` misses `cryptographic`. Also beware that a broad
  term like `crypto` matches **cryptocurrency** notes — check the hits before summarizing.

## 3. Read

```bash
obsidian read path="4_main-notes/General Cryptography.md"
obsidian read file="General Cryptography"
obsidian outline path="<path>" format=tree     # headings only, cheap context
obsidian wordcount path="<path>"
obsidian random:read
```

Read the note with its own path, not by iterating the whole vault. For a broad ask ("notes about
X"), do `search` → then read only the 1-3 most on-point notes, and say which others you skipped.

## 4. Navigation and metadata

```bash
obsidian backlinks path="<path>" counts        # who links here
obsidian links path="<path>" total             # outgoing links
obsidian tags counts                           # vault tags
obsidian tags path="<path>"                    # tags on one note
obsidian properties name=<prop>                # frontmatter inventory
obsidian property:read name=<prop> path="<path>"
obsidian aliases path="<path>"
obsidian recents total
obsidian orphans total ; obsidian deadends total
```

Note: a line like `Tags: [[technical_stuff]]` is a **wikilink**, not a real tag — `tags` and
`tag:#...` do not see it. Check both when the user talks about their tag system.

## 5. Read-only: no vault edits

This skill never writes. Do not run `create`, `append`, `prepend`, `daily:append`, `daily:prepend`,
`property:set`, `property:remove`, `move`, `rename`, `delete`, `command`, `eval`, `plugin:*`,
`snippet:*`, `reload`, `restart`, `sync`, or `dev:*`.

When the user asks to add, change, or delete something:

1. Find and read the target note with the read commands above.
2. Print the exact vault path and the exact proposed Markdown (or the exact command you would have
   run), as a code block.
3. Stop there. They paste it into Obsidian, or they explicitly ask you to edit outside this skill.

Never "just this once", never bulk, never a silent fix — a note the user did not ask to change is
data loss once it survives an undo window.

## 6. Gotchas (observed, not theoretical)

- **Exit code is unreliable.** `obsidian vault=nope search query=test` prints `Vault not found.`
  and still exits `0`. Judge success by the output text, never by `$?` alone.
- First run of a command can be slower than later ones; do not retry on a 1-2 s delay.
- Commands default to the **active file** when `file`/`path` is omitted — inside an agent session
  there may be no meaningful active file, so always pass `file=`/`path=` explicitly.
## 7. Local Markdown (no CLI or app unavailable)

Use the user-provided or project-configured vault path. If neither is set, check the current workspace and its immediate children for a `.obsidian/` directory; proceed only if the vault is unambiguous. A known vault can lack `.obsidian/` if settings are not synced. If no target is confirmed, ask for the local vault path rather than scanning outside the workspace.

Run from the confirmed vault root, or pass an absolute path to the search tool:

```bash
rg --files -g "*.md" -g "!.obsidian/**" -g "!.trash/**" .
rg -il -g "*.md" -g "!.obsidian/**" -g "!.trash/**" -- "<search term>" .
```

If `rg` is unavailable, use `grep -ril --include="*.md" --exclude-dir=.obsidian --exclude-dir=.trash -- "<search term>" .`. Search filenames as well as content, narrow to the requested folder when possible, and read only the most relevant notes. Do not follow symlinks outside the vault.

Report vault-relative paths. Read frontmatter and links from the Markdown; treat backlink matches as text candidates, not the app’s resolved graph. Disclose that the search used the local snapshot, not the Obsidian index or remote vault.

## Reference

`references/cli-cheatsheet.md` — full command surface with flags, grouped by task.
