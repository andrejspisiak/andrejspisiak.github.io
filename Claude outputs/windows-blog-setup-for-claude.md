# Blog setup: context and Windows replication guide (for Claude)

> Private working notes. Contains account names and SSH layout. Do NOT commit this file to the public blog repo
> (if you keep it in the repo folder, add its name to `.git/info/exclude`).

## 0. How to use this file

You are helping **Andrej** (informal tone is fine) set up the blog workflow on a **Windows machine**.
Everything below was built on his Mac on 2026-09-18/19, and the repo state was re-verified on 2026-11-26.

**Ask him first, before doing anything:**
1. Goal: (A) keep working on the **existing** blog from Windows (clone it), or (B) build a **second, separate** site from scratch? Default assumption: A.
2. Which GitHub identity/identities will be used on this Windows machine: personal only (`andrejspisiak`), or also the work account (`aspisiaksynergie`)?
3. Terminal: PowerShell or Git Bash? (Commands below are PowerShell unless marked.)

**Working style that went well on the Mac:**
- One short chunk of steps at a time. He pastes terminal output back; read it closely. Most problems below were diagnosed from a single line of output.
- Verify instead of assuming (`git remote -v`, `ssh -T ...`, `git branch -a`).
- `git push` to `main` = public deploy. Let him push (or confirm first). No force-push, no deleting repos/branches unless he asks.
- Never copy a private SSH key between machines. Generate a new key on the Windows machine.
- He is comfortable using VS Code Source Control (the "+" = `git add`, Commit = `git commit`, Sync = `git push`).

---

## 1. What exists today (verified)

| Item | Value |
|---|---|
| Live site | https://andrejspisiak.github.io/ |
| Repo | `andrejspisiak/andrejspisiak.github.io` (public). Repo name must equal `<username>.github.io` exactly. |
| Branch | `main` only (a stale `master` was deleted locally and on GitHub). Default branch = `main`. |
| Generator | Hugo **extended**. CI pins `HUGO_VERSION: 0.161.1`. |
| Theme | PaperMod as a **git submodule** at `themes/PaperMod` (`.gitmodules` url: `https://github.com/adityatelange/hugo-PaperMod.git`). PaperMod needs Hugo >= 0.146.0. |
| Hosting | GitHub Pages, Source = **GitHub Actions** |
| Deploy | `.github/workflows/hugo.yml`, triggers on push to `main` and manually (`workflow_dispatch`) |
| Content | `content/posts/hello-world.md`, `content/posts/building-this-blog.md` |
| Site title | Still the placeholder "My Blog" |

`hugo.toml` (verified):
```toml
baseURL = "https://andrejspisiak.github.io/"
title = "My Blog"
theme = "PaperMod"

[pagination]
  pagerSize = 10

[params]
  defaultTheme = "auto"
  ShowReadingTime = true
  ShowShareButtons = true
  ShowPostNavLinks = true
  ShowToc = true
```

`.gitignore` (verified): `.DS_Store`, `.hugo_build.lock`, `public/`

Workflow shape (full file lives in the repo, so it comes with a clone; do not retype it): job `build` (ubuntu-latest) installs
Hugo extended from the `.deb` release, checks out with `submodules: recursive`, runs `configure-pages@v4`, builds with
`hugo --gc --minify --baseURL "${{ steps.pages.outputs.base_url }}/"`, uploads `./public` via `upload-pages-artifact@v3`;
job `deploy` uses `deploy-pages@v4` in environment `github-pages`.

Posting loop: `hugo new posts/<slug>.md` -> edit -> set `draft: false` -> commit -> push -> Action deploys in ~1-2 min.
Front matter used: `title`, `date` (with timezone offset, Europe/Bratislava), `draft`, `tags`.

---

## 2. Identities (the part that caused the most trouble)

- Two GitHub accounts: **`andrejspisiak`** (personal, owns the blog) and **`aspisiaksynergie`** (work).
- On the Mac, SSH picks the account by **host alias** in `~/.ssh/config`:
  ```
  # Work account (aspisiaksynergie), default
  Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

  # Personal account (andrejspisiak)
  Host github.com-andrejspisiak
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_andrejspisiak
    IdentitiesOnly yes
  ```
