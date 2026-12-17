# 02 - Git Commits

## 1. Creating a Repository

The exercise repository was initialized inside `work/hello/`.

```bash
git init
```

This command initializes a Git repository and creates the `.git` directory, which contains the repository's history, configuration and metadata.

## 2. Creating the Initial Commit

The initial `hello.sh` script displays a simple greeting.

The script was staged and committed to establish the first version of the project.

## 3. Updating the Greeting

The script was modified to accept the first positional argument, `$1`, allowing the greeting to be personalized.

This modification was recorded in a separate commit.

## 4. Separating Changes into Two Commits

The default greeting feature was divided into two logical changes:

- Adding the comment describing the default greeting.
- Implementing the default greeting behavior.

The comment was committed first, followed by the implementation.

The final script is:

```bash
#!/bin/bash

# Default is "World"
name=${1:-"World"}
echo "Hello, $name"
```

## 5. Git Commands and Concepts

| Command | Purpose |
|---|---|
| `git init` | Initializes a repository. |
| `git add hello.sh` | Stages the current version of the file. |
| `git commit -m "message"` | Creates a commit from the index. |
| `git status` | Displays the repository's working state. |
| `git log --oneline` | Displays condensed commit history. |
| `git diff` | Compares the working tree with the index. |
| `git diff --staged` | Compares the index with HEAD. |
| `git diff HEAD` | Compares tracked working-tree content with HEAD. |
| `git add -p` | Interactively stages selected changes. |
| `git restore --staged hello.sh` | Unstages changes while preserving working-tree modifications. |

## 6. Challenges and Solutions

I encountered difficulties when attempting to stage individual changes using `git add -p`.

Nearby modifications can appear in the same hunk, making them difficult to stage separately.

I completed the exercise using sequential modifications: committing the comment first and then implementing and committing the default greeting.

I learned that partial staging allows selected changes to be committed while