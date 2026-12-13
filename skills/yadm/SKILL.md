---
name: yadm
description: Stage, commit, and push named files to the yadm repo. Arguments are paths or loose names.
disable-model-invocation: true
---

# yadm

Stage, commit, and push only the files named in the arguments; leave other
changes untouched. yadm paths are relative to `$HOME`.

The argument `all` means every tracked path with changes, staged or unstaged,
from `yadm status --short --untracked-files=no`. It does not mean untracked
files. Still apply the credential-file check to each path.

The argument `staged` means the paths already in the index, from
`yadm diff --cached --name-only`. Commit exactly those without asking, and do
not stage anything else. Still apply the credential-file check to each path.

Otherwise, resolve each argument in order, stopping at the first match:

1. An existing path under `$HOME`. Absolute and `~/...` paths resolve directly.
   Relative paths (e.g. `.config/fish/conf.d/functions.fish`) try `$HOME/<arg>`
   first, then cwd-relative, since the user usually means home-relative even
   from another directory. Stop if an explicit path is outside `$HOME` or
   doesn't exist.
2. A tracked path in `yadm ls-files` that loosely matches the argument. Ignore
   case, whitespace, and punctuation (`.`, `/`, `-`, `_`) on both sides, then
   check whether the argument appears as a substring of the path. So `agentsmd`
   matches `.agents/AGENTS.md`, and `fish` matches `.config/fish/config.fish`.
   A multi-word argument matches when its words appear in order in the path, so
   `pi settings` matches `.pi/agent/settings.json`.
   Tracked matches are the intended targets: use the ones with changes without
   asking, and skip unchanged ones. Do not fall through to step 3.
3. An untracked name within `~/.config`, `~/.pi`, or `~/.agents` (max depth 4,
   excluding `node_modules`), or a top-level dotfile. Never search all of `~`
   or `/`.

A name without an alternate suffix includes all yadm alternates of that file,
including untracked ones: `zshrc` means both `.zshrc##os.Darwin` and
`.zshrc##os.Linux`. An explicitly named alternate selects only that file. Ask
only when there are no tracked matches and several untracked matches, or no
matches at all. Ask before staging credential-like files (`auth`, `token`,
`secret`, `credential`, `.env`, `.pem`, `.key`, or `id_*` in the name).

Run every yadm command from `$HOME`. From another directory, status and diff
paths come out relative to cwd (`../../.pi/...`), and `yadm diff -- <path>`
prints nothing for an unstaged change.

Check status without `-u` or `--untracked-files`, which floods output across
`$HOME`. If the index contains anything outside the targets, stop and ask. If
no targets changed, report that and stop. Stage exact paths only; stop on
ignored paths. Verify the index contains exactly the targets and unstage extras.

Commit only one tool or scope at a time, staging each group separately. Use a
Conventional Commit subject scoped to the tool, e.g. `chore(zsh): track zshrc`.
Push without force. If rejected, stop and report; don't pull or rebase without
asking. Report commit hashes and subjects, the push result, and any skipped or
remaining targets.
