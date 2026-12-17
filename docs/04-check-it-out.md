# 04 — Check it out

## Objective

Navigate previous repository snapshots and understand detached HEAD without modifying commit history.

## Commands Executed

### Restore the first snapshot

```bash
git checkout ddf1406
cat hello.sh
git status
```

The original file contained `hello, world`. HEAD was detached at the first commit.

### Restore the second-most-recent snapshot

```bash
git checkout main~1
cat hello.sh
git status
```

HEAD was detached at commit `572f59d`. The script contained the default greeting comment but not the default value implementation.

### Return to the latest snapshot

```bash
git checkout main
git log main
```

Successfully returned to the main branch with all four commits preserved.

## Concepts Learned

- A normal HEAD points to a named branch.
- A detached HEAD points directly to a commit.
- Checking out an older commit does not delete subsequent commits.
- Relative references such as `main~1` identify ancestors without requiring commit hashes.
- Commits created in detached HEAD state do not automatically belong to a named branch.
- Creating a branch can preserve commits created in detached HEAD state.

## Challenges and Solutions

Initially confused the second-most-recent commit with `main~2`. Learned that relative references count backward steps from the specified reference.

Also learned that committing in detached HEAD state does not automatically create a branch or update main.

## Result

Successfully navigated previous snapshots and returned to main without altering commit history.