---
name: dadg-tools-refactor
description: Refactor DADG offline tooling out of the Core repo's git-ignored tools/ and src/tools/ folders into the DADG Scripts repo as clean, documented, tested tools. Use when asked to refactor, tidy, migrate, consolidate or archive DADG tools or one-off scripts (navmesh, map migration, UI migration, combat data, Scottish models, hideouts).
---

# DADG Tools Refactor

Move one tool at a time from Core into the DADG Scripts repo (`Modules/Scripts`, remote
`DellarteDellaGuerraTeam/Scripts`, branch `master`), cleaned up and still behaving the same.

## Ground rules

- Core ignores `tools/` and `src/tools/`. The files on disk may be the only copy. Do not delete,
  move or overwrite an original until its replacement is committed in Scripts and the user
  agrees to remove it. Copy, then edit the copy.
- Never `git add -f` a tool back into Core.
- Do not run anything that writes to a live module (`promote_*`, `deploy_*`, `install_*`,
  `restore_*`, `rollback_*`, scene or navmesh migrations) to "see what it does". Read it.
- Commit or push only when the user asks.

## 1. Triage

List the source files, skipping generated folders (these trees hold gigabytes of output, so a
plain recursive `find` or `du` times out):

```bash
cd <Core>
find tools src/tools -type d \( -name output -o -name bin -o -name obj -o -name __pycache__ \) -prune -o -type f -print
```

Give every folder, and every loose script, one verdict and show the user the table before moving
anything:

| Verdict | Meaning | Action |
|---|---|---|
| migrate | still run, or needed to rebuild shipped data | continue with steps 2-6 |
| leave | one-off whose result already shipped (typically dated names, `_v3`, probes) | stays on disk |
| elsewhere | generic tooling owned by an agent package or another tool repo | name the owner, ask |
| generated | `output/`, `bin/`, `obj/`, caches, extracted assets | never migrate |

## 2. Map dependencies

Scripts import across folders through `sys.path` edits. For the tool being moved, find both
directions:

```bash
grep -rnE '^\s*(from|import) <module>\b' tools src/tools --include=*.py
grep -nE 'sys\.path|parents\[|\.parent\b|[A-Za-z]:[\\/]' <tool files>
```

Move a dependency first, or with the tool. A helper goes in a shared folder only when two or
more migrated tools use it.

## 3. Record behaviour

Before editing, run the existing `test_*.py` files and any read-only audit or dry-run, and keep
the output in the scratch directory. If a tool only writes files, run it against copies. If
neither is possible, say the tool is unverified.

## 4. Refactor the copy

- Layout: `Scripts/<tool_name>/` holding the scripts, their tests and a `README.md` (purpose,
  command, inputs, outputs, what it overwrites).
- Names describe the job. Drop dates and version suffixes.
- Paths: no machine paths. Take `--modules`, defaulting to
  `Path(__file__).resolve().parents[2]`. Every existing `parents[N]` changes meaning:
  `Modules` is `parents[4]` from `Core/src/tools/<tool>/x.py` and `parents[2]` from
  `Scripts/<tool>/x.py`. Navmesh Studio comes from `BANNERLORD_NAVMESH_STUDIO`.
- Writers take an explicit `--apply` flag (default: dry run) and back up what they overwrite.
- Merge near-identical variants into one script with arguments. Delete dead branches. No new
  framework or package structure.
- Generated output goes to `Scripts/artifacts/`, which is already ignored.

## 5. Verify

Rerun step 3 from the new location and diff. Outputs must match, or each difference must be
explained. Run the tests from a different working directory to catch relative-path assumptions.

## 6. Repoint references

```bash
git grep -nE '(src/)?tools/<name>'          # in Core
grep -rn 'tools/<name>' <Core>/src/submodules/*/brain <Core>/src/submodules/*/.apm
```

Update docs, test comments, skills and brain notes to the Scripts path.

## Report

Per tool: verdict, new path, what was verified and how, and what still sits only on disk in Core.
