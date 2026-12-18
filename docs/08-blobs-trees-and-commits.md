# 08 — Blobs, Trees and Commits

## Objective

Understand Git's internal object storage and how Git represents files, directories and repository history.

## Commands practiced

| Command | Purpose |
|---|---|
| `ls .git` | Inspect the internal Git directory. |
| `ls .git/objects` | Inspect Git's object storage. |
| `git cat-file -t <object>` | Display an object's type. |
| `git cat-file -p <object>` | Display an object's contents. |

## Git object types

### Blob

Stores file contents without storing the filename or directory path.

### Tree

Represents a directory snapshot containing filenames, file modes and references to blobs or other trees.

### Commit

References a root tree and contains metadata such as parent commits, author, committer and commit message.

## Practical implementation

Inspected the `.git` directory and its object storage.

Examined the commit `1776a99` using `git cat-file`.

Identified its root tree, parent commit and metadata.

Inspected the root tree and the nested `lib` tree.

## Observed object structure

```
Commit: 1776a99
└── Root tree: f4627a9
    ├── Makefile (blob: ea5f531)
    └── lib (tree: e7fcdc2)
        └── hello.sh (blob: 4b5cb2d)
```

## Key concepts

- Git objects are identified by content-derived hashes.
- Identical file contents can reuse the same blob.
- Renaming a file without modifying its contents can reuse its existing blob.
- A renamed file requires an updated tree because the filename has changed.
- Commits connect directory snapshots with repository history.
- Git objects are immutable.

## Lessons learned

I learned that Git represents repository snapshots using interconnected objects rather than storing a separate full copy of every file for every commit.

Understanding these objects helped me understand commits, branches and Git's storage model.

## Verification

The commit object, root tree, nested tree and blob references were inspected through terminal output.