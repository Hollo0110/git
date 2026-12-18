# 06 — Changed Your Mind

## Objective

Learn how to undo changes in the working tree, staging area and commit history.

## Commands and concepts practiced

| Command | Purpose |
|---|---|
| `git restore <file>` | Restore a working tree file from the index by default. |
| `git restore --staged <file>` | Restore a staged file from HEAD by default. |
| `git revert <commit>` | Create a commit that reverses an earlier commit. |
| `git reset --hard <reference>` | Reset HEAD, the index and working tree to a specified commit. |
| `git tag -d <tag>` | Delete a local tag. |
| `git commit --amend` | Replace the latest commit with an updated commit. |

## Practical implementation

### Undoing local changes

Practiced discarding unwanted working tree changes and studied how to unstage changes before restoring files.

### Reverting a commit

Created an unwanted comment commit and reverted it.

- `6c8a149` — bad comment commit holly
- `250f173` — Revert "bad comment commit holly"

### Removing unwanted history

Created the `oops` tag to reference the reverted state.

Restored the main branch to `v1` and deleted the `oops` tag.

### Amending a commit

Added author information to `hello.sh` and amended the commit to include the email address.

Final commit:

`6120380` — my name is included in this one

## Key concepts

- Restore modifies file states without creating commits.
- Revert preserves history by creating a new commit.
- Reset can move a branch reference and rewrite its visible history.
- Hard reset discards staged and tracked working tree changes.
- Amend replaces the latest commit and generates a new commit hash.
- Commits removed from branch history are not necessarily deleted immediately.
- The reflog can help recover previously referenced commits.

## Lessons learned

I learned how to select an appropriate undo operation depending on whether changes are unstaged, staged or committed.

I also learned why revert is generally preferable when undoing changes in shared history.

## Verification

The revert, restored branch history, deleted tag and final amended commit were verified. The final working tree was clean.

The staged restore procedure was discussed, but its execution was not independently verified.