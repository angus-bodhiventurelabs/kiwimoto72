# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Static site for kiwimoto72.com: a single hand-written homepage plus a small markdown blog. Python generates it into `dist/`, and Netlify deploys it on every push to `main` (see `netlify.toml`). Keep it minimal and static-first: plain HTML/CSS/JS, no frameworks unless asked.

## Deploys

- Netlify builds with `python scripts/build.py` and publishes `dist/`.
- Work on a branch, never directly on `main`. The owner reviews the Netlify deploy preview and merges.
- One exception: the scheduled YouTube workflow (`.github/workflows/update-videos.yml`) commits and pushes directly to `main`. This is intentional. It only rewrites the video block in root `index.html`, so new videos go live without a manual merge. Don't change it to open pull requests.
- GitHub ruleset "protect main" is active on `main`. It blocks force pushes and deleting the branch, with no bypass. It does not require pull requests, so GitHub won't stop a direct push. The branch rule above is the only control, so follow it.

## Brand rules

- Background: dark vertical gradient, `#0a0a0a` to `#1a1a1a`.
- Accent: orange `#ff5000`. Use it sparingly: one accent word, eyebrow tags, rules and buttons.
- Type: Helvetica or Arial Bold. Sentence-case headlines. Eyebrow labels in all caps with letter spacing.
- Eyebrow tag: a 4px by 100px orange rule above the label.
- Flat style. No shadows, no glows.
- Site copy uses UK spelling (colour, tyre, programme).
- No em dashes or semicolons in any site copy.

## Never touch

- Secrets and tokens. They live in Netlify and GitHub settings only, never in the repo.
- The `*_START` / `*_END` marker comments in root `index.html` (see Architecture). Removing or renaming them silently breaks the feed updates.
- Don't bring back WebSub or webhooks for content updates. That setup failed and was replaced by scheduled polling.

## Commands

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt          # only dependency: markdown

python scripts/build.py                  # build into dist/ (fetches live podcast + YouTube data)
cd dist && python -m http.server 8000    # preview locally

YOUTUBE_CHANNEL_ID=UCmzMA_OM5O2Y-kA91J7umHA python scripts/fetch_videos.py   # rewrite video cards in root index.html
```

There are no tests or linters.

## Architecture

**The real homepage is the root `index.html`**, not `src/index.html`. `build.py` copies every file in `src/` into `dist/` and then overwrites `dist/index.html` with the root `index.html`. `src/index.html` is a leftover placeholder. The homepage keeps all its CSS and JS inline. `src/styles.css` is only used by the blog pages.

**Marker-delimited auto-generated blocks** in root `index.html`:
- `<!-- YOUTUBE_VIDEOS_START -->` … `<!-- YOUTUBE_VIDEOS_END -->`
- `<!-- PODCAST_EPISODES_START -->` … `<!-- PODCAST_EPISODES_END -->`

Content between these markers gets replaced automatically, so don't hand-edit it. Never remove or rename the markers. To change how a card looks, edit the render functions in the scripts.

**Two update paths for the homepage content:**
1. *Build time (Netlify):* `build.py` fetches the 3 latest podcast episodes from RSS (`PODCAST_RSS_URL`, or auto-discovered from `PODCAST_SITE_URL`, default `kiwimoto72.buzzsprout.com`). It also fetches the 3 latest YouTube videos from the channel's public Atom feed. The channel ID comes from `YOUTUBE_CHANNEL_ID`, or is resolved through `YOUTUBE_API_KEY` + `YOUTUBE_CHANNEL_HANDLE`, or is scraped from the channel page. Both results are injected into `dist/index.html` only, and the source file stays unchanged. If a fetch fails, the build logs it and keeps the existing markup without failing.
2. *Scheduled (GitHub Actions):* `.github/workflows/update-videos.yml` runs every 3 hours. It runs `scripts/fetch_videos.py`, which rewrites the YouTube block **in the committed root `index.html`**, and commits it if anything changed. That push triggers a Netlify redeploy. It needs the `YOUTUBE_CHANNEL_ID` repo secret. Expect `chore: update latest YouTube videos` bot commits on `main`, so pull before you push.

**Feed polled every 3 hours:** YouTube only, channel `UCmzMA_OM5O2Y-kA91J7umHA`.

New feeds should follow the YouTube pattern: a stdlib fetch script that rewrites its own marker block in root `index.html`, run by the same workflow.

The YouTube card HTML is generated in two places that must stay identical: `render_video_cards` in `build.py` and `render_cards` in `fetch_videos.py`. If they differ, the build-time and scheduled outputs will keep overwriting each other.

**Blog:** each `content/posts/*.md` file is rendered with `templates/post.html` (`{{ title }}`/`{{ content }}` placeholders) to `dist/blog/<filename-stem>.html`. The title comes from the first `# ` heading. Posts are sorted by filename in reverse order, so name them `YYYY-MM-DD-slug.md`. `build.py` generates `dist/blog/index.html` inline.

**Other:**
- `signature.html` is a standalone email-signature snippet. It isn't in `src/`, so it doesn't get deployed.
- Plausible analytics is embedded in the homepage `<head>`.
- `netlify.toml` 301-redirects http/www to `https://kiwimoto72.com` and has a catch-all `/* → /index.html` (200).

## Stale docs

The WebSub section of `README.md` (the `NETLIFY_BUILD_HOOK`/`WEBHOOK_URL` webhook function) describes a mechanism that has been removed. The scheduled GitHub Action replaced it.
