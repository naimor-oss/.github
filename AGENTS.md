# Agent Guide — `naimor-oss/.github`

This repo is the **GitHub organization profile repo** for
[`naimor-oss`](https://github.com/naimor-oss). It does NOT host
appliance code or scripts. What it does host:

- `profile/README.md` — the page rendered at
  <https://github.com/naimor-oss>. Edit here when you want to
  update the org's landing description, the project listing, or
  the maintainer-posture wording.
- `LICENSE` — MIT, same as the sibling repos.

That's the entire scope of this repo. Anything bigger (a real
landing site, GitHub Pages, custom domain) is a different
repository.

## What lives where

| If you want to … | Edit |
| --- | --- |
| Update the org's landing description | `profile/README.md` (this repo) |
| Update a sibling repo's README, code, or docs | That sibling repo |
| Update cross-cutting agent / coding / docs conventions | `dev-commons/` (sibling repo: `AGENTS.md`, `STYLE.md`, etc.) |
| Update the project narrative ("why this exists") | `dev-commons/CONTEXT.md` |
| Add a new sibling repo to the listing | `profile/README.md` here AND `dev-commons/REPO-SPLIT.md` |

## Relationship to sibling repos

Each sibling repo (`dev-commons`, `lab-kit`, `lab-router`,
`samba-addc-appliance`, `smb-proxy-appliance`) carries its OWN
`AGENTS.md` with the brief specific to that repo. Those are the
authoritative briefs for working IN those repos. This file only
covers the org profile repo.

The shared cross-repo conventions (style, FIXME discipline,
testing posture, builder-vs-operator boundary) are documented
once in `dev-commons/` and referenced by each sibling's
`AGENTS.md`.

## Conventions for `profile/README.md`

- **Tools-focused, not marketing.** The org is the OSS arm of
  Naimor, Inc. — link to <https://naimormetalfabrication.com> as
  the company site and stop there. The README's job is to tell
  someone landing on the org page what the projects ARE, not to
  promote Naimor.
- **Listing rows match the actual repos.** When a new sibling
  lands or one is renamed, update both the table here and
  `dev-commons/REPO-SPLIT.md`. They should agree.
- **Links use the published org URL** (`https://github.com/naimor-oss/<repo>`),
  not relative paths — this README renders on the org page where
  relative links resolve incorrectly.
- **Keep it short.** Single-page; no table of contents needed.
  Anyone wanting depth clicks through to a per-repo README.

## Private agent state

Agents may keep local folders such as `.claude/`, `.codex/`,
`.cursor/`. These are gitignored and should not be published.
Project knowledge belongs in the tracked Markdown files here or
in `dev-commons/`.

## Vendor-specific notes

This file is the vendor-neutral brief. Per-vendor pointer files
(`CLAUDE.md`) defer to it. Add a new pointer file if a new agent
tool needs to find the brief by a different filename
convention — keep the actual content here.
