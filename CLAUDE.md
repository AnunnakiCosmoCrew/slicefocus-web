# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Public showcase site for SliceFocus (slicefocus.app): plain HTML and one stylesheet at the repo root, no build step, served by GitHub Pages. See [README.md](README.md) for the file map.

## Accessibility

Canonical text: luvita-docs ADR 0011 §5.1.

- **Surface and standard:** browser, WCAG 2.2 Level AA; semantic landmarks, a skip link, visible focus, `prefers-reduced-motion`, `prefers-color-scheme`, `lang` on `<html>`.
- **Automated check and where it runs:** `AnunnakiCosmoCrew/project-templates/actions/a11y-check` (axe-core at WCAG 2.2 AA, serious and critical violations fail) in `.github/workflows/ci.yml`, job "Accessibility check", on every PR. It serves the repo root and tests every `.html` page. Exceptions go in `.a11y-allow.json` at the repo root, each with a reason; never add one to get green.
- **Manual pass per release:** keyboard-only walk of the home page and one moment page (skip link first and lands in `main`, every control reachable with a visible ring); VoiceOver on macOS for a release that changes a main task.
- **Colour token file:** `:root` in `styles.css` (the focus ring and skip link use `--accent`, `--btn`, `--btn-fg`). Swap to the vendored `cosmocrew-web/packages/design` build when it ships (ADR 0011 §5.2).
- **Last manual pass:** 2026-11-10, keyboard only in Chrome on macOS (home and `/pomodoro/`: the skip link is the first Tab stop and moves focus to `main`; the header button, footer links and App Store badge show the focus ring). axe-core 4.14.0 at WCAG 2.2 AA found no violations on all nine pages in light and dark mode (the footer note had needed its opacity removed to reach 4.5:1). VoiceOver pass: not done yet.

Definition of Done for any UI change:

- The automated check is green in required CI.
- Text keeps 4.5:1 contrast (3:1 for large text and UI components).
- A release that changes a main task updates **Last manual pass** above, or says in the PR body under `Not verified` that the pass is still owed.
- Every new page has the skip link as the first element in `<body>` (`<a class="skip-link" href="#main">`) and `<main id="main" tabindex="-1">`.
- No hard-coded colours outside the `:root` token block in `styles.css`.

## Production does not depend on a local machine

The founder's rule for every Luvita repository (2026-12-12): production is as independent of any
local environment as it can be. It is the Twelve-Factor App approach (all twelve factors, listed at
the end of this section) plus infrastructure as code.

Apply each point where it fits this repository. A static site, a library or an app that runs on
the user's own device has no live server, but its build and release still come from CI. Where a
point clashes with an older rule in this file, this section states the goal and the older rule
states today's setup: work towards the goal and don't break today's setup.

- Nothing that runs live needs the founder's Mac, an agent's workspace, or a file that only one
  machine holds.
- Build, test and deploy from the repository through CI (GitHub Actions). A deploy by hand from a
  laptop is the emergency path only, and each use is written down in the release's issue.
- Build once (a container image, or the stack's own artifact) and run that same build in every
  environment. Environments differ only in settings, never in code paths.
- Settings and secrets come from the environment and the hosting platform's secret store (Azure
  Key Vault on Azure, Secret Manager on Google Cloud, the platform's own secrets elsewhere), never
  from a file on one machine. Nothing secret is committed or logged.
- Cloud resources are created and changed from code kept in the repository (Bicep, Terraform or a
  script that is safe to run twice), not by hand in the portal. A step that still has to be done by
  hand is written down in the repository.
- Local development stays easy and is a copy of production for development, never a part of it.
- Where this repository still needs the founder's Mac today (a scheduled job, a token, a deploy by
  hand), that is a known gap, not the model: keep it working, add nothing new that needs it, and
  move it to CI when work touches it.
- A pull request that adds a step only one machine can do (a deploy or release by hand, a setting
  or secret in a local file, a path on one machine, a scheduled job on the Mac) says why in its
  body. The review treats a missing reason as a finding.

### The twelve factors here

All twelve Twelve-Factor rules, one line each for this repository. Where a line above already
says it, the list points there. This is a static site on GitHub Pages with no server of its own,
so the server factors say what holds here instead.

1. **Codebase:** this repository is the one codebase of the slicefocus.app site. The one
   exception is media: the hero video is a build output of `tool/videos/hero/compose.sh` in
   `SliceFocusFE`, committed here as files (README). Source code from another repository is moved
   or published as a package, never copied by hand.
2. **Dependencies:** there is no build step and no package manifest. The actions in
   `.github/workflows/ci.yml` are pinned to commit SHAs; `claude-review.yml` still uses floating
   tags (a known gap). Nothing is assumed from the Mac.
3. **Config:** the site has no secrets; its one setting, the custom domain `slicefocus.app`, is
   the committed `CNAME` file.
4. **Backing services:** none; the App Store listing is a link, and GitHub Pages serves the files.
5. **Build, release, run:** no build step: a merge to `main` is the release, and GitHub Pages
   serves that commit's files as they are (`.nojekyll`). The content changes only by a merge to
   `main`; the Pages settings and DNS are set by hand (README, "Before going public").
6. **Processes:** not a server here: the pages are static files and keep no state.
7. **Port binding:** not a server here: GitHub Pages serves the site at `slicefocus.app`.
8. **Concurrency:** not a server here: GitHub Pages carries the load.
9. **Disposability:** not a server here: every page is a static file, so any Pages server can
   serve it at any time.
10. **Dev/prod parity:** a local run serves the same files from the repository root that Pages
    serves, as the CI accessibility check in `ci.yml` does.
11. **Logs:** not a server here: the site keeps no logs, and the accessibility check's output is
    in its Actions run.
12. **Admin processes:** one-off tasks (a new page, a new video, an accessibility exception in
    `.a11y-allow.json`) are commits through a pull request and CI, never an edit on the live site.
