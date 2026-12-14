# Procedure: replace the university email in Git history with the GitHub noreply address

**Status: prepared, NOT executed.** Run it only after the student approves. Nothing below has been run.

## Why

Every commit records the student's university address as author, and all but the first also record it as committer (37 commits at the 2026-12-14 finalization, before this edit); the first commit was made on GitHub's website, with `noreply@github.com` as committer. On a public repository, anyone can read these addresses with `git log`. GitHub's noreply address hides the personal address and still links the commits to the account.

## What it changes (read before deciding)

1. **Every commit hash changes.** A commit's hash covers its author and committer fields. Hashes quoted in project records will then point to commits that no longer exist on the remote: `ai-usage-log.md`, `research/decision-log.md`, the verification reports, `PROJECT_CONTEXT.md` and `assignment/assignment-compliance.md`. The records will still describe the right work, but anyone looking up those hashes will not find them. Step 6 adds a mapping table so they can be traced.
2. **The remote must be force-pushed.** This replaces GitHub's history with the rewritten history. Clones made earlier will no longer match it and must be re-cloned; a `git pull` in an old clone would merge the two histories.
3. **Dates, messages, files and the number of commits do not change.** The milestone-by-milestone commit history the assignment asks for is preserved.
4. **Old commits may stay cached on GitHub for a while.** Someone who already has an old hash can sometimes still open it. The repository is private and has no forks or pull requests, so in practice the old addresses were never public. This is the main reason to do the rewrite **before** the repository is made public.
5. **It undoes easily from the backup** (Step 1) until the backup is deleted.
6. **Templates.** If the repository was created with "Use this template", the "generated from" label is repository metadata, not commit history, so the rewrite does not affect it.

## Inputs the student supplies

- `NOREPLY`: the exact noreply address from GitHub → Settings → Emails, shown under "Keep my email addresses private". It has the form `<numeric-id>+Terishap25@users.noreply.github.com`. Copy it exactly; do not construct it.
- `OLD`: the university address now in the commits.

## Steps

All commands run from the repository folder, `~/CaseStudy/eli-lilly-dt-case-study`, unless stated otherwise.

**0. Preconditions.** The working tree must be clean and match GitHub:
```sh
git status --short            # must print nothing
git fetch origin && git status -sb   # must show "## main...origin/main" with no ahead/behind
```

**1. Private backups, stored outside the repository and never pushed anywhere:**
```sh
mkdir -p ~/CaseStudy/backups
git clone --mirror . ~/CaseStudy/backups/eli-lilly-dt-case-study-pre-rewrite.git
git bundle create ~/CaseStudy/backups/eli-lilly-pre-rewrite.bundle --all
git bundle verify ~/CaseStudy/backups/eli-lilly-pre-rewrite.bundle
git log --format='%H %s' > ~/CaseStudy/backups/old-hashes.txt
git rev-parse 'HEAD^{tree}' > ~/CaseStudy/backups/old-tree.txt
```
Git-ignored files are **not** in a clone or bundle: `assignment/`, `sources/_restricted/` and `.env`, for example. The rewrite does not touch them, but copy the whole folder too if you want a complete snapshot:
```sh
cp -R ~/CaseStudy/eli-lilly-dt-case-study ~/CaseStudy/backups/eli-lilly-folder-copy
```

**2. Rewrite author and committer addresses.**

*Preferred: `git filter-repo`.* Install it first with `brew install git-filter-repo` or `python3 -m pip install --user git-filter-repo`.
```sh
printf 'Terishap25 <NOREPLY> <OLD>\n' > ~/CaseStudy/backups/mailmap.txt   # fill in NOREPLY and OLD
git filter-repo --mailmap ~/CaseStudy/backups/mailmap.txt
```
`filter-repo` deliberately removes the `origin` remote. Restore it afterwards:
```sh
git remote add origin https://github.com/Terishap25/eli-lilly-dt-case-study.git
```

*Fallback: `git filter-branch`.* It is built into git and needs nothing installed, but it is deprecated and slower. It is fine for 23 commits.
```sh
OLD='OLD' NEW='NOREPLY' git filter-branch --env-filter '
if [ "$GIT_AUTHOR_EMAIL" = "$OLD" ]; then export GIT_AUTHOR_EMAIL="$NEW"; export GIT_AUTHOR_NAME="Terishap25"; fi
if [ "$GIT_COMMITTER_EMAIL" = "$OLD" ]; then export GIT_COMMITTER_EMAIL="$NEW"; export GIT_COMMITTER_NAME="Terishap25"; fi
' --tag-name-filter cat -- --all
```
Set the name to the one you want public. To keep the current name, remove the `_NAME` exports.

**3. Check before pushing.** The first command must not print the university address. The second must print the same count as before, 23. The third must print the same tree hash as `old-tree.txt`, which proves the files are byte-for-byte unchanged.
```sh
git log --all --format='%ae %ce' | sort | uniq -c
git rev-list --count HEAD
git rev-parse 'HEAD^{tree}'; cat ~/CaseStudy/backups/old-tree.txt
```

**4. Stop future leaks.** Use the noreply address for new commits, and turn on GitHub's push protection:
```sh
git config user.email 'NOREPLY'
```
On GitHub, under Settings → Emails, tick "Keep my email addresses private" and "Block command line pushes that expose my email".

**5. Force-push.** `--force-with-lease` refuses to push if GitHub changed after Step 0.
```sh
git push --force-with-lease origin main
```
If `filter-repo` removed the upstream tracking, use `git push --force-with-lease -u origin main` instead.

**6. Record it.**
- Write `git log --format='%H %s' > ~/CaseStudy/backups/new-hashes.txt`.
- Add a short old-hash → new-hash table to `research/decision-log.md`. Match the hashes by commit message; the messages are unchanged.
- Note the rewrite in `ai-usage-log.md`.
- Commit the record.

**7. Undo, if needed.** Before the backups are deleted, the old history can be restored:
```sh
git fetch ~/CaseStudy/backups/eli-lilly-pre-rewrite.bundle 'refs/heads/*:refs/remotes/backup/*'
git reset --hard backup/main && git push --force-with-lease origin main
```

## Not covered

- Published source files contain email addresses of authors and press contacts. They are part of the published documents and are not personal data of the student. They are not changed.
- GitHub's cache of the old commits. If that matters, GitHub Support can purge it on request.
