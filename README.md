# Git repository starter

This repository includes a lightweight pre-commit hook and a generic GitHub Actions check.

## Enable the hook

```powershell
git config core.hooksPath .githooks
```

The hook blocks commits with whitespace errors or unresolved merge-conflict markers.

## Use a worktree

```powershell
git worktree add worktrees/feature -b feature
git worktree list
git worktree remove worktrees/feature
```

The GitHub Actions workflow runs on pushes and pull requests. It checks committed whitespace and merge-conflict markers without assuming a particular programming language.
