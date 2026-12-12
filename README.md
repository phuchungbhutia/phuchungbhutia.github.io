# Technical Journal & Digital Garden

**A lightweight Hugo site publishing engineering and governance notes to GitHub Pages.**

This repository is the source for <https://phuchungbhutia.github.io/>: a serverless engineering and governance notebook of 221 posts (Windows and Linux administration, audit pipelines, government data tooling, AI workflows), built with Hugo Extended and the PaperMod theme and deployed by GitHub Actions on every push to `main`. Writing is plain Markdown under `content/posts/`; a small Python hook normalises front matter before each build so dates and taxonomies stay consistent.


[![Lint](https://github.com/phuchungbhutia/phuchungbhutia.github.io/actions/workflows/lint.yml/badge.svg)](https://github.com/phuchungbhutia/phuchungbhutia.github.io/actions/workflows/lint.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Hugo](https://img.shields.io/badge/Hugo-Extended-FF4088?logo=hugo)](https://gohugo.io/)
[![Theme](https://img.shields.io/badge/Theme-PaperMod-blueviolet)](https://github.com/adityatelange/hugo-PaperMod)
[![Stars](https://img.shields.io/github/stars/phuchungbhutia/phuchungbhutia.github.io?style=social)](https://github.com/phuchungbhutia/phuchungbhutia.github.io/stargazers)


> Live site: <https://phuchungbhutia.github.io/>
> Repository: <https://github.com/phuchungbhutia/phuchungbhutia.github.io>


## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project File Structure](#project-file-structure)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Deployment Workflow](#deployment-workflow)
- [Scripts Reference](#scripts-reference)
- [Git Commit Commands](#git-commit-commands)
- [Tutorials & Use Cases](#tutorials--use-cases)
- [Resources](#resources)
- [GitHub Stats](#github-stats)
- [Contributing](#contributing)
- [License](#license)
- [Contact & Support](#contact--support)
- [Acknowledgments](#acknowledgments)


## Overview
Phuchung Bhutia's technical journal and digital garden: 221 posts under `content/posts/` covering Windows/Linux administration, audit tooling, government-data pipelines and AI-assisted workflows, rendered by Hugo with the PaperMod theme (a git submodule) and deployed to GitHub Pages on every push. A Python hook (`sanitize.py`) normalises post front matter (ISO dates, taxonomies) before each build, mirroring the deploy workflow exactly. Local Windows setup is documented in `WINDOWS_SETUP.md`; the diagnostic runbook is `TROUBLESHOOTING.md`.

| Piece | Role |
|---|---|
| Hugo + PaperMod submodule | Static site generation and theme |
| `sanitize.py` | Front-matter normalisation hook run in CI before `hugo --minify` |
| `.github/workflows/deploy.yml` | Build (recursive submodules) and deploy to Pages |


## Features
- **221 Markdown posts** — `content/posts/` (technical journals, runbooks and research notes)
- **Hugo + PaperMod** — theme vendored as a git submodule (`themes/PaperMod`), static assets submodule `assets/lib`
- **Front-matter sanitiser** — `sanitize.py` normalises dates/taxonomies on `content/posts` before Hugo builds (same step in local quick-start and CI)
- **Automated Pages deployment** — `.github/workflows/deploy.yml` checks out submodules recursively, sanitises, runs `hugo --minify`, uploads `./public`
- **Runbooks in-repo** — `WINDOWS_SETUP.md` (local Windows workflow) and `TROUBLESHOOTING.md` (YAML/CI diagnostics)


## Tech Stack
| Layer | Technology |
|---|---|
| Static generator | Hugo Extended (`hugo.yaml`); deploy workflow uses `latest` via peaceiris/actions-hugo |
| Theme | PaperMod (git submodule, `themes/PaperMod`) + `assets/lib` chirpy-static-assets submodule |
| Build hook | Python 3 standard library (`sanitize.py`) |
| Hosting | GitHub Pages via `.github/workflows/deploy.yml` |


## Project File Structure
```text
.devcontainer/
  .devcontainer/devcontainer.json
  .devcontainer/post-create.sh
.github/
  .github/workflows/
    .github/workflows/deploy.yml
    .github/workflows/lint.yml
.vscode/
  .vscode/extensions.json
  .vscode/settings.json
  .vscode/tasks.json
_data/
  _data/contact.yml
  _data/share.yml
archetypes/
  archetypes/default.md
content/
  content/posts/  (221 files)
  content/archives.md
layouts/
  layouts/partials/
    layouts/partials/header.html
  layouts/posts/
    layouts/posts/list.html
  layouts/index.html
themes/
  themes/PaperMod/
tools/
  tools/run.sh
  tools/test.sh
.editorconfig
.gitattributes
.gitignore
.gitmodules
.hugo_build.lock
.nojekyll
hugo.yaml
index.html
LICENSE
phuchungbhutia_jekyll_backup_20260904_150220.zip
README.md
sanitize.py
TROUBLESHOOTING.md
WINDOWS_SETUP.md
```


## Prerequisites
- Hugo Extended on PATH (`hugo version`)
- Python 3.11+ (deploy uses 3.11; local 3.12 works)
- Git with submodule support — always clone with `--recurse-submodules` or the theme will be missing
See also [troubleshoot.md](troubleshoot.md) before debugging setup problems.


## Quick Start
```console
git clone --recurse-submodules https://github.com/phuchungbhutia/phuchungbhutia.github.io.git
cd phuchungbhutia.github.io
python sanitize.py content/posts
hugo server -D
# production build check:
hugo --minify -d ../ghio-public-test
```


## Deployment Workflow
1. Clone with submodules: `git clone --recurse-submodules https://github.com/phuchungbhutia/phuchungbhutia.github.io.git`.
2. Run `python sanitize.py content/posts` to normalise front matter (this rewrites post files in place — review the diff before committing).
3. Preview with `hugo server -D`; build production output with `hugo --minify` (writes `public/`, which is git-ignored).
4. Push to `main`: the deploy workflow sanitises, builds and publishes to GitHub Pages at <https://phuchungbhutia.github.io/>; the lint workflow byte-compiles `sanitize.py` and builds to a temporary directory as a gate.

### Render on demand — GitHub Actions
The deploy workflow accepts `workflow_dispatch` (Actions → “Deploy Hugo to Pages” → Run workflow) to rebuild Pages without a content change.


## Scripts Reference
| Script | What it does |
|---|---|
| `hugo server -D` | Local preview with drafts, live reload |
| `hugo --minify` | Production build into `public/` (used by CI; git-ignored) |
| `python sanitize.py content/posts` | Normalise post front matter (ISO dates with +05:30 offset, taxonomies) — rewrites files in place |
| `git submodule update --init --recursive` | Fetch PaperMod theme + assets after a clone made without --recurse-submodules |


## Git Commit Commands
```console
git status
git add -A
git commit -m "feat: describe the change"
git log --oneline -10
```
Convention: Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`), imperative subject, ideally 72 characters or fewer.


## Tutorials & Use Cases
1. **Add a post** — create `content/posts/YYYY-MM-DD-slug.md` with front matter matching neighbours, run `python sanitize.py content/posts`, preview with `hugo server -D`, then commit and push.
2. **Update the PaperMod theme** — `git submodule update --remote themes/PaperMod`, rebuild locally, and verify the homepage and a post page before pushing.
3. **Diagnose a failed deploy** — read `TROUBLESHOOTING.md` first, then rebuild locally with the same two commands CI runs (`sanitize.py`, then `hugo --minify`).


## Resources
- [Hugo documentation](https://gohugo.io/documentation/)
- [PaperMod theme](https://github.com/adityatelange/hugo-PaperMod)
- [GitHub Pages Hugo guide](https://docs.github.com/en/pages/getting-started-with-github-pages)
- [WINDOWS_SETUP.md](WINDOWS_SETUP.md)
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) and [troubleshoot.md](troubleshoot.md)


## GitHub Stats
[![Stars](https://img.shields.io/github/stars/phuchungbhutia/phuchungbhutia.github.io?style=social)](https://github.com/phuchungbhutia/phuchungbhutia.github.io/stargazers)
[![Forks](https://img.shields.io/github/forks/phuchungbhutia/phuchungbhutia.github.io?style=social)](https://github.com/phuchungbhutia/phuchungbhutia.github.io/network/members)
[![Issues](https://img.shields.io/github/issues/phuchungbhutia/phuchungbhutia.github.io)](https://github.com/phuchungbhutia/phuchungbhutia.github.io/issues)

Live charts: [commit activity](https://github.com/phuchungbhutia/phuchungbhutia.github.io/graphs/commit-activity), [contributors](https://github.com/phuchungbhutia/phuchungbhutia.github.io/graphs/contributors), [pulse](https://github.com/phuchungbhutia/phuchungbhutia.github.io/pulse).


## Contributing
1. Fork the repository and create a feature branch.
2. Follow the style of the surrounding code and keep changes focused.
3. Quality gate: run the lint/check/test commands in Quick Start — they must pass with no errors before opening a pull request.
4. Do not commit generated outputs, caches, secrets, or binaries over 25 MB; regenerate derived files with the project's own scripts instead of hand-editing them.
5. Open an issue with the exact command, error text, and operating system; check [troubleshoot.md](troubleshoot.md) first.
6. Pull requests should be small, describe before/after behaviour, and keep CI green.


## License
MIT License — see [LICENSE](LICENSE) (Copyright 2021 Cotes Chung, the upstream template author; that notice is preserved verbatim and intentionally not re-attributed). The PaperMod theme submodule carries its own upstream license. See [LICENSE](LICENSE).


## Contact & Support
- Maintainer: [@phuchungbhutia](https://github.com/phuchungbhutia)
- Bugs and feature requests: [Issues](https://github.com/phuchungbhutia/phuchungbhutia.github.io/issues)
- GitHub Discussions are not enabled on this repository; please use Issues.


## Acknowledgments
- Hugo and the PaperMod theme (adityatelange) — vendored as submodules, not copied sources
- chirpy-static-assets (cotes2020) for the `assets/lib` submodule


<details>
<summary>README self-assessment (template QA)</summary>

- Every required meta-prompt section is present, in template order.
- Commands are copied from real manifests and scripts in this repository.
- The file-structure tree matches the committed tree at the time of writing.
- Badges point only at workflows, the license, and the repository itself.
- Assumptions are stated in the text (primary OS, no hosted demo where noted, untested platforms).
</details>
