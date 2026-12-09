---
name: obsidian
description: >
  Read and search the user's Obsidian vault through the `obsidian` CLI instead of scanning Markdown
  files on disk. Strictly read-only: it never writes, edits, moves, or deletes a note. Use this
  skill whenever the user asks about their notes, vault, Obsidian, daily notes, weekly/MOC notes,
  tags, properties/frontmatter, backlinks, or outgoing links, or asks to find, summarize, quote, or
  look something up "in my notes". Trigger on phrases like: "get my obsidian notes about X",
  "search my vault", "what do my notes say about", "find my note on", "check my daily note",
  "which notes link to", "list my tags", "read note X". If the user asks to add or change a note,
  use this skill only to find and read the target, then hand the exact proposed text back for them
  to apply. Prefer this skill over plain grep/read of vault files even when you already know the
  vault path, because the CLI returns clean paths and respects Obsidian's own search semantics.
---

# Obsidian vault access (read-only)

Use the `obsidian` CLI for vault reads and searches. It is a native binary that talks to the
**running** Obsidian app, so every command needs Obsidian open.

**Hard rule: this skill is read-only.** Never run `create`, `append`, `prepend`, `daily:append`,
`daily:prepend`, `property:set`, `property:remove`, `move`, `rename`, `delete`, `command`, `eval`,
`plugin:*`, `snippet:*`, `reload`, `restart`, `sync`, or `dev:*`. The user's vault is their
notebook, not agent scratch space. When asked to modify a note: read the target, print the exact
file path and the exact text you propose, and stop — they apply it, or they explicitly tell you to
make the edit outside this skill.

Verified on this machine: CLI `1.15.1`, Obsidian `1.15.1`, one registered vault `first-vault`
at `/home/cekingx-msi/Documents/main-obsidian/first-vault` (336 files at time of writing).

## 1. Preflight (always first)

```bash
obsidian vaults            # app up? which vaults exist?
obsidian vault info=path   # absolute vault path
```

If this prints nothing useful or errors, Obsidian is closed → go to **Fallback** below.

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
- The vault's `.obsidian/` dir also exists one level up, but only `first-vault` is registered;
  `vault=<name>` targeting works for registered vaults only.

## 7. Fallback when the app is closed

The vault is plain Markdown, so degrade to file tools — but tell the user the CLI was unavailable:

```bash
cd ~/Documents/main-obsidian/first-vault
grep -ril --include="*.md" -e "<term>" . | grep -v "^./.obsidian"
```

Prefer the CLI whenever it answers: it respects Obsidian's search, links, and property model, and
returns canonical vault-relative paths. The fallback is still read-only — `grep`, `read`, nothing
that writes.

## Reference

`references/cli-cheatsheet.md` — full command surface with flags, grouped by task.
