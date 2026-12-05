# Platform Notes

These notes describe the original macOS smoke test from 2026-11-25. Endpoints and access requirements can change. Check connectivity with `bash scripts/reach.sh doctor` and actual browser sign-in with `bash scripts/ego.sh state <site>`; do not assume a prior result still holds.

| Platform | Public access | Additional access |
|---|---|---|
| Bilibili | Search, rankings, trending videos, creator profiles, video details and comments through `bili` | The signed-in player may also offer AI captions |
| GitHub | Public pages through ordinary web tools | `gh` uses the user's existing CLI session for structured repo, code, issue and PR searches |
| Juejin | Anonymous search and article detail, including Markdown | Search may omit author; check the article page |
| CSDN | Anonymous blog search and excerpts | Full text may require opening the rendered article |
| V2EX | Search, trending topics, topics and replies | Search uses the third-party Sov2EX index; topic and reply reads use the public V2EX API |
| Reddit | Public listing pages when accessible | Read lists and comments through ego-browser when ordinary fetching is unavailable |
| Xiaohongshu | Public recommendations may be visible | Search, notes, and comments depend on the user's browser session |
| Zhihu | Public pages may open | On-site search can return empty data when signed out; check sign-in before reporting no results |
| CNBlogs | Public articles, indexed search with `site:cnblogs.com` | Use the browser and let the user complete any verification required for on-site search |

## CLI details

- Bilibili: `bili status` reports sign-in; public commands can work even when it reports `not_authenticated`. The wrapper defaults search to video. Details accept a BV identifier; subtitles and comments require their respective flags. For video captions, see [Bilibili subtitle tracks](#bilibili-subtitle-tracks).
- GitHub: use read-only `gh search … --json <fields>` or `gh api` reads with `--paginate` when necessary. Prefer normal web fetch for public pages when it is enough.

## HTTP field mappings

- Juejin search: article records are `data[].result_model.article_info` for `result_type: 2`. Useful fields: `title`, `brief_content`, `article_id`, and epoch-second `ctime`. Details come from `.data.article_info.mark_content`; the detail endpoint expects `client_type` and `aid`.
- CSDN search: `result_vos[]` contains `title`, `url`, `nickname`, `create_time` (milliseconds), `digg`, `view`, and `description`. Remove highlights and tracking parameters.
- V2EX search: Sov2EX `hits[]._source` contains `id`, `title`, `content`, `member`, `created`, `node`, and `replies`. Build topic links as `https://www.v2ex.com/t/<id>`. V2EX replies use `.member.username` rather than a plain `member` string.
- Juejin and CSDN use undocumented site endpoints. They can change or throttle requests. Do not bypass access controls; stop after two consecutive failures in a channel.

## Bilibili subtitle tracks

For a video summary, start with `bash scripts/bili.sh subtitle <bv> [chars]`. If it returns `login:false, available:false`, check Bilibili sign-in with `bash scripts/ego.sh state bilibili`. If already signed in, open the video in ego-browser and look for tracks in the video's language, including AI tracks.

In the signed-in video page, use the player's subtitle control or read `https://api.bilibili.com/x/player/wbi/v2?bvid=<bv>&cid=<cid>` from the page with credentials included. Use the CID for the selected video part. The track list is `data.subtitle.subtitles`; `lan` identifies the language (e.g. `ai-zh`), and `subtitle_url` points to the caption JSON. Its `body[]` entries contain `from`, `to`, and `content`. Keep timestamps for citations; omit the temporary caption URLs and account data from output.

## Browser field mappings

- Reddit: listing items are `data.children[].data`. Keep title, permalink, selftext, score, comment count, author, subreddit, and date when useful. Exclude promoted items.
- Xiaohongshu: wait for `section.note-item`, then extract title, author, and the `/explore/` link. Drop placeholders, open individual notes for text, and expand long descriptions if needed. Do not infer image or video contents from the text.
- Zhihu: keep `type === "search_result"` entries from `search_v3`; exclude `ring_box` blocks. Convert API URLs to human-facing links for answers, articles, and questions. Full answer content may contain HTML fragments. See [browser templates](browser-templates.md).
- CNBlogs: use indexed search first. If the on-site search asks for verification, hand it to the user rather than attempting to bypass it.

## Output boundaries

Keep only the fields the task needs. Use `YYYY-MM-DD`, omit empty values, remove ads and tracking links, and return short excerpts unless full text was requested. Do not claim to have read media or full text when only metadata, excerpts, or comments were available.
