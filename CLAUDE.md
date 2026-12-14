# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Monthly photo upload site for BKK11 สนทนาธรรม 4 ฝ่าย. Each area (ตำบล/หมู่) uploads 2 photos per month into Google Drive, and anyone with the link sees which areas have sent. Users are mostly elderly: keep the UI big, simple and Thai-only.

No build, no dependencies, no tests. Two source files.

## Deploy (two separate targets)

| File | Runs on | How it ships |
|---|---|---|
| `index.html` | GitHub Pages: https://tanawat40889.github.io/bkk11-4divisionmeeting/ | `git push` to `main` (repo `tanawat40889/bkk11-4divisionmeeting`, no `gh` CLI) |
| `Code.gs` | Google Apps Script web app (owner's account, Execute as Me, access Anyone) | The user pastes it into the Apps Script editor (`รหัส.gs`), then Manage deployments → ✏️ → New version. Claude cannot deploy it. |

- A new Apps Script version keeps the same `/exec` URL. A *new deployment* changes it, and `API` in `index.html` must then be updated.
- After a new version, the `/exec` URL serves old and new code alternately for 1–2 minutes. Check it with `curl -sL "<exec>?api=status"`, which should return JSON starting with `{"month"`. An HTML response means it is still the old code, and the browser reports that as a CORS error.
- Changes to `AREAS`, `SLOTS`, `GRACE_DAYS` or `ROOT_ID` live only in `Code.gs`. The front end gets the area list from the API, so these need an Apps Script deploy, not a push.

## Architecture

`index.html` runs in two modes, chosen by `GAS = typeof google != 'undefined' && google.script`:
- **GitHub Pages (primary)**: `call()` → `api()` uses `fetch` against `API`. `GET ?api=status`, `GET ?api=photo&area=&slot=`, and `POST` (JSON body sent as text/plain so there is no CORS preflight) for upload. JSON responses carry `{error}` on failure.
- **Inside Apps Script (legacy link)**: `doGet` without `?api=` serves the same file, saved in the editor as `Index.html`. Calls go through `google.script.run`. The Apps Script copy must be re-pasted to stay in sync.

The page moved to GitHub Pages because Apps Script serves pages in a third-party `googleusercontent.com` iframe. There, `localStorage` (used for the per-device ⭐ favourite areas, key `fav`) does not persist on iOS Safari, and multi-account Google logins break the page.

Server (`Code.gs`):
- Drive layout: `ROOT_ID` folder → `YYYY-MM` subfolder → `<area>-รูปที่<slot>.<ext>`. Slot 1 = ภาพบรรยากาศ, slot 2 = ภาพถ่ายหมู่ (labels are in `SLOTS` in `index.html`).
- Status is derived only from file names in the month folder, parsed by `/^(.+)-รูปที่(\d+)\./`. There is no database. Area names may contain `-` (e.g. `มีสุข-หมู่รวมใจ`). Renaming an area orphans its existing files.
- `month_()`: days 1–`GRACE_DAYS` (5) of a month still count as the previous month, in Asia/Bangkok time.
- Uploads run under `LockService`. Re-uploading a slot creates the new file, then trashes the old one (never hard-delete).
- `getPhoto` looks files up only by area + slot in the current month folder, so the public API cannot read arbitrary Drive files. Keep that property.

Client: images are downscaled to 1920px JPEG on a canvas before upload, falling back to the original file if decoding fails (e.g. HEIC on Chrome). The status list auto-refreshes every 60 s.

## Project context (added 2026-12-14)

Layout
- Tracked: `index.html` (294 lines, page), `Code.gs` (128 lines, Apps Script server), `.gitignore` (`.DS_Store` only). No README, no package manifest.
- Untracked, keep out of git: `check-areas.py` (config inline), `.claude/`.

Commands
- `python3 check-areas.py`: compares `AREAS` in `Code.gs` with Supabase `public.areas` (read-only, public key). Exit 1 on any difference. Run after every `AREAS` edit, before the Apps Script deploy.
- No test suite. Verify uploads by opening the Pages site after a push.

Gotchas
- Keep `AREAS` in sync with the shared area tree (`public.areas`, edited in the Tokan app). `check-areas.py` verifies it.
- Photos are read later by the monthly form run in BKK11-Dashboard, which copies Drive files by name (`<area>-รูปที่N`). Do not rename or delete Drive files by hand.

Status (as of 2026-12-14)
- Commits: `433e1d3` initial (2026-10-11), `0044213` split มีสุข into หมู่มีสุข and หมู่รวมใจ (2026-10-11). No later commits.
- 2026-10 round: 20 areas. Snapshot 23 Oct: 7 complete, 2 with 1 photo. Leader test phase closed 23 Oct.
- 2026-11 collection was announced to leaders on 23 Nov through this site.
- Known, cosmetic: no favicon. Browser `/favicon.ico` returns 404.

External services
- GitHub Pages, Google Apps Script web app, Google Drive (photo storage, Drive for desktop sync), Supabase (area tree, public key).
