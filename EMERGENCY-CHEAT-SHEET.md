# 🚑 Git Emergency Fix Cheat Sheet (Team Edition — Medium)

**Repo taxonomy used in examples:**  
- Protected: `develop` (treat as protected), sometimes `main`  
- Domains: `backend`, `frontend`, `ai`, `game`  
- Personal/domain branches: `backend-*`, `frontend-*`, `ai-*`, `game-*`  
- Feature branches: `feature/*`

---

## 0) Golden Rules (read first)
- **Never force-push to `develop`/`main`.** Use `git revert` for mistakes there.
- **Do all work on a feature or personal domain branch.** Merge via PR only.
- **Before pushing:** `git status && git branch && git log --oneline -5` to sanity‑check.
- **If you mess up:** stop, don’t push extra commits, follow the right section below.

---

## 1) You pushed to the WRONG BRANCH (general playbook)

> Examples: you were on your own `backend-yourname` but meant `backend`; or you were on `develop` by mistake.

### Step A — Move the commits to the correct branch
1. Identify the source branch (where the commits **are now**) and the **target** branch (where they **should be**).  
   ```bash
   # Example: source=develop, target=backend
   git switch backend
   git pull origin backend
   git merge develop            # or: git cherry-pick <hash1> <hash2> ...
   git push origin backend
   ```
   - **Use `merge`** if you want *all* the new commits moved.  
   - **Use `cherry-pick`** for one or a few specific commits.

### Step B — Clean the wrong branch
- **If the wrong branch is NOT protected:** reset + force push
  ```bash
  git switch <wrong-branch>
  git log --oneline            # find the last *good* commit
  git reset --hard <good-hash>
  git push origin <wrong-branch> --force
  ```
- **If the wrong branch IS protected (e.g., `develop`):** revert (no force push)
  ```bash
  # Revert a merge commit (use the merge hash)
  git revert -m 1 <merge-commit-hash>
  git push origin develop
  ```

> **Tip:** When in doubt, prefer **revert** on shared branches. Resets rewrite history and should be avoided on protected branches.

---

## 2) Specific Scenarios (copy/paste friendly)

### A) Pushed to your personal branch, meant the domain branch
- Example: committed to `backend-yourname` but meant `backend`.
```bash
git switch backend
git pull origin backend
git merge backend-yourname      # OR cherry-pick the commits
git push origin backend

# optional: clean your personal branch
git switch backend-yourname
git reset --hard origin/backend-yourname   # or leave it as-is
git push origin backend-yourname --force   # only if you truly want to rewrite it
```

### B) Pushed to the wrong domain (e.g., `frontend` instead of `ai`)
```bash
# move the work to the correct branch
git switch ai
git pull origin ai
git merge frontend      # or cherry-pick specific hashes
git push origin ai

# clean the wrong branch (if needed)
git switch frontend
git reset --hard origin/frontend           # if unprotected
git push origin frontend --force
# If protected -> use revert instead of reset
```

### C) Pushed to `develop` by accident (protected)
```bash
# 1) Move the commits to the right branch
git switch backend          # or frontend/ai/game
git pull
git merge develop           # or cherry-pick specific commits
git push

# 2) Undo from develop WITHOUT force-pushing
git switch develop
git log --oneline           # get the merge commit hash (if a merge)
git revert -m 1 <merge-hash>  # keeps develop’s history, removes the change
git push origin develop
```

### D) Pushed to `main`/`master` by accident (most protected)
- Same as C: move the commits to the correct branch, then **revert** on `main`/`master`.

### E) Pushed to **someone else’s feature branch**
```bash
# Move commits to your own or a domain branch
git switch feature/my-fix
git merge feature/their-branch   # or cherry-pick
git push origin feature/my-fix

# Optionally ask them to reset or open a revert PR for their branch
```

### F) You committed on a **detached HEAD** (no branch)
```bash
git log --oneline            # copy your latest commit hash
git switch -c rescue/<topic> # create a branch to save it
git push -u origin rescue/<topic>
```

---

## 3) Merge vs Cherry‑pick vs Rebase (when to use what)

