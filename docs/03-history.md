# 03 — History

## Objective

Learn how to display, filter, and customize Git commit history.

## Commands Executed

### Complete history

```bash
git log
```

Displays commit hashes, authors, dates, and commit messages.

### Condensed history

```bash
git log --oneline
```

Displays abbreviated commit hashes and commit subjects on individual lines.

### Limit history

```bash
git log -2 --oneline
```

Displays the two most recent commits without modifying the repository.

### Filter by time

```bash
git log --since="5 minutes ago"
```

Displays commits made within the last five minutes. No commits matched this filter during the exercise.

### Custom formatting

```bash
git log --pretty=format:"%h | %ad | %s | %d | %an" --date=short
```

| Placeholder | Description |
|---|---|
| `%h` | Abbreviated commit hash |
| `%ad` | Author date |
| `%s` | Commit subject |
| `%d` | Reference decorations |
| `%an` | Author name |

## Concepts Learned

- HEAD identifies the currently checked-out position.
- A branch is a movable reference to a commit.
- Creating a commit on a branch advances that branch to the new commit.
- Git decorations identify references associated with commits.
- History filtering and formatting commands are read-only.

## Challenges and Solutions

Initially encountered difficulties with formatting placeholders and Bash backticks. Learned that backticks perform command substitution rather than text formatting.

An accidental untracked file was identified using `git status`, inspected, and removed.

## Result

Successfully displayed, limited, filtered, and customized the repository's four-commit history.