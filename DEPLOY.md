# MCP application site: how it goes live

| Branch | Goes to | When |
|---|---|---|
| `master` | **https://mcp.aiesec.org.eg** (live) | every push to `master` |
| any other branch (e.g. `new-version`) | **https://mcp.aiesec.org.eg/preview/** | every push to that branch |
| `archive/*` | nowhere | never published: they keep earlier years' versions |

## Making a new version

1. Make the changes on `new-version` (or a new branch from `master`).
2. Push. The **Deploy preview** action publishes it to `/preview/` in about a minute.
   Check it there; push again as often as needed.
3. When it is ready, open a Pull Request from `new-version` into `master` and merge it.
   The **Deploy live site** action publishes it to mcp.aiesec.org.eg.
4. To roll back: revert the commit on `master` and push. The previous version is published again.

Only one preview exists at a time: the last branch pushed is the one shown at `/preview/`.
Preview pages are marked "noindex" so search engines skip them.

Do **not** edit files on the server by hand (SFTP). The next deploy overwrites them, and anything on the
server that is not in this repo is **deleted** (the live deploy mirrors `master` exactly, except `/preview/`).

## Safety net

- Every live deploy first runs a dry run. If it would delete more than 25 files from the live site, it stops
  **before changing anything**. If a big deletion is intended, run the workflow by hand with *allow_mass_delete*.
- Actions → *Deploy live site* → **Run workflow** → tick *dry run* lists every file that would be uploaded (`<f`)
  or deleted (`*deleting`), without changing anything.

## How it works

- GitHub Actions copies the repo to the static server with rsync over SSH, uploading only files whose content changed.
- Two deploy keys, each locked on the server (via `rrsync`) to one folder:
  - live key: `/var/www/mc_2021_application` only (the folder nginx serves for mcp.aiesec.org.eg)
  - preview key: `/var/www/mc_2021_application/preview` only (it can never touch the live site)
  Neither key can log in to the server or reach any other site.
- Repo secrets: `DEPLOY_HOST`, `DEPLOY_KNOWN_HOSTS`, `DEPLOY_SSH_KEY` (live), `PREVIEW_SSH_KEY` (preview).
- Files listed in [.deployignore](.deployignore) are never uploaded.
