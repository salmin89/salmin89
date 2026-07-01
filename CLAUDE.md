# CLAUDE.md

Guidance for Claude Code (and other AI assistants) working in this repository.

## What this repo is

`salmin89/salmin89` is a personal GitHub Pages site. Because the repo name matches
the GitHub username, GitHub serves this repo directly at the user's Pages domain
(`salmin89.github.io`, aliased via CNAME to `salmin.skenderovic.se`). It is a static,
no-build site — there is no framework, package manager, or build step.

## Structure

```
README.md                    # Repo README ("Hello")
CNAME                        # Custom domain for GitHub Pages: salmin.skenderovic.se
index.html                   # Landing page for the root site (currently a bare skeleton)
email-code-extractor/
  index.html                 # Privacy policy / Terms of Service / License page for the
                              # "Email Code Extractor" browser extension
  icon128.png                # Extension icon shown on that page
```

There is no source code, tests, CI, linter, or dependency manifest in this repo — it's
plain static HTML served as-is by GitHub Pages.

## Development workflow

- Edit HTML files directly; there is nothing to compile or bundle.
- Preview changes by opening the HTML file locally in a browser, or via a simple local
  static server (e.g. `python3 -m http.server`) if relative asset paths need testing.
- Deployment is automatic: pushing to the default branch updates the live GitHub Pages
  site (subject to the `CNAME` custom domain).
- Do not remove or modify `CNAME` unless intentionally changing the custom domain — doing
  so breaks the custom domain mapping for the Pages site.

## Conventions

- Keep pages self-contained, dependency-free static HTML (no external JS frameworks,
  build tooling, or bundlers) unless there's a specific reason to add one.
- `email-code-extractor/index.html` is a public-facing legal/support page (privacy
  policy, terms of service, license) for a browser extension listed in an extension
  store. Treat wording changes there as user-facing legal text — be precise and
  conservative when editing.
- New standalone pages/projects should follow the same pattern as
  `email-code-extractor/`: a subdirectory with its own `index.html` (and any assets it
  needs), so it can be linked to or hosted at a sub-path of the site.
