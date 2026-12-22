# 11. Local and Remote Repositories

## Objective

Understand how Git repositories communicate, how to clone an existing repository, and how to synchronize changes between independent repositories.

## 11.1 — Cloning a Local Repository

```bash
git clone hello cloned_hello
```

The `git clone` command creates a copy of an existing repository, including its commit history, branches available through remote-tracking references, and tags.

When cloning from a local filesystem path, Git enables local cloning optimizations automatically.

## 11.2 — Inspecting the Remote Repository

```bash
git remote
git remote -v
git branch -a
git config --list
```

Git automatically creates a remote named `origin` when cloning a repository.

The original remote URL was:

```text
/home/hollo/Project-Zone01/git/work/hello
```

The cloned repository contains its own working directory, index, configuration, and local branches.

Remote-tracking references such as `origin/main` represent the last known state of branches in the remote repository.

## 11.3 — Modifying the Original Repository

The README file was modified and committed in the original repository.

```bash
git add README.md
git commit -m "Update README with repository purpose"
```

Commit created:

```text
8b45a7e Update README with repository purpose
```

The new commit was not automatically available in the cloned repository.

## 11.4 — Fetching Changes

Inside the cloned repository:

```bash
git fetch origin
git log --oneline main..origin/main
git diff main origin/main
```

The `git fetch` command downloads new objects and updates remote-tracking references without integrating changes into the current local branch.

After fetching, `origin/main` pointed to the new commit while the local `main` branch remained unchanged.

## 11.5 — Merging Remote Changes

```bash
git merge origin/main
```

The fetched changes were integrated into the local branch through a fast-forward merge.

```text
Updating 8076365..8b45a7e
Fast-forward
```

## 11.6 — Creating a Tracking Branch

```bash
git branch --track greet origin/greet
git branch -a
```

A local branch named `greet` was created to track the remote-tracking branch `origin/greet`.

Tracking branches associate local branches with upstream branches, simplifying synchronization.

## 11.7 — Pulling Changes

Another modification was committed in the original repository.

```bash
git add README.md
git commit -m "Document distributed Git collaboration"
```

Commit created:

```text
bacb706 Document distributed Git collaboration
```

Inside the cloned repository:

```bash
git pull origin main
```

The pull operation fetched and integrated the new commit through a fast-forward merge.

## Fetch vs Pull

| Command | Purpose |
|---|---|
| `git fetch` | Downloads changes and updates remote-tracking references. |
| `git merge` | Integrates changes into the current branch. |
| `git pull` | Fetches and integrates remote changes, using merge or rebase depending on configuration. |

## Conclusion

This checkpoint demonstrated how independent Git repositories exchange commits using remotes, remote-tracking branches, fetching, merging, and pulling.