- **Merge**: bring *all* new work from one branch to another, preserving history.  
  Ideal for moving a whole mistake in one go.
- **Cherry-pick**: select *particular* commits only.  
  Great for “I only need these two commits from that mistaken push.”
- **Rebase**: rewrite the *base* of your commits (linear history).  
  Use with care; avoid rebasing public shared branches.  
  Example: “I built on the wrong branch; place my commits on top of `backend`.”
  ```bash
  git switch my-branch
  git rebase backend
  # Resolve conflicts if any, then:
  git push --force-with-lease
  ```

---

## 4) Protected branches: Revert recipes

### Revert a **merge** commit on `develop`
```bash
git switch develop
git log --oneline
git revert -m 1 <merge-commit-hash>
git push origin develop
```
- `-m 1` keeps parent #1 (the branch you were on) and removes the merged changes.

### Revert a **regular** commit on `develop`
```bash
git switch develop
git revert <commit-hash>
git push origin develop
```

> If the repo enforces “PRs only,” create the revert via **GitHub UI** or push your revert to a branch and open a PR.

---

## 5) Common Errors → Quick Fixes

**“non-fast-forward”**  
Your local branch is behind the remote.  
```bash
git pull --rebase
git push
```

**“Cannot force-push to this branch”**  
It’s protected. Use **revert** instead of `--force`.

**“Updates were rejected because the remote contains work that you do not have locally.”**  
Pull first, then push:  
```bash
git pull --rebase
git push
```

**Merge conflict during merge/cherry-pick/rebase**  
```bash
# edit files to resolve, then:
git add -A
git merge --continue           # or: git cherry-pick --continue / git rebase --continue
# or abort:
git merge --abort              # or: git cherry-pick --abort / git rebase --abort
```

**“Accidentally reset hard locally”**  
You can recover with reflog:
```bash
git reflog                      # find the lost commit (HEAD@{N})
git switch -c rescue/<topic> <hash>
git push -u origin rescue/<topic>
```

---

## 6) Minimal Flow (ASCII)

```
Did you push to the wrong branch?
        |
        +--> Is the wrong branch protected (develop/main)?
               |             \
              yes            no
               |              |
   Move commits to target     Move commits to target
   (merge/cherry-pick).       (merge/cherry-pick).
   Then: REVERT on protected  Then: RESET --hard + --force.
   branch.                    (after verifying safe)
```

---

## 7) Safe Daily Workflow (prevention)

1. **Create a feature domain branch**
```bash
git switch -c feature/<domain>/<short-topic>   # e.g., feature/backend/add-auth
```
2. **Sync often**
```bash
git fetch --all
git pull --rebase origin develop   # or the relevant base branch
```
3. **Before pushing**
```bash
git status && git branch && git log --oneline -5
```
4. **Push to your branch; open a PR**
```bash
git push -u origin feature/<domain>/<topic>
```
5. **Merge via PR only** (no direct pushes to `develop`/`main`).

---

## 8) Copy‑Paste Templates

**Move commits from mistaken branch → correct domain branch**
```bash
# vars
SRC=<mistaken-branch>    # e.g., develop
DST=<target-branch>      # e.g., backend

git switch $DST
git pull origin $DST
git merge $SRC           # or cherry-pick <hashes>
git push origin $DST
```

**Clean up wrong, unprotected branch**
```bash
git switch <wrong>
git reset --hard <good-hash>
git push origin <wrong> --force-with-lease
```

**Revert on protected branch**
```bash
git switch develop
git revert -m 1 <merge-commit-hash>   # or: git revert <commit>
git push origin develop
```

---

## 9) Final Checklist When Fixing a Mishap
- [ ] Moved the work to correct branch (merge/cherry-pick)?  
- [ ] Cleaned the wrong branch (revert for protected, reset for unprotected)?  
- [ ] Pushed both branches successfully?  
- [ ] Opened/updated PRs if required by repo rules?  
- [ ] Left a short note in the PR/Slack describing what was fixed?

---

**Keep this handy.** It solves 95% of “I pushed/merged to the wrong place” issues in repos with branches like `backend`, `frontend`, `ai`, `game`, and a protected `develop`.
