---
name: ego-reach
description: Summarize Bilibili videos from subtitles, or use when ordinary web search misses posts, comments, or captions, or when you need on-site search or content the user can already access in ego-browser.
metadata:
  version: "1.2.0"
  date: "2026-11-25"
  entry: "scripts/reach.sh"
---

# ego-reach

Use built-in web search and fetching first when they provide enough evidence. Use this skill for missing comments, video captions, on-site search, or content the user can already access in ego-browser. All platform activity is read-only: no posting, voting, messaging, following, or starring.

## Pick a source

| Platform | Backend | Available actions |
|---|---|---|
| Bilibili | `bash scripts/bili.sh` | `search`, `video`, `subtitle`, `comments`, `hot`, `rank`, `user`, `user-videos` |
| GitHub | `gh` | Read-only repo, code, issue, and PR searches; REST reads |
| Juejin | `bash scripts/reach.sh juejin` | `search`, `article` |
| CSDN | `bash scripts/reach.sh csdn` | `search` |
| V2EX | `bash scripts/reach.sh v2ex` | `search`, `hot`, `topic` |
| Reddit | ego-browser | Listings, search, posts, comments |
| Xiaohongshu | ego-browser | Search, note text, comments |
| Zhihu | ego-browser | Search, answer text |
| CNBlogs | Web search with `site:cnblogs.com` | Public posts; on-site search may require manual verification |

Run scripts relative to this skill directory. For HTTP channels, `bash scripts/reach.sh doctor` checks connectivity. For browser channels, read `ego-browser skill` and see [browser templates](references/browser-templates.md). Use `bash scripts/ego.sh state <site>` to check whether a site is signed in; never assume it. Let the user handle sign-in or verification in their own browser. Do not ask for passwords or cookies. Public Bilibili commands do not require sign-in. If a private session is needed for a read, have the user set up the CLI session themselves.

## Bilibili video summaries

For a Bilibili video URL, start with `bash scripts/bili.sh subtitle <bv> [chars]`, not a generic page fetch. Use the offered caption track if it answers the request.

If the CLI returns `login:false, available:false`, that only means the anonymous CLI did not retrieve subtitles. Check Bilibili sign-in in ego-browser. If already signed in, open the video there and read its player subtitle tracks using the existing browser session; prefer the video's Chinese track (including `ai-zh`) for Chinese videos. See [Bilibili subtitle tracks](references/platforms.md#bilibili-subtitle-tracks). Leave any sign-in or verification to the user.

If you still cannot retrieve usable captions, report what you checked and ask before transcribing audio or downloading a model. Distinguish an anonymous miss from a confirmed lack of tracks in the signed-in player.

## Keep results small

Return only needed fields such as `title`, `url`, `author`, `date`, and `text`. Omit empty fields, use `YYYY-MM-DD`, and keep summaries around 160 characters by default. Remove tracking parameters, ads, placeholders, unrelated recommendations, and markup. For browser results, project, filter, and truncate inside `page.evaluate`; use snapshots for navigation, not bulk extraction. Fetch full text only when needed, for example `bash scripts/reach.sh juejin article <id> 5000` or `bash scripts/bili.sh subtitle <bv> 4000`.

## Failures

- `NEED_LOGIN`: Check the current sign-in state and let the user sign in when needed.
- `PLATFORM_BLOCKED`: Use ordinary public search or another allowed source. Do not rotate IPs or keep retrying.
- `UPSTREAM_BROKEN` with Bilibili HTTP 412: Stop and report the problem.
- `subtitle_unavailable`: Follow [Bilibili video summaries](#bilibili-video-summaries) before concluding subtitles are unavailable.
- `TIMEOUT`: Retry at most once per channel, then report what failed.
- `NOT_FOUND` / `BAD_INPUT`: Verify the identifier and arguments.

## Reporting

Lead with findings, then cite platform, title, link, and date. Distinguish full text from summaries and comments. Keep disagreements between sources visible. See [platform notes](references/platforms.md) for coverage, field mappings, and limitations.
