# 12. Bare Repositories

## Objective

Understand bare repositories and how they can serve as centralized repositories for collaboration between multiple Git repositories.

## 12.1 — Understanding Bare Repositories

A bare repository contains Git's internal data without a working directory.

Unlike a normal repository, it does not contain checked-out project files.

Bare repositories are commonly used as shared repositories where developers push and fetch changes.

## 12.2 — Creating a Bare Repository

From the `work/` directory:

```bash
git clone --bare hello hello.git
```

The `--bare` option creates a repository containing Git data directly inside the destination directory.

The resulting structure is:

```text
work/
├── hello/
├── cloned_hello/
└── hello.git/
```

## 12.3 — Adding a Shared Remote

Inside the original `hello` repository:

```bash
git remote add shared ../hello.git
git remote -v
```

A remote named `shared` was configured to reference the bare repository.

The remote configuration was:

```text
shared  ../hello.git (fetch)
shared  ../hello.git (push)
```

## 12.4 — Committing and Pushing Changes

The README file was modified to include information about the shared repository.

```bash
git add README.md
git commit -m "Document shared repository configuration"
git push shared main
```

Commit created:

```text
f468978 Document shared repository configuration
```

The push operation successfully updated the `main` branch in the bare repository.

```text
bacb706..f468978 main -> main
```

## 12.5 — Pulling from the Shared Repository

Inside the `cloned_hello` repository:

```bash
git remote set-url origin ../hello.git
git pull origin main
```

The remote URL was changed so that the cloned repository communicates directly with the shared bare repository instead of the original working repository.

The changes were successfully integrated through a fast-forward merge.

## 12.6 — Verifying the Bare Repository

From the `work/` directory:

```bash
git -C hello.git rev-parse --is-bare-repository
```

Output:

```text
true
```

This confirms that `hello.git` is a bare repository.

## 12.7 — Verifying Repository Synchronization

```bash
git -C hello status
git -C cloned_hello status

git -C hello rev-parse main
git -C cloned_hello rev-parse main
git -C hello.git rev-parse main
```

All three repositories returned the same commit hash:

```text
f468978bad00e2bbf33503c448493a5f21f3cf34
```

Both working repositories had clean working trees.

## Normal vs Bare Repositories

| Feature | Normal Repository | Bare Repository |
|---|---|---|
| Working directory | Yes | No |
| Git history | Yes | Yes |
| Branches and tags | Yes | Yes |
| Direct file editing | Yes | No |
| Shared central repository | Possible, with restrictions | Commonly used |

## Collaboration Workflow

```text
hello
  |
  | git push shared main
  v
hello.git
  |
  | git pull origin main
  v
cloned_hello
```

## Challenges Encountered

A shell parsing error occurred during the final verification because a closing parenthesis was executed without its corresponding opening parenthesis.

The verification commands were executed again without the unnecessary parenthesis, confirming that all repositories were correctly configured and synchronized.

## Conclusion

This checkpoint demonstrated how to create a bare repository, configure shared remotes, publish commits, retrieve changes, and verify synchronization between independent Git repositories.