# Git notes

## How do I undo my last commit but keep the changes?

Use a **soft reset**. It removes the last commit but keeps all your changes staged:

```bash
git reset --soft HEAD~1
```

- `git reset HEAD~1` (the default `--mixed` mode) keeps the changes but unstages them.
- **Avoid** `git reset --hard HEAD~1`, because that deletes your changes.
- **Already pushed?** Use `git revert HEAD` instead, which adds a new commit that undoes it, rather than rewriting shared history.

## What's the difference between `git merge` and `git rebase`?

Both bring changes from one branch into another. They differ in the history they leave.

- **`git merge main`** adds a *merge commit* that joins the two histories. Nothing is rewritten, so it's always safe on shared branches.
- **`git rebase main`** replays your commits *on top of* the latest `main`, which gives a straight line of history. It rewrites your commits (they get new hashes).

Rule of thumb:
- Use **rebase** to update *your own* feature branch before opening a PR (`git pull --rebase` works too).
- Use **merge** for anything other people have already pulled.
- Never rebase a branch someone else is working on.

If a rebase goes wrong, `git rebase --abort` puts everything back.

## How do I change the message of my last commit?

```bash
git commit --amend -m "Correct message"
```

Running `git commit --amend` without `-m` opens your editor instead.

- **Not pushed yet:** that's all you need.
- **Already pushed:** amending rewrites the commit, so you'd need `git push --force-with-lease`. Only do that on your own branch, never on a shared one like `main`.

For an older commit (not the last one), use `git rebase -i HEAD~N` and change `pick` to `reword` on that line.

## How do I stop Git tracking a file that's already committed?

`.gitignore` only affects files that aren't tracked yet. Remove the file from the index but keep it on disk:

```bash
git rm --cached .env
git commit -m "Stop tracking .env"
```

`.env` stays in `.gitignore`, so it won't come back.

**Important:** the file is still in your old commits. If it held real secrets (API keys, passwords), **rotate them now**. Removing a file from history doesn't help once it has been pushed somewhere public.

## How do I save my changes temporarily without committing?

Use **`git stash`**:

```bash
git stash push -m "wip: login form"   # saves and cleans your working tree
git switch main                       # do the bug fix
git switch my-branch
git stash pop                         # brings your changes back
```

Useful extras:
- `git stash list` shows what's saved.
- `git stash -u` also stashes **untracked** (new) files, which a plain `git stash` skips.
- `git stash apply` restores the changes but keeps them in the stash, while `pop` removes them from it.

If `pop` hits a conflict, the stash isn't dropped. Fix the conflict, then run `git stash drop`.
