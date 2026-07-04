# Craft — git

Load for: committing, branching, merging, resolving conflicts. Version control is a communication tool; the audience is a future human debugging under pressure.

## Atomic commits — one logical change each

A commit is the unit of revert and the unit of `bisect`. Make each one a single coherent change that builds and passes tests on its own.

- One concern per commit. Refactoring AND a bug fix AND a rename in one commit means none can be reverted without the others, and `git bisect` can't isolate the culprit.
- Separate mechanical from meaningful: do a pure rename/reformat in its own commit, the behavior change in another. A diff that mixes a 400-line reformat with a 3-line logic change hides the 3 lines that matter.
- Don't commit broken intermediate states on a shared branch. Stage in pieces — `git add -p` splits a messy working tree into clean hunks — so each commit is self-contained.

## Commit messages that earn their keep

Format: a concise imperative subject (~50 chars, "Add retry to upload client", not "added retries" or "fixes"), blank line, then a body explaining **why** when it isn't obvious.

- The subject says WHAT; the body says WHY — the diff already shows the how. The valuable message answers "why was this necessary", "what else was considered", "what breaks if reverted".
- Reference the issue/ticket. Six months on, the message plus the ticket is the only record of intent.
- No "fix", "wip", "stuff", "asdf" on anything that will be pushed. Squash those away first.

## Branch hygiene

- Short-lived feature branches off an up-to-date main. The longer a branch lives, the more painful the eventual merge — integrate often.
- Update before you diverge far: `git fetch` then rebase or merge main into your branch regularly, so conflicts arrive in small doses instead of one wall at the end.
- Rebase local, private history to keep it linear and clean; do NOT rebase or force-push a branch others have pulled — it rewrites shared history and breaks their copies. Local cleanup: rebase freely. Shared branch: never.
- Delete merged branches. A branch list that scrolls is a branch list nobody reads.

## Conflicts — resolve with understanding, not by picking a side

A conflict means two changes touched the same lines; git is asking a question only you can answer.

1. Understand BOTH sides before resolving. Read what `HEAD` did and what the incoming change did, and why. `git log --merge` shows the commits involved; `git diff` shows the conflict.
2. The resolution usually needs BOTH intents, not one clobbering the other. Blindly taking "ours" or "theirs" silently drops someone's work — that is how bugs get reintroduced.
3. After resolving, the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) must be gone — grep for them before staging. Then build and run the tests. A resolved-but-untested merge is a guess.
4. Big scary conflict? `git merge --abort` / `git rebase --abort` returns you to safety with nothing lost. Then integrate in smaller steps.

## Safety and recovery

- `git status` and `git diff` before every commit — know exactly what you're recording. Review the staged diff, not your intention.
- Check `.gitignore` before the first commit: keep out `node_modules`, build artifacts, `.env`, secrets, large binaries, IDE folders. A secret committed and pushed is compromised — rotate it; scrubbing history doesn't un-leak it.
- Almost nothing is truly lost: `git reflog` finds "deleted" commits after a bad reset/rebase; `git revert` undoes a commit safely by adding an inverse (prefer it on shared history over `reset`).
- `git stash` to park work-in-progress before switching context; `git stash pop` to restore. Don't let stashes pile up unnamed.
- Prefer `git commit --amend` to fix the very last unpushed commit rather than a "fix typo" commit on top — but never amend something already pushed to a shared branch.

## Checklist before pushing

- [ ] Each commit is one logical, self-contained change that builds
- [ ] Subjects are imperative and specific; bodies explain WHY where needed
- [ ] No conflict markers anywhere; merge/rebase tested green
- [ ] No secrets, artifacts, or unrelated files staged (checked `git status`/diff)
- [ ] Shared history not force-pushed; local cleanup done before sharing
- [ ] Branch is current with main; merged branches deleted
