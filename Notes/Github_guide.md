# 🌱 grassy-fields — How We Work Together

A short guide for Theo + Ollie for collaborating on this repo from VS Code.

---

## The big picture

GitHub is the middleman. Neither of us connects to each other directly —
you both connect to GitHub:

    Your laptop ──push/pull──► GitHub (grassy-fields) ◄──push/pull── Friend's laptop

- **Commit** = save a change on YOUR machine only
- **Push** = send your commits UP to GitHub
- **Pull** = download the other person's commits from GitHub

Your friend can't see a commit until it's been **pushed**. That's the #1 gotcha.

---

## One-time setup (each of us)

1. Make sure you're added as a **collaborator** (repo → Settings → Collaborators → accept the invite)
2. Clone the repo:
   ```bash
   git clone https://github.com/thenoppit/grassy-fields.git
   ```
3. Open the folder in VS Code: **File → Open Folder**

---

## The daily loop

1. **SYNC FIRST** — before editing anything, hit **Sync Changes** (bottom status
   bar) or Source Control → `...` → **Pull**. Clean field, no weeds. 🌿
2. **Edit** your files
3. **Commit** — Source Control tab (`Cmd/Ctrl + Shift + G`), write a message
   that says what you did, hit the commit button
4. **Push** — click **Sync Changes** again (or `...` → **Push**)

> ⚠️ The big blue button says **Commit**. Committing does NOT upload anything.
> The upload is **Sync/Push**.

---

## Seeing what the other person did

- **GitHub.com** — the repo page lists every commit with author + time.
  Click one to see the exact lines that changed.
- **VS Code** — Source Control → `...` → **Branch → ...** or the Graph view
  extensions aside, `git log` in a terminal shows history:
  ```bash
  git log --oneline --graph --all
  ```

---

## Working on the same file (branches, optional)

If you're both about to change the same area, use a branch so you don't collide:

```bash
git switch -c theo-thing        # create + switch to your own branch
# ... commit away ...
git push -u origin theo-thing   # upload your branch
```

Then on GitHub: open a **Pull Request**, your friend reviews it, clicks **Merge**.
Back on `main`, sync and your branch is in. 🎉

---

## Troubleshooting

### "Please clean your repo working tree before checkout"
You have uncommitted changes in the way. Fix:
1. Source Control tab → look at the changed files
2. Either **commit** them (then sync), or
   `...` → **Stash → Stash Changes**, sync, then **Stash → Pop Latest Stash**
3. Check `git status` in a terminal if confused — it tells you everything

### Merge conflict (`<<<<<<< HEAD` markers in a file)
VS Code highlights conflicted files in the Source Control list under
"Merge Changes". Click **Accept Current / Accept Incoming / Accept Both**
per file, then commit. You didn't break anything — this is git asking
"which version do you actually want?"

### "Where did my commit go?"
It's on your laptop, not on GitHub. Push it: **Sync Changes**.

### Am I up to date?
```bash
git status
```
Says which branch you're on and whether you're ahead/behind.

---

## House rules 🚜

1. Pull before you plant
2. Commit small and often — like watering
3. Commit messages: say *what* and *why*, not "stuff" and "fix"
4. If it breaks, you own both pieces
5. Don't push to `main` while the other farmer is mid-harvest