- Blog remote on the Mac: `git@github.com-andrejspisiak:andrejspisiak/andrejspisiak.github.io.git`.
  **The alias is part of the URL.** A clone made with this URL only works on a machine that defines the same alias.
- Commit identity is set **per repo** (no `--global`): `user.name` = "Andrej Spišiak" (verified). The commit email is his
  personal one; ask him, don't guess.
- Classic failure: `ERROR: Repository not found` on push = SSH authenticated as the *wrong account* (GitHub says "not found"
  instead of "denied"). Diagnose with `ssh -T git@github.com-andrejspisiak`; it must answer `Hi andrejspisiak!`.

---

## 3. Path A: use the existing blog from Windows

1. **Install** (PowerShell; reopen the terminal afterwards):
   ```powershell
   winget install Git.Git
   winget install Hugo.Hugo.Extended
   winget install Microsoft.VisualStudioCode   # optional
   git --version; hugo version   # hugo must say "+extended" and be >= 0.146.0
   ```
2. **New SSH key on this machine** (do not copy the Mac's key). The comment helps him tell the keys apart in GitHub:
   ```powershell
   mkdir $env:USERPROFILE\.ssh -ErrorAction SilentlyContinue
   ssh-keygen -t ed25519 -C "andrejspisiak-github-windows" -f $env:USERPROFILE\.ssh\id_ed25519_andrejspisiak
   ```
   If `ssh-keygen` is missing: enable the "OpenSSH Client" optional Windows feature, or use Git Bash.
3. **ssh-agent** (admin PowerShell once), then add the key:
   ```powershell
   Set-Service ssh-agent -StartupType Automatic; Start-Service ssh-agent
   ssh-add $env:USERPROFILE\.ssh\id_ed25519_andrejspisiak
   ```
   (`ssh-add --apple-use-keychain` from the Mac guide does not exist on Windows.) If Git keeps ignoring the agent, Git for
   Windows may be using its own bundled ssh; either choose "Use external OpenSSH" in the Git installer or run
   `git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"`. Not tested here.
4. **Register the public key** on the *personal* account:
   ```powershell
   Get-Content $env:USERPROFILE\.ssh\id_ed25519_andrejspisiak.pub | Set-Clipboard
   ```
   GitHub, logged in as `andrejspisiak` (private window is easiest) -> Settings -> SSH and GPG keys -> New SSH key
   (title e.g. "Windows PC").
5. **Create `%USERPROFILE%\.ssh\config`** (no extension; Notepad likes to save `config.txt`) with the
   `Host github.com-andrejspisiak` block from section 2. If the work account is also needed here, repeat steps 2-4 with a second
   key for `aspisiaksynergie` and add the default `Host github.com` block.
6. **Test:** `ssh -T git@github.com-andrejspisiak` -> expect `Hi andrejspisiak! You've successfully authenticated...`
7. **Clone with submodules:**
   ```powershell
   git clone --recurse-submodules git@github.com-andrejspisiak:andrejspisiak/andrejspisiak.github.io.git
   cd andrejspisiak.github.io
   # forgot --recurse-submodules?  git submodule update --init --recursive
   ```
8. **Per-repo identity** (no `--global`; ask him for the email):
   ```powershell
   git config user.name "Andrej Spišiak"
   git config user.email "<his personal commit email>"
   ```
9. **Check it works:** `hugo server -D` -> http://localhost:1313 shows PaperMod; `git status` is clean.
10. **Line endings:** Git for Windows defaults to `core.autocrlf=true`; "LF will be replaced by CRLF" warnings are harmless.
    If they annoy him, add a `.gitattributes` with `* text=auto`. Untested here (the Mac never had this issue).

*Simpler alternative if only the personal account is ever used on this PC:* HTTPS + Git Credential Manager (bundled with Git for
Windows) and a plain `https://github.com/andrejspisiak/andrejspisiak.github.io.git` remote; it opens a browser sign-in on the first
push. Remotes are per clone, so this doesn't affect the Mac.

---

## 4. Path B: build a second site from scratch (same recipe)

```powershell
hugo new site my-blog; cd my-blog
git init -b main                       # start on main (the Mac setup got tangled with master vs main)
git remote add origin git@github.com-<alias>:<user>/<user>.github.io.git
git submodule add --depth=1 https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod
```
- Use `git submodule add`, **not** `git clone` into `themes/`. Cloning gives "adding embedded git repository" and a broken theme for anyone else.
- Edit `hugo.toml` as in section 1 (set the correct `baseURL`; use `[pagination] pagerSize`, **not** the removed `paginate` key).
- Copy `.github/workflows/hugo.yml` from the existing repo (known good). Bump `HUGO_VERSION` if a newer Hugo is wanted.
  Create the folder with `mkdir .github\workflows` or VS Code. (Explorer's "New folder" may refuse dot-names; Finder on the Mac
  flatly did.)
- Add `.gitignore`: `public/`, `.hugo_build.lock` (and `.DS_Store` only matters on macOS).
- First post: `hugo new posts/hello-world.md`, set `draft: false`.
- `git add .` -> `git commit` -> `git push -u origin main`.

---

## 5. GitHub-side checklist (needed on every new repo; none of it travels with a clone)

- Repo name is exactly `<username>.github.io` (user site at the root domain). Any other name gives `user.github.io/<repo>/`.
- Settings -> Pages -> Source = **GitHub Actions** (not "Deploy from a branch").
- Settings -> Environments -> `github-pages` -> deployment branches must allow `main`. New repos often default narrow and fail with
  *"Branch main is not allowed to deploy to github-pages due to environment protection rules."* After fixing, use Actions ->
  "Re-run all jobs".
- Default branch = `main`.
- Push once and watch the Actions tab; green run -> site live within a minute or two.

---

## 6. Gotchas we already hit (in order)

1. **Repo named `andrejspisiak` instead of `andrejspisiak.github.io`:** pushes fine, never serves as the user site. Rename fixes it.
2. **"Repository not found" on push:** wrong account's SSH key, not a missing repo. Fixed with per-account key plus host alias.
3. **Embedded repo warning** on `git add .`: theme folder wasn't a registered submodule (see section 4).
4. **No workflow runs at all:** workflow triggered on `main` while the pushed branch was `master`. Rename branch or change the trigger.
5. **Build failed: "hugo v0.146.0 or greater is required for hugo-PaperMod":** Hugo pin was 0.140.0; bumped to 0.161.1. The same
   run warned that `paginate` is removed in Hugo 0.141+, hence `[pagination] pagerSize`. The real error is a few lines *inside* the failed
   step, not in the summary annotations (the Node 20 deprecation and Ubuntu 26 notices are noise).
6. **Deploy blocked by environment protection rules** (see section 5).
7. **Stale `master`** survived the rename locally and on GitHub; checked for unique commits, then deleted on both sides.
8. **`public/` was committed once** and then untracked and gitignored. Never commit build output; CI builds it.
9. Hugo skips posts whose `date` is in the future (relative to build time). If a new post doesn't show up, check the date and timezone offset first.

---

## 7. Not done / open items (don't assume these exist)

- **`aindriu` nickname site:** only discussed. Idea was a separate account (`aindriu`, using a plus-address email like `name+aindriu@...`
  because one email address can only belong to one GitHub account) with either a one-off push to `aindriu/aindriu.github.io` or a
  one-way mirror job in the workflow using a fine-grained token stored as a repo secret. Nothing was created. Ask before building.
- No custom domain. Site title is still "My Blog". No PaperMod extras (search, social icons, cover images, comments).
- Local Hugo version on the Mac was not checked; CI is the source of truth for the version (0.161.1).

---

## 8. Final verification on the Windows machine

- [ ] `hugo version` shows `+extended`, >= 0.146.0
- [ ] `ssh -T git@github.com-andrejspisiak` greets `andrejspisiak`
- [ ] `git remote -v` shows the alias URL (or HTTPS if he chose the credential-manager route)
- [ ] `git branch -a` shows only `main` and `origin/main`
- [ ] `themes/PaperMod` is populated (submodule initialised)
- [ ] `hugo server -D` renders the site locally
- [ ] A small test post (or an edit to an existing one) pushed from Windows goes green in Actions and appears on the live site
