# Getting Week 2 (and Every New Week): Pulling Updates and Fixing Conflicts

New weeks are added to the **mentors' repo**. Your fork doesn't update by itself, so each week you pull the new material in. Your fork now has things the mentors' repo doesn't (your `_mine` notebooks, `my_work/`, maybe a `.gitignore`), and the mentors' repo has things yours doesn't (the new `week2/` folder). Git can combine the two. This guide shows how, and what to do if it stops and asks for help.

**The short version:** pulling a new week is four commands. A **conflict** only happens when *the same lines of the same file* were changed on both sides. A brand-new folder like `week2/` can never conflict.

Read [`../week0/git_basics/README.md`](../week0/git_basics/README.md) first if words like *fork*, *upstream* or *commit* are new to you.

---

## 1. Before You Pull (2 minutes, every time)

**Check 1: you are on `main`, and your work is saved.**

```bash
git switch main
git status
```

You want to see `nothing to commit, working tree clean`. If you see modified files, commit them first:

```bash
git add .
git commit -m "Save my Week 1 work"
```

**Check 2: you have a remote called `upstream`.**

```bash
git remote -v
```

You should see both `origin` (your fork) and `upstream` (`Riddhima-S14/WiDS-2026-Monte-Carlo`). If `upstream` is missing:

```bash
git remote add upstream https://github.com/Riddhima-S14/WiDS-2026-Monte-Carlo.git
```

**Check 3: make a safety net.** This costs nothing and lets you undo anything:

```bash
git branch backup-before-week2
```

If it all goes wrong, `git merge --abort` (during a merge) or `git reset --hard backup-before-week2` (after) puts you back exactly here.

---

## 2. Pulling the New Week

```bash
git fetch upstream
git merge --no-edit upstream/main
git push
```

| Command | What it does |
|---|---|
| `git fetch upstream` | Downloads the mentors' latest commits. Changes **nothing** in your files yet. |
| `git merge --no-edit upstream/main` | Combines their commits with yours. `--no-edit` keeps Git from opening the text editor. |
| `git push` | Sends the result to your fork on GitHub. |

> ⚠️ **Don't use plain `git pull` for this.** `git pull` pulls from `origin`, which is *your fork*, not the mentors. It will say "Already up to date" and you'll never see Week 2.

**What success looks like:** you see lines like `week2/01_same_ev_different_risk.ipynb | 464 ++++` and `Merge made by the 'ort' strategy`. Run `ls week2` and the new notebooks are there.

✅ **Checkpoint:** `git log --oneline --graph -5` shows a merge commit joining your work and the mentors' work, and `git status` says `nothing to commit, working tree clean`.

**Now make your own copies**, as you did for Week 1, before you edit anything:

```bash
cp week2/01_same_ev_different_risk.ipynb week2/01_same_ev_different_risk_mine.ipynb
cp week2/02_betting_systems_kelly_and_ruin.ipynb week2/02_betting_systems_kelly_and_ruin_mine.ipynb
git add week2
git commit -m "Add my copies of the Week 2 notebooks"
git push
```

If you work only in the `_mine` files, the mentors' updates will never clash with your work.

---

## 3. What Git Might Tell You, and What To Do

| What you see | What it means | What to do |
|---|---|---|
| `Already up to date.` | You already have everything from the mentors. | Nothing. Check that you ran `git fetch upstream` first. |
| `Merge made by the 'ort' strategy.` and a list of files | The merge worked. | Run `git push`. |
| `error: Your local changes to the following files would be overwritten by merge` | You have unsaved edits to files the mentors also changed. | Commit your work (`git add .` then `git commit -m "..."`), then merge again. |
| `CONFLICT (content): Merge conflict in <file>` and `Automatic merge failed; fix conflicts and then commit the result.` | The same lines were changed on both sides. | Go to Section 4. |
| `fatal: upstream/main - not something we can merge` | You forgot `git fetch upstream`, or `upstream` isn't set up. | Do Check 2, then fetch. |
| `error: Pulling is not possible because you have unmerged files` | A previous merge is still unfinished. | Finish it (Section 4), or run `git merge --abort`. |
| A file or folder you had **deleted or moved** reappears | Git brings back files the mentors still have. | That's fine. Leave the originals where they are and work in your `_mine` copies. |
| A text editor opens (Vim) after `git commit` | Git wants a commit message. | Press `Esc`, type `:wq`, press Enter. |

