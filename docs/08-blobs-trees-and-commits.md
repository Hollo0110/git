# 08 — Blobs, Trees and Commits

## Objective

Understand how Git internally stores file contents, directory structures and commit history.

## Commands practiced

| Command | Purpose |
|---|---|
| `ls .git` | Inspect Git's internal directory. |
| `ls .git/objects` | Inspect object storage. |
| `git cat-file -t HEAD` | Identify the current object's type. |
| `git cat-file -p HEAD` | Inspect commit metadata. |
| `git cat-file -p <hash>` | Inspect a Git object's contents. |

## Git object types

- Blob: stores file contents.
- Tree: stores filenames, modes and references to blobs and other trees.
- Commit: references a root tree and contains commit metadata and parent references.
- Annotated tag: stores tag metadata and an object reference.

## Observed objects

| Object | Abbreviated hash |
|---|---|
| Root tree | `f4627a9` |
| Makefile blob | `ea5f531` |
| lib tree | `e7fcdc2` |
| hello.sh blob | `4b5cb2d` |

## Lessons learned

Git reuses objects with identical contents. Renaming a file changes the tree but does not require a new blob if the file contents remain unchanged.

Loose Git objects are organized using the first two characters of their hash as the directory name and the remaining characters as the filename.