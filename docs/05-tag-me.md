# 05 — Tag Me

## Objective

Learn how to create and use tags to identify specific versions of a project.

## Commands practiced

| Command | Purpose |
|---|---|
| `git tag <name>` | Create a lightweight tag at the current commit. |
| `git tag <name> <reference>` | Tag a specific commit. |
| `git tag --list` | List existing tags. |
| `git checkout <tag>` | Inspect a tagged version. |
| `git checkout main` | Return to the main branch. |

## Practical implementation

Created two lightweight tags:

| Tag | Commit |
|---|---|
| `v1` | `c73f04a` |
| `v1-beta` | `572f59d` |

Checked out both tagged versions, inspected their contents and returned to the main branch.

## Key concepts

- A tag identifies a specific commit.
- Unlike a branch, a tag does not automatically advance when new commits are created.
- Checking out a tag results in a detached HEAD state.
- Creating a tag does not duplicate a commit or its files.
- Lightweight tags are simple references.
- Annotated tags contain additional metadata, including the tagger, date and message.

## Additional command studied

`git tag -a v1.0 -m "First stable release"`

This creates an annotated tag. It was studied but not executed during this exercise.

## Lessons learned

I learned how to mark specific project versions and navigate between them without modifying the main branch.

## Verification

Both tags were verified through terminal output. The main branch was restored with a clean working tree.