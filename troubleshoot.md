# Troubleshooting — Technical Journal & Digital Garden

Every problem hit while building or running Technical Journal & Digital Garden, with cause and the fix that shipped. Read this before debugging — most traps are environment-specific and repeat.

## 1. Setup & environment

### 1.1 UTF-8 BOM in `hugo.yaml`, workflow files and `sanitize.py`
- **Problem:** Problem: several committed files start with bytes `ï»¿` (UTF-8 BOM). Strict YAML/JSON parsers and some editors choke or show mojibake, even though Hugo, GitHub Actions and CPython currently tolerate it (deploys are green).
- **Cause:** Cause: files were saved by Windows editors defaulting to “UTF-8 with BOM”.
- **Fix:** Fix: when next editing these files, save as UTF-8 without BOM. Do not mass-rewrite: the deployed toolchain tolerates the BOM, and churn across 221 posts would bury real changes.

### 1.2 Absolute paths inside posts look like leaked machine paths
- **Problem:** Problem: posts contain strings such as `C:\Users\<User>\...` and `C:\Users\$env:USERNAME\...`.
- **Cause:** Cause: intentional placeholders in tutorials (`<User>`, `<user>`, `$env:USERNAME`) — no real username or secret is committed.
- **Fix:** Fix: none required; keep placeholders in examples and never paste a real `C:\Users\<realname>\` path into a post.

## 3. Build & typecheck

### 3.1 Build fails with missing theme after a plain clone
- **Problem:** Problem: `hugo` errors about PaperMod layouts/partials not found on a fresh clone.
- **Cause:** Cause: `themes/PaperMod` (and `assets/lib`) are git submodules; a plain `git clone` leaves empty directories.
- **Fix:** Fix: clone with `git clone --recurse-submodules https://github.com/phuchungbhutia/phuchungbhutia.github.io.git`, or run `git submodule update --init --recursive` in an existing clone. CI checks out with `submodules: recursive`.

## 7. Publishing & repo

### 7.2 `.hugo_build.lock` and a local backup zip were tracked
- **Problem:** Problem: the Hugo build lockfile and `phuchungbhutia_jekyll_backup_20260904_150220.zip` (a local archive) sat in git history.
- **Cause:** Cause: inherited template `.gitignore` did not cover Hugo outputs or backup zips, and both files were committed once.
- **Fix:** Fix: untracked both (`git rm --cached`), rewrote `.gitignore` for Hugo (`public/`, `resources/`, `.hugo_build.lock`) and root-anchored the backup-zip pattern; legacy Jekyll entries remain harmless.

### 7.3 Template `.gitignore` ignored `package-lock.json` and duplicated entries
- **Problem:** Problem: the inherited Chirpy/Jekyll ignore file banned lockfiles (a future Node toolchain would lose reproducibility) and listed `.DS_Store`/`Thumbs.db` twice.
- **Cause:** Cause: template leftovers from the site's Jekyll era.
- **Fix:** Fix: replaced with a Hugo-first `.gitignore`; if a Node toolchain is ever added, commit its lockfile instead of ignoring it.

---
*Last updated 2026-12-12 alongside the githubfixer repair pass. Add an entry whenever a problem costs more than 15 minutes to diagnose.*
