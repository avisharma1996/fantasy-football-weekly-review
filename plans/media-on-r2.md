# Plan: move media to Cloudflare R2

Status: planned, not started. Branch: `media-on-r2`.

## Why

- `media/` (130 MB as of week 8, 2026) is committed, then copied into `docs/media/` by `build`. Git stores identical files once, so history is about 70 MB.
- Usage is growing: weeks 1–5 had 0–4 pictures each, and week 8 had 15. A full season at that rate could add 0.5–1 GB of history that never shrinks. Every clone and every daily refresh downloads it, and GitHub Pages has a soft 1 GB site limit.
- The domain already runs on Cloudflare, so R2 (Cloudflare's file storage) on a subdomain needs almost no setup. It has 10 GB of free storage and never charges for downloads.

Options considered and rejected:

- **A separate media repo on Pages:** it only moves the growth problem to another repo.
- **GitHub Releases attachments:** files are served as downloads with a generic file type, so inline video is unreliable, especially on iOS.
- **Git LFS:** GitHub Pages doesn't serve LFS files, and the free quota is tiny.

## Steps

### 0. Cloudflare setup (done in the dashboard)
1. Under R2, create the bucket `redvines-media`.
2. In the bucket's Settings, under Custom Domains, connect `media.redvinesfantasyfootball.com`. The DNS record is added automatically.
3. Create an R2 API token with read and write access to that bucket only. Keep the Account ID, Access Key ID and Secret.
4. Optional: add a CORS rule allowing GET from `redvinesfantasyfootball.com`. Plain `<img>` and `<video>` tags don't need it.

### 1. Config
- Add `"media_base": "https://media.redvinesfantasyfootball.com/"` to `config.json`. It's public, so it's safe to commit.
- Keep the R2 keys out of git. Read them from the environment variables `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID` and `R2_SECRET_ACCESS_KEY`, or from a `.r2.json` file listed in `.gitignore`.
- `ffr.py`: `load_seasons()` only reads `"seasons"`, so add a `load_config()` for `media_base`. Fix `setup()` too, because it rewrites `config.json` with only `seasons` and would erase `media_base`.

### 2. Links: `fmt()` in `ffr.py`
- When `media_base` is set, set `src = media_base + path`. Otherwise fall back to `{base}media/`, which keeps the change reversible.
- Only warn about a missing file when `media/` exists locally. The refresh workflow runs without the files and would otherwise warn on every picture.

### 3. Build: the `shutil.copytree(MEDIA, SITE / "media")` step
- When `media_base` is set, skip the copy and delete any stale `docs/media/` folder.

### 4. New command: `py ffr.py upload`
- Load `boto3` (the AWS library, which also talks to R2) only inside this command. Install it once locally with `pip install boto3`. The refresh workflow never needs it.
- List the bucket and compare each object's ETag (its fingerprint) with the local file's MD5. Upload only new or changed files.
- Set `Content-Type` on each upload. Videos won't play inline without it.
- Set `Cache-Control: public, max-age=86400`. One day, rather than "cache forever", means replacing a file under the same name shows up by the next day.
- Print a summary of what was uploaded and what was skipped.
- Optional: have `build` warn about files the pages use that aren't in the bucket yet. That's one listing call, and it catches a forgotten upload before you push.

### 5. Optional: compress on upload
- When `ffmpeg` is installed and a file is over about 5 MB, re-encode it before uploading: `ffmpeg -i in -vf scale=-2:720 -c:v libx264 -crf 28 -movflags +faststart out.mp4`.
- Convert large GIFs to MP4 the same way. For example, `6-7/cam.gif` is 31 MB.
- Keep the originals locally and upload only the compressed copy. Skip quietly if `ffmpeg` isn't installed.

### 6. One-time move
Follow this order so the live site never points at files that aren't uploaded yet.
1. Run `py ffr.py upload` to send everything in `media/`.
2. Spot-check URLs in a browser, including a sound video on an iPhone.
3. Run `py ffr.py build`. Confirm `docs/media/` is gone and the pages link to `media.redvinesfantasyfootball.com`.
4. Add `media/` and `docs/media/` to `.gitignore`, then run `git rm -r --cached media docs/media`. This stops tracking the files and leaves them on disk.
5. Commit, merge to `main` and push.
6. Back up `media/` to OneDrive or Google Drive, because git no longer holds a copy.

### 7. Docs
- README, "Every week": add `py ffr.py upload` before `build`, and add a one-time "Media hosting" setup section.
- The week-file hint in `new_week()` should mention running `upload`.
- `.github/workflows/refresh.yml`: no change needed.

### 8. Out of scope
- The existing ~70 MB of media in git history. Removing it means rewriting history with `git filter-repo` and force-pushing, which also rewrites the bot's auto-refresh commits. Do it separately if the repo ever feels slow.