---

## 4. Resolving a Conflict, Step by Step

**First: don't panic. Nothing is lost.** You can back out at any time:

```bash
git merge --abort
```

That returns everything to how it was before the merge. You can try again later, or ask a mentor.

### Step 1: find the conflicted files

```bash
git status
```

Look under **Unmerged paths**. Files marked `both modified` are the ones to fix. Everything else merged fine.

### Step 2: understand the markers (text files: `.md`, `.py`, `.txt`)

Git writes both versions into the file:

```
<<<<<<< HEAD
Week 2 starts on 24 December.      <- YOUR version
=======
Week 2 starts on 25 December.      <- the MENTORS' version (upstream/main)
>>>>>>> upstream/main
```

Edit the file so it says what it **should** say, and **delete the three marker lines** (`<<<<<<<`, `=======`, `>>>>>>>`). VS Code shows buttons above each conflict: **Accept Current Change** (yours), **Accept Incoming Change** (mentors'), or **Accept Both Changes**.

Then:

```bash
git add <the-file>
```

### Step 2 (notebooks): `.ipynb` files are different

A notebook is a big block of JSON text. If you open a conflicted notebook and edit the markers by hand, you will almost certainly break it and Jupyter won't open it. **Don't hand-edit conflicted notebooks.** Instead keep both versions, under two different names:

```bash
# 1. Save YOUR version under a new name (so your work is safe)
git show HEAD:week1/01_monte_carlo_classics.ipynb > week1/01_monte_carlo_classics_backup.ipynb

# 2. Take the MENTORS' version for the original file
git checkout --theirs week1/01_monte_carlo_classics.ipynb

# 3. Tell Git both files are settled
git add week1/01_monte_carlo_classics.ipynb week1/01_monte_carlo_classics_backup.ipynb
```

> Here `HEAD` means *your* branch and `--theirs` means *the mentors'* side of the merge. (It sounds backwards the first time. Git's "ours" is whatever you were on when you ran `git merge`.)
>
> Use a name that doesn't exist yet (`_backup`, not `_mine`) so you don't overwrite a file you already have.

Later, open your `_backup` notebook and the mentors' updated notebook side by side, and copy your answers across.

### Step 3: finish the merge

Repeat Step 2 for every conflicted file, then:

```bash
git status                    # should say "All conflicts fixed but you are still merging"
git commit --no-edit          # completes the merge
git push
```

✅ **Checkpoint:** `git status` says `nothing to commit, working tree clean`, and `git log --oneline --graph -5` shows the merge commit on top.

---

## 5. When You Want to Start Over Safely

If a merge is a mess and you'd rather begin again:

1. **Copy your work out of the repo:** put your `_mine` notebooks and `my_work/` into a folder on your Desktop (not inside the repo).
2. Undo the merge: `git merge --abort` (if it's unfinished) or `git reset --hard backup-before-week2` (if it's finished).
3. Pull again, more carefully, or ask a mentor to look at `git status` with you.

**Never run `git push --force`** to "fix" a failed push. Ask a mentor first.

---

## 6. Quick Reference

| Goal | Command |
|---|---|
| See what changed | `git status` |
| Safety net | `git branch backup-before-week2` |
| Download mentors' updates | `git fetch upstream` |
| Combine them with yours | `git merge --no-edit upstream/main` |
| Back out of a merge | `git merge --abort` |
| Show *your* version of a file during a conflict | `git show HEAD:<path>` |
| Take the mentors' version of a file | `git checkout --theirs <path>` |
| Take your version of a file | `git checkout --ours <path>` |
| Mark a file as resolved | `git add <path>` |
| Finish the merge | `git commit --no-edit` |
| Send to your fork | `git push` |
