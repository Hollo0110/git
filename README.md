# Git Ready

A practical Git learning project completed as part of the Zone01 curriculum.

The project explores Git fundamentals through hands-on exercises covering version control, repository management, branching, merging, rebasing, and distributed collaboration.

## Learning Objectives

- Configure Git and understand configuration scopes.
- Manage changes using the working directory, staging area, and commits.
- Inspect and navigate commit history.
- Understand branches, tags, and Git references.
- Restore, revert, reset, and amend changes.
- Understand Git's internal objects: blobs, trees, and commits.
- Resolve merge conflicts and rebase branches.
- Work with local, remote, and bare repositories.
- Synchronize repositories using fetch, pull, and push.

## Project Structure

```text
git/
├── README.md
├── docs/
│   ├── 01-setting-up-git.md
│   ├── 02-git-commits.md
│   ├── 03-history.md
│   ├── 04-check-it-out.md
│   ├── 05-tags.md
│   ├── 06-undoing-changes.md
│   ├── 07-moving-files.md
│   ├── 08-blobs-trees-and-commits.md
│   ├── 09-branching.md
│   ├── 10-conflicts-merging-and-rebasing.md
│   ├── 11-local-and-remote-repositories.md
│   └── 12-bare-repositories.md
└── work/
    ├── hello/
    ├── cloned_hello/
    └── hello.git/
```

## Documentation

Each checkpoint has a dedicated documentation file containing its objectives, Git commands, practical exercises, results, and explanations.

| # | Checkpoint |
|---|---|
| 01 | Setting up Git |
| 02 | Git commits |
| 03 | History |
| 04 | Check it out |
| 05 | Tags |
| 06 | Undoing changes |
| 07 | Moving files |
| 08 | Blobs, trees and commits |
| 09 | Branching |
| 10 | Conflicts, merging and rebasing |
| 11 | Local and remote repositories |
| 12 | Bare repositories |

## Prerequisites

- Git
- Bash
- GNU Make
- Linux environment

## Running the Greeting Program

Navigate to the original working repository:

```bash
cd work/hello
make run
```

Example output:

```text
What's your name
Mohamad
Hello, Mohamad
```

## Inspecting Git History

```bash
cd work/hello
git log --oneline --graph --all
```

Display branches and tags:

```bash
git branch -a
git tag
```

## Repository Collaboration

The project uses three local repositories to demonstrate distributed version control:

- `hello`: Original working repository.
- `cloned_hello`: Independent cloned repository.
- `hello.git`: Shared bare repository.

```text
hello ── push ──> hello.git
                      │
                      │ pull
                      ▼
                 cloned_hello
```

The main branches of all three repositories were successfully synchronized, and both working repositories were verified to have clean working trees.

## Technologies

- Git — Distributed version control
- Bash — Shell scripting
- GNU Make — Task automation
- Debian Linux — Development environment
- Markdown — Technical documentation

## Project Status

- [x] All 12 practical checkpoints practiced
- [x] Local repository synchronization verified
- [x] Bare repository workflow verified
- [x] Documentation drafted for all checkpoints
- [ ] Final subject compliance verification
- [ ] Audit preparation
- [ ] Final submission

## Resources

- [Official Git Ready Subject](https://github.com/01-edu/public/tree/master/subjects/git)
- [Git Documentation](https://git-scm.com/docs)
- [Pro Git Book](https://git-scm.com/book/en/v2)

## Author

Mohamad Ben Merah

Zone01 — Git Ready Project
