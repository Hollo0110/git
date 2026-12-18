# 06 — Changed Your Mind

## Objective

Learn how to undo unstaged, staged and committed changes and amend existing commits.

## Commands practiced

| Command | Purpose |
|---|---|
| `git restore hello.sh` | Discard unstaged changes. |
| `git restore --staged hello.sh` | Unstage changes. |
| `git revert HEAD` | Reverse the latest commit through a new commit. |
| `git tag oops` | Preserve a reference to unwanted commits. |
| `git reset --hard v1` | Reset the branch, index and working tree to v1. |
| `git tag -d oops` | Delete the temporary tag. |
| `git commit --amend` | Replace the latest commit. |

## Key concepts

- Restore retrieves content from the staging area by default.
- Restore with `--staged` retrieves content from HEAD by default.
- Revert preserves history by creating a reversal commit.
- Reset moves the current branch when HEAD is attached.
- Hard reset discards uncommitted tracked changes.
- Deleting a reference does not immediately delete commit objects.
- Amending a commit with changed content produces a new commit hash.

## Results

The unwanted modification was committed and reverted. The branch was returned to v1, and the temporary oops tag was removed.

The final commit, `6120380`, contains the author name and email. The working tree was verified clean.

## Lessons learned

I learned the difference between restoring files, reverting commits and resetting branches. I also learned that commits are immutable and amending creates a replacement commit.