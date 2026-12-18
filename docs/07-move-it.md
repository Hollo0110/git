# 07 — Move It

## Objective

Learn how to move tracked files while maintaining Git history and use a Makefile to execute the relocated script.

## Commands practiced

| Command | Purpose |
|---|---|
| `mkdir lib` | Create the destination directory. |
| `mv hello.sh lib/hello.sh` | Move the script. |
| `git add .` | Stage the file relocation. |
| `git status` | Inspect changes. |
| `make run` | Execute the script through the Makefile. |

## Key concepts

- `git mv` combines moving a file and staging the change.
- Moving a file manually and staging the changes achieves the same result.
- Git detects renames by comparing file contents.
- Makefiles automate common project commands.

## Results

The greeting script was relocated to `lib/hello.sh`.

A Makefile was created and successfully tested:

```text
bash "lib/hello.sh"
Hello, World
```

## Lessons learned

I learned how Git recognizes file relocations and the difference between `git add .` and `git add -A` when executed from different directories.