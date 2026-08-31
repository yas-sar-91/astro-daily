# Cross-Platform Setup: Windows ↔ Omarchy

One source of truth for every kind of file, available on both operating systems.
Windows and Omarchy are dual-booted (never running at the same time), so
everything syncs through the cloud: **git/GitHub** for text that deserves
version history, **Dropbox** for everything else.

## The architecture

| What | Where it lives | How it syncs |
|---|---|---|
| App code (`astro-daily`, future projects) | GitHub (existing repos) | `git push` / `git pull` |
| Novel — *Diverging Paths* | GitHub, private repo `diverging-paths` | `git push` / `git pull` |
| Claude workspace (skills, memory, project folders, CLAUDE.md) | GitHub, private repo `claude-workspace` | `git push` / `git pull` |
| Shorts channel media | Dropbox | automatic background sync |
| Resume / job search docs | Dropbox | automatic background sync |
| Misc files | Dropbox | automatic background sync |

Rule of thumb: **text goes in git, media goes in Dropbox.** Anything binary or
over ~10 MB (video, renders, audio) belongs in Dropbox, even if it's part of a
project whose text lives in git.

Dropbox is confirmed officially supported on Omarchy — it has a built-in
installer (Omarchy menu → Install → Service → Dropbox) and a tray icon, per the
Omarchy manual. No need to switch to Google Drive.

---

## Phase 1 — Windows (do this first)

Windows is the live, authoritative copy. Push everything from the source;
pull it on Omarchy. Don't read the Windows drives cold from Linux.

### 1.0 Create the two private repos (~1 minute, in a browser)

Claude's remote session couldn't create these (GitHub app is scoped to
`astro-daily` only), so create them by hand at <https://github.com/new>,
logged in as `yas-sar-91`:

- `diverging-paths` — **Private**, do **not** initialize with a README
- `claude-workspace` — **Private**, do **not** initialize with a README

(Leaving them empty matters: you'll push existing folders into them, and an
auto-generated README creates a conflicting history.)

If Claude on Windows has the `gh` CLI, it can do this instead:
`gh repo create diverging-paths --private` and
`gh repo create claude-workspace --private`.

### 1.1 App repo

In the `astro-daily` folder: commit anything uncommitted and push **all**
branches (`git push --all origin`). As of 2026-08-31, GitHub only has `main`
with the Aug 26 "Terms of Use" commit — if you have newer work locally, it
hasn't been pushed yet. Repeat for any other code projects.

### 1.2 Novel → `diverging-paths`

In the novel folder: `git init`, commit everything, then:

```
git remote add origin git@github.com:yas-sar-91/diverging-paths.git
git push -u origin main
```

If the folder contains large media (cover art drafts, audio), move those to
Dropbox and keep the repo prose + notes.

### 1.3 Claude workspace → `claude-workspace`

Goal: your skills, global CLAUDE.md, project memory/handoff files, and
workspace folders (About Me, projects/, outputs/) become one repo both OSes
share.

First, inventory what's actually local: check `~/.claude/skills/` (that's
`C:\Users\<you>\.claude\skills\`). Skills managed through your claude.ai
account follow your login automatically and don't need syncing; anything
that exists as local files goes in the repo.

Assemble a folder (e.g. `C:\Users\<you>\claude-workspace\`) containing:

- `skills/` — your local custom skills
- `CLAUDE.md` — your global memory file (`~/.claude/CLAUDE.md`)
- your workspace folders: `About Me/`, `projects/`, `outputs/` (text only —
  media outputs go to Dropbox)

Then link the live locations to the repo copies so there's only one source of
truth (no admin needed for junctions):

```
mklink /J "%USERPROFILE%\.claude\skills" "%USERPROFILE%\claude-workspace\skills"
```

Add a `.gitignore` that excludes anything machine-specific if it sneaks in:
`settings.local.json`, `.credentials.json`, caches. **Never commit
credentials.** Commit and push to `git@github.com:yas-sar-91/claude-workspace.git`.

### 1.4 Dropbox

Install/verify Dropbox on Windows. Move (not copy) shorts channel media,
resume & job search docs, and misc files into the Dropbox folder. Wait until
it says **"Up to date"** — not "syncing" — before considering this done.

### 1.5 Dual-boot hygiene (recommended)

Disable Windows **Fast Startup** (Control Panel → Power Options → Choose what
the power buttons do → uncheck "Turn on fast startup"). It leaves NTFS in a
hibernated state that Linux can't mount cleanly, which matters any time
Omarchy needs to read the Windows drives.

---

## Phase 2 — Omarchy (after Phase 1 is fully done)

### 2.1 GitHub SSH key

```
ssh-keygen -t ed25519 -C "yas.sarwar.work@gmail.com"
cat ~/.ssh/id_ed25519.pub
```

Add the public key at <https://github.com/settings/keys>, then verify with
`ssh -T git@github.com`.

### 2.2 Clone everything

```
git clone git@github.com:yas-sar-91/astro-daily.git
git clone git@github.com:yas-sar-91/diverging-paths.git
git clone git@github.com:yas-sar-91/claude-workspace.git
```

### 2.3 Wire the workspace into Claude Code

```
ln -s ~/claude-workspace/skills ~/.claude/skills
ln -s ~/claude-workspace/CLAUDE.md ~/.claude/CLAUDE.md
```

(If `~/.claude/skills` already exists, merge/remove it first.)

### 2.4 Dropbox

Omarchy menu → **Install → Service → Dropbox**. Once running, hover the tray
(top-right of the bar), right-click the Dropbox icon, sign in, and let it
finish the initial download. Your shorts media, resume docs, and misc files
appear in `~/Dropbox`.

### 2.5 Verify

- `claude` starts and your skills load
- both repos pull cleanly
- Dropbox shows up to date

---

## Daily workflow (both OSes)

1. **Before shutting down to switch OS:** commit & push all repos you touched;
   glance at Dropbox — let it finish syncing.
2. **After booting the other OS:** `git pull` in any repo you're about to work
   in. Dropbox catches up on its own.
3. Never put a git repo *inside* the Dropbox folder — the two sync mechanisms
   fight and corrupt `.git`.
4. If you forget to push and boot the other OS: don't recreate the work; boot
   back and push. Git will merge honestly; duplicated effort won't.
