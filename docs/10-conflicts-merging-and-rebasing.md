# 10 — Conflicts, Merging and Rebasing

## Objective

Learn how to integrate branches, resolve conflicts, rewrite branch history through rebasing and perform fast-forward merges.

## Commands practiced

| Command | Purpose |
|---|---|
| `git merge <branch>` | Integrate another branch into the current branch. |
| `git merge --abort` | Cancel an unfinished merge. |
| `git add <file>` | Stage a resolved conflict. |
| `git commit` | Complete a merge commit. |
| `git branch <name>` | Create a branch reference. |
| `git reset --hard <commit>` | Restore a branch, index and working tree to a specified commit. |
| `git rebase <branch>` | Replay commits onto another base. |
| `git rebase --continue` | Continue rebasing after resolving conflicts. |
| `git log --graph --oneline --all` | Visualize repository history. |

## Practical implementation

### Three-way merge

Merged `main` into `greet`, creating merge commit `8fc06a8`.

### Merge conflict

Modified `hello.sh` on `main` to request the user's name interactively.

Merging `main` into `greet` produced a content conflict.

Resolved the conflict by combining interactive input with the reusable greeting function.

Staged the resolved file and completed the merge.

Commit: `650671e` — Resolve merge conflict using interactive greeting function.

### Preserving merge history

Created the `merge-backup` branch to preserve the completed merge exercise.

Reset `greet` to its original pre-merge commit, `7720990`.

Accidentally initiated another merge and cancelled it using `git merge --abort`.

### Rebasing

Rebased `greet` onto `main`.

Encountered a conflict while replaying commit `3d8a714`.

Resolved the conflict, staged the file and continued the rebase.

| Original commit | Rebased commit |
|---|---|
| `7798741` | `588a90e` |
| `3d8a714` | `4bbc3ca` |
| `7720990` | `8076365` |

### Fast-forward merge

Switched to `main` and merged the rebased `greet` branch.

Git performed a fast-forward merge without creating an additional commit.

Both branches now point to `8076365`.

## Key concepts

- A three-way merge integrates diverging histories.
- A merge commit normally has two parents.
- Conflict markers identify competing changes.
- Resolved files must be staged before completing a merge or continuing a rebase.
- Rebasing replays commits onto a new base and can change their hashes.
- Rebasing shared history can disrupt other collaborators.
- A fast-forward merge advances a branch reference without creating a merge commit.
- Backup branches preserve committed history without duplicating repository files.

## Final verification

Executed `make run` successfully.

```text
bash "lib/hello.sh"
What's your name
mohmed
Hello, mohmed
```

The final greeting functionality and fast-forward merge were verified through terminal output.

The final clean working tree status and exact conformity of the combined conflict resolution with the official subject remain to be verified.

## Lessons learned

I learned how to integrate diverging branches, manually resolve conflicts, recover from an accidental merge and produce linear branch history through rebasing.