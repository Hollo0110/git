# 05 — Tag Me

## Objective

Learn how to create, list, and navigate Git tags to identify specific versions of a project.

## Commands practiced

| Command | Purpose |
|---|---|
| `git tag v1` | Tag the current commit. |
| `git tag v1-beta main~1` | Tag the parent of the latest commit on main. |
| `git checkout v1-beta` | Visit the previous version. |
| `git checkout v1` | Visit the latest tagged version. |
| `git checkout main` | Return to the main branch. |
| `git tag --list` | List local tags. |
| `git log --oneline` | Inspect commit history and references. |
| `git status` | Inspect HEAD and working tree status. |

## Results

```text
c73f04a (HEAD -> main, tag: v1) Implement default greeting when no argument is provided
572f59d (tag: v1-beta) defualy is world
5c61e66 script is ready
ddf1406 first commit
```

Both tags were successfully created and verified.

## Key concepts

- A lightweight tag is a named reference to an existing commit.
- Creating a tag does not duplicate the project or create another commit.
- Branches advance when new commits are created on them, while tags remain fixed unless explicitly changed.
- Checking out a tag results in detached HEAD.
- Creating commits in detached HEAD does not advance an existing branch or tag.
- A branch can be created to preserve commits made in detached HEAD.

## Challenges and lessons learned

Initially, I confused tags with separate copies of the project and misunderstood how commits affect branches in detached HEAD.

I learned that tags reference existing snapshots and that a branch only advances through ordinary commits when HEAD is attached to it.

## Conclusion

I successfully created and navigated two tagged versions, inspected their script contents, and returned to the main branch without changing the existing commit history.