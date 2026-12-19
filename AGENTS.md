# sls-releases agent instructions

This file is the only agent instruction file. `CLAUDE.md` holds only the line `@AGENTS.md`, so Claude Code loads it.
Read [README.md](README.md) first: it describes the channels, the layout and the rules that keep updates safe.

## What this repository is

The public host that installed Stock Label Studio desktop apps read for updates. Every file under `rc/` and
`stable/` is live as soon as it reaches `main`. The canonical release procedure lives in the Stock Label Studio app
repository (Desktop release process); this repository holds only its output and this guide.

## Rules

- Never edit, replace, rename or delete a file under a channel folder (`rc/`, `stable/`) or `download/`. Release
  files are written only by the release tooling in the app repository.
- A published version is never replaced. Versions on a channel only go up; a problem is fixed by publishing a
  higher version.
- Never change GitHub Pages settings, add a custom domain or move the site. Installed apps have the address built
  in and do not follow redirects, so they would stop updating.
- Never commit a signing key, password, token or any other secret.
- When `stable/` or `download/` is first published, update the README's channel table, layout and the line saying
  there is no customer release, in the same pull request.
- Documentation changes (`README.md`, `AGENTS.md`) are made in a draft pull request with an independent review.
  Merging publishes them on the live site, so a merge needs the owner's approval in their own words.
- Shared documentation rules: `ES DOC-01`, `ES DOC-05`, `ES DOC-06` and `ES DOC-09` from
  [Kate-AI-SOP](https://github.com/kablan123/Kate-AI-SOP). The README is public text (`ES DOC-06`).
- Report a claim as UNKNOWN when it cannot be checked from this repository or the app repository.
