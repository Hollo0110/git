# 07 — Move It

## Objective

Learn how Git handles file relocation and how to maintain project functionality after restructuring files.

## Commands and concepts practiced

| Command | Purpose |
|---|---|
| `mkdir` | Create a directory. |
| `mv` | Move or rename a file. |
| `git mv` | Move a tracked file and stage the change. |
| `git add` | Stage changes. |
| `git status` | Inspect repository changes. |
| `git commit` | Record staged changes. |
| `make run` | Execute the Makefile run target. |

## Practical implementation

Moved `hello.sh` into the `lib` directory.

Created a Makefile at the repository root to execute the relocated script.

## Project structure

```
hello/
├── Makefile
└── lib/
    └── hello.sh
```

## Makefile

```makefile
TARGET="lib/hello.sh"

run:
	bash ${TARGET}
```

## Commits

- `9e53ae8` — Move hello.sh into lib directory
- `1776a99` — Add Makefile to run greeting script

## Key concepts

- Git records file snapshots rather than explicit rename operations.
- Git can detect renames by comparing file contents.
- Using `git mv` automatically stages the relocation.
- Moving a file manually and staging the corresponding changes can produce the same result.

## Lessons learned

I learned how to reorganize tracked files without losing their accessible history and how to update project execution after moving files.

## Verification

Both commits were verified.

The `make run` command produced `Hello, World` during the exercise.

A later inspection raised a question about whether the recipe was present in the committed Makefile, so its committed contents should be checked again.