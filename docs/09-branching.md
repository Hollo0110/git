# 09 — Branching

## Objective

Learn how to create, navigate, compare and develop branches independently.

## Commands practiced

| Command | Purpose |
|---|---|
| `git branch` | Manage and list branches. |
| `git checkout <branch>` | Switch between branches. |
| `git status` | Inspect the current branch and working tree. |
| `git diff main greet <file>` | Compare a file between two branches. |
| `git log --graph --all --oneline` | Visualize branch history and divergence. |

## Practical implementation

1. Created and switched to the `greet` branch.
2. Created `lib/greeter.sh` with a reusable greeting function.
3. Modified `lib/hello.sh` to use the greeting function.
4. Updated the Makefile comment.
5. Compared the three files between `main` and `greet`.
6. Switched to `main` and committed a README.
7. Visualized the resulting branch