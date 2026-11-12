---
name: yadm
description: Stage, commit, and push named files to the yadm repo. Arguments are paths or loose names.
disable-model-invocation: true
---

# yadm

Stage, commit, and push only the files named in the arguments; leave other
changes untouched. yadm paths are relative to `$HOME`.

Resolve each argument in order, stopping at the first match:

1. An existing path under `$HOME` (absolute, `~/...`, or relative to cwd).
   Stop if an explicit path is outside `$HOME` or doesn't exist.
2. A tracked name matching every word, case-insensitively, in `yadm ls-files`.
3. An untracked name within `~/.config`, `~/.pi`, or `~/.agents` (max depth 4,
   excluding `node_modules`), or a top-level dotfile. Never search all of `~`
   or `/`.

A name without an alternate suffix includes all yadm alternates of that file,
including untracked ones: `zshrc` means both `.zshrc##os.Darwin` and
`.zshrc##os.Linux`. An explicitly named alternate selects only that file. Ask
about other ambiguous matches or no matches. Ask before staging credential-like
files (`auth`, `token`, `secret`, `credential`, `.env`, `.pem`, `.key`, or
`id_*` in the name).

Check status without `-u` or `--untracked-files`, which floods output across
`$HOME`. If the index contains anything outside the targets, stop and ask. If
no targets changed, report that and stop. Stage exact paths only; stop on
ignored paths. Verify the index contains exactly the targets and unstage extras.

Commit only one tool or scope at a time, staging each group separately. Use a
Conventional Commit subject scoped to the tool, e.g. `chore(zsh): track zshrc`.
Push without force. If rejected, stop and report; don't pull or rebase without
asking. Report commit hashes and subjects, the push result, and any skipped or
remaining targets.
