# Deviations from `JRedeker/opencode-shell-strategy`

`shell_strategy.md` here is upstream's text restructured for per-session
instruction cost. Anything not listed on this page should match upstream word
for word: if a diff shows something else, it is a mistake, not an edit.

## Why this fork exists

The file is loaded by every session through `instructions[]` in `opencode.json`,
so its size is paid on every request rather than once. Measured on the live
prompt: **6,360 B -> 4,307 B (-2,053 B, ~-513 tokens, 32%)**.

## Removed entirely, no rule lost

- Section 7, *Source references* (1,008 B) - six links to git-scm.com,
  man.openbsd.org, sudo.ws, npmjs.com, POSIX and opencode.ai/docs. This is
  provenance for humans reading the repository; the README already carries it,
  and an instruction file is not a place an agent follows links from.

## Merged, every fact preserved

- Section 5's four subsections (*Package managers*, *Git*, *File operations*,
  *REPLs*) become one table plus three bullets. All four had the same three
  columns, so three table headers and four `###` headings were pure
  duplication. Row labels gained their tool family (`commit` -> `git commit`).
  *File operations* moved from table rows to a bullet because those cells are
  prose, not tabular data. **All 13 command rows and every flag survive.**
- The *Context* and *Scope* paragraphs are now one paragraph. Dropped: the
  `Scope:` label, "This file is a portable policy for headless agent
  environments", and "It is loaded by OpenCode as an instruction file". None of
  them is a rule for the agent.

## Removed as duplicate or example, no rule lost

- Section 3's fenced `ssh -o BatchMode=yes ...` block - byte-identical to the
  ssh line already in section 2's fail-fast block. Section 3 keeps the command
  in prose and keeps the `StrictHostKeyChecking=no` prohibition.
- Section 4's fenced `sudo -n systemctl status nginx` - example only; the rule
  is the sentence above it, and `sudo -n command` is already in section 2.
- Section 6's fenced `GIT_TERMINAL_PROMPT=0 git clone ...` block - the
  four-row table directly above states the same mapping. Kept as one inline
  line instead of a fenced block.
- Section 2's three `###` headings - promoted to bullets under the same `## 2`
  heading, each still named in bold. The three outcomes remain
  distinguishable, and the `yes | ...` prohibition stays with them.
- "*`npm install` is non-interactive by default*" from section 5's first bullet
  - the table's own GOOD cell already reads `npm install`
  `(non-interactive by default)`. The bullet keeps what the table cannot say:
  do not pass a blanket `--yes` or `--force`.
- "*They are not required*" from section 6's preamble - the heading above it
  already reads **Optional** per-command environment variables. The preamble
  keeps the scope (per-command, only when the tool has no dedicated flag) and
  the prohibition, which is now "**never** set them globally".

## Strengthened on purpose, do not restore the upstream wording

- Section 6 says **never** set them globally where upstream says **should
  not**. The heading already calls these variables "Optional", and advisory
  phrasing is exactly what an agent normalises away while looking for an
  anti-hang trick. Keep `never`.
- `StrictHostKeyChecking=no` and the `sudo -S` prohibition are now bold. The
  wording is upstream's; only the emphasis changed.

## Reworded, meaning unchanged

- Section 3: "This accepts a previously unknown host key but refuses a changed
  host key" -> "it accepts a previously unknown host key but refuses a changed
  one".
- Section 4's two sentences merged into one; both halves are retained.
- The `npm install` and Git-editor notes moved from trailing paragraphs under
  their tables to bullets under the single merged table, then trimmed to what
  the table does not already state. What survives of the Git bullet is the
  *condition* for `--no-edit` (an editor opens for `commit` without `-m`, and
  for `merge`/`pull` when a message must be edited) and the
  `git --no-pager <command>` prefix form. `--no-edit` and `--no-pager`
  themselves stay in section 1 rule 3 and in the table, so no flag was lost.

## Structural constraints, do not relax

`test.sh` requires `BatchMode=yes`, `StrictHostKeyChecking=accept-new`,
`sudo -n` and `npm init -y` to appear **inside a fenced sh/bash/zsh block**.
Section 2's first fenced block is what satisfies `npm init -y`, so folding those
two blocks into prose makes `test.sh verify` fail.

`test.sh` also scans fenced blocks for `yes |`, `StrictHostKeyChecking=no`,
`sudo -S`, `export` and `>> ~/.bashrc`-style profile mutation. That is why none
of those strings may appear inside a code fence in this file - section 3 and
section 4 name their prohibitions in prose only.

## Known upstream mismatch, inherited not introduced

The README's *What it covers* lists `vi`, `emacs`, `ipython`, `irb` and
`zsh -i` as always-banned. `shell_strategy.md` never enumerated them - upstream
reads "*`vim`, `nano`, `less`, `more`, `man`, and similar TTY tools*" and names
only `bash -i`. Left exactly as upstream left it, so a future sync does not
read this fork as the source of that gap.

## Considered and rejected, do not revisit

- **Dropping the table's `Interactive (BAD)` column** (296 B, the largest
  remaining single cut). Rejected: it is the only place `python` and `node` are
  named as forms to avoid, the only place `(pager)` explains why `--no-pager`
  matters, and it is the contrast shape the README documents as *Avoid | Use*.
  Trading information density for bytes is the opposite of the point of this
  fork.
- **Merging section 2's two fenced blocks into one** (~100 B). Rejected: it
  would decouple the `apt`/`npm`/`pip` examples from *authorized flag* and the
  `sudo`/`ssh` examples from *fail fast*, which is the structure that makes the
  three outcomes actionable.

## Numbers

| | Bytes | ~tokens |
|---|---:|---:|
| upstream `shell_strategy.md` | 6,360 | 1,590 |
| this fork | 4,307 | 1,077 |
| **delta** | **-2,053** | **-513** |

Sections unchanged byte for byte: **section 1, Core rules** (689 B, all five
rules).
