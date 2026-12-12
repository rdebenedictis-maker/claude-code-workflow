# Plan: Private GitHub backup of the working folder and the agent configuration

**Created:** 2026-12-12 · **Status:** Done
**Request:** put the work done so far on GitHub, privately: the working folder and the agent's configuration (skills, memory, global instructions).

> A real plan, made anonymous: user names, IDs and personal paths have been replaced with generic ones.

## Goal

Two **private** repositories: one for the working folder (`~/work`), one for the agent configuration (`~/.claude`). Version history for every text file, a copy off the laptop, and a one-command update. It is also the base for a later public showcase, which will be a separate, new repository.

## Context

- `~/work`: about 80 MB without one third-party repository (3.1 GB, already on GitHub, with its own `.git`); 921 files; nothing above 20 MB. Not inside any cloud-synced folder.
- Inside it: browser automation logs with screenshots of logged-in pages (`.playwright-mcp/`), local permission settings, a plugin token file, `.DS_Store`, three `__pycache__` folders, Google Drive placeholders (`.gdoc`, links only).
- `~/.claude`: global instructions, settings, skills (own ones plus a folder synced automatically by the app and a third-party clone with its own `.git`), memory. **Also** credentials, session transcripts, caches.
- The finished book files live in a cloud-synced Documents folder (281 MB, mostly binaries, some files online-only).
- git installed but not configured; `gh` not installed; Homebrew available. The GitHub account exists.

## Decisions

1. **Two repositories, not one**: editorial work and tool configuration change at different rhythms and will have different fates in the public phase.
2. **git directly in the live folders, no copies**: nothing to keep in sync. For `~/.claude` an **allow-list** `.gitignore` (ignore everything, then re-admit named paths), so credentials, transcripts and caches can never get in, even when new files appear.
3. **GitHub's noreply e-mail** as git identity: the personal address never ends up in commit metadata.
4. **Third-party repositories excluded** (already on GitHub, with their own `.git`), and so is the app-synced skills folder.
5. **Browser logs, local permissions and token files excluded**.
6. **The cloud-synced book folder stays out for now**: a git repository inside a syncing folder is a known way to corrupt it, and the content is mostly binaries already covered by the cloud and by local backups.
7. **HTTPS with `gh` as credential helper**: no SSH keys to create and guard.
8. *(review)* **Updates on request**, not scheduled: a daily job can come once the manual flow is tested.
9. *(review)* **The temp folder is included**: it holds working tools that have no other home yet.

## Steps

### Step 1: Install gh
- `brew install gh`
**Check:** `gh --version` prints a version.

### Step 2: Log in to GitHub (the person does this)
- `gh auth login --hostname github.com --git-protocol https --web`, code confirmed in the browser.
- `gh auth setup-git`
**Check:** `gh auth status` shows the account and the `repo` scope.

### Step 3: git identity
- `git config --global user.name`, `user.email` (noreply address from `gh api user`), `init.defaultBranch main`.
**Check:** `git config --global --list` shows the noreply address.

### Step 4: Working folder repository (local)
- `.gitignore` with the exclusions above; short `README.md`; `git init`; `git add -A`.
**Check:** about 900 files staged; `git ls-files | grep -E 'playwright|settings.local|token|\.gdoc$'` is empty; largest file under 50 MB.

### Step 5: Configuration repository (local)
- Allow-list `.gitignore`: only `CLAUDE.md`, `settings.json`, `skills/` (minus synced and third-party folders), `projects/<project>/memory/`.
- `git init`; `git add -A`.
**Check:** top-level entries are only those five; no `.jsonl`, credentials or session files staged.

### Step 6: Secret scan
- `git grep --cached` for token patterns (`ghp_`, `github_pat_`, `sk-ant-`, `AKIA…`, `AIza…`, private keys, `password =`), in both repositories.
**Check:** every hit explained; real secrets removed **before** any commit.

### Step 7: First commit, private remotes
- Commit; `gh repo create <name> --private --source=<folder> --remote=origin --push` for each.
**Check:** `gh repo view` says `PRIVATE`; file count on the server equals `git ls-files | wc -l`.

### Step 8: Update script
- `backup.sh`: for each repository, add, commit with a timestamp if anything changed, push; refuse files above 50 MB.
**Check:** right after Step 7 it reports "no changes" for both.

### Step 9: Memory
- A reference memory: what is where, what is excluded, how to update.
**Check:** the script commits and pushes that change.

## Open questions

None left (both answered in review: see Decisions 8 and 9).

## Success criteria

1. Two private repositories exist, first commit pushed.
2. Nothing sensitive or third-party inside (verified with `git ls-files` and `git grep`).
3. One command updates both, tested on a real change.

## Execution record

**Done:** 2026-12-12

### What was done

`gh` installed and authenticated; noreply identity set. Working folder: 847 files, 78 MB. Configuration: 255 files, 7 MB. Server file counts equal local ones; both repositories private. Secret scan: no secrets (only the word "password" in prose). Update script tested three times: first run committed itself, second run "no changes", third run pushed the memory update.

### Where reality differed from the plan

1. **Order of steps**: Steps 4-6 (local preparation and scan) ran while waiting for the person to log in; commits and pushes only after Step 3, as planned.
2. **An extra scope requested at login**, so a later step did not need a second browser confirmation.
3. **A system trash folder excluded** from the configuration repository: found during staging, it held deleted skills managed by the app. Not foreseen in the plan.
4. **The first login code expired** (15 minutes); the login was restarted with a new code.
