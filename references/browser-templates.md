# Browser Templates for ego-browser

Run with `ego-browser nodejs < this-script.js` or a heredoc. Set arguments in the script; it does not inherit shell environment variables.

Check sign-in with `bash scripts/ego.sh state <site>`. If sign-in is needed and `login: false`, let the user sign in themselves.

Project, filter, and truncate inside `page.evaluate`; return only a small array. Use `snapshot()` for navigation, not for bulk extraction. Keep excerpts to around 160 characters and fetch full text only when needed.

## Reddit: Listings and Search

```js
const task = await taskSpace("reach: reddit");
const page = task.page("p1");
await page.goto("https://www.reddit.com/r/LocalLLaMA/top/?t=week", { timeout: 45000 });
const items = await page.evaluate(async () => {
  const res = await fetch(
    "https://www.reddit.com/r/LocalLLaMA/top.json?limit=20&t=week",
    { headers: { Accept: "application/json" } }
  );
  const j = await res.json();
  return j.data.children.slice(0, 20).map(({ data: d }) => ({
    title: d.title,
    url: "https://www.reddit.com" + d.permalink,
    author: d.author,
    date: new Date(d.created_utc * 1000).toISOString().slice(0, 10),
    score: d.score,
    comments: d.num_comments,
    text: (d.selftext || "").replace(/<[^>]*>/g, "").replace(/\s+/g, " ").slice(0, 160),
  }));
});
console.log(JSON.stringify({ ok: true, channel: "reddit", action: "top", count: items.length, items }));
```

- Search: use `/search/?q=<keyword>&sort=relevance` or `/search.json?q=<keyword>&limit=20`.
- The post and comments endpoint, `https://www.reddit.com/r/<sub>/comments/<id>/.json`, returns the post first and the comment tree second. Return only the first 200 characters of each relevant comment and its score, not the whole tree.
- Strip markup from `selftext` and skip promoted posts (`d.promoted`).

## Xiaohongshu: Search and Note Details

```js
const task = await taskSpace("reach: xhs");
const page = task.page("p1");
const kw = "search terms";
await page.goto("https://www.xiaohongshu.com/search_result?keyword=" + encodeURIComponent(kw), { timeout: 45000 });
await page.waitForSelector("section.note-item", { timeout: 15000 });
const notes = await page.evaluate(() =>
  [...document.querySelectorAll("section.note-item")].slice(0, 20).map((n) => ({
    title: (n.querySelector(".title span, .title")?.innerText || "").trim().slice(0, 60),
    author: (n.querySelector(".author .name, .name")?.innerText || "").trim(),
    url: "https://www.xiaohongshu.com" + (n.querySelector('a[href^="/explore/"]')?.getAttribute("href") || ""),
    like: (n.querySelector(".like-wrapper .count")?.innerText || "").trim(),
  })).filter((x) => x.title && x.url !== "https://www.xiaohongshu.com")
);
console.log(JSON.stringify({ ok: true, channel: "xiaohongshu", action: "search", count: notes.length, items: notes }));
```

- Open `https://www.xiaohongshu.com/explore/<note_id>` and read `.desc` or `#detail-desc`. Expand long notes and scroll to load comments; keep up to 10 comments of 150 characters each.
- Report only text you actually read, not image or video contents.
- Skip placeholder or ad cards without both a title and a link.

## Zhihu: On-site Search with `search_v3`

```js
const task = await taskSpace("reach: zhihu");
const page = task.page("p1");
await page.goto("https://www.zhihu.com/", { timeout: 45000 });
const items = await page.evaluate(async () => {
  const kw = "how to learn Rust";
  const url = "https://www.zhihu.com/api/v4/search_v3?t=general&q=" +
    encodeURIComponent(kw) + "&correction=1&offset=0&limit=10&show_all_topics=0";
  const res = await fetch(url, { headers: { Accept: "application/json" }, credentials: "include" });
  const j = await res.json();
  const toUrl = (o) =>
    o.type === "answer" ? "https://www.zhihu.com/question/" + (o.question?.id || "") + "/answer/" + o.id
    : o.type === "article" ? "https://zhuanlan.zhihu.com/p/" + o.id
    : o.type === "question" ? "https://www.zhihu.com/question/" + o.id
    : null;
  return (j.data || [])
    .filter((it) => it.type === "search_result" && it.object)   // Skip ring_box ads and recommendations.
    .map(({ object: o }) => ({
      kind: o.type,
      title: (o.title || o.question?.title || "").slice(0, 60),
      url: toUrl(o),
      author: o.author?.name || "",
      vote: o.voteup_count,
      date: o.created_time ? new Date(o.created_time * 1000).toISOString().slice(0, 10) : "",
      text: (o.excerpt || "").replace(/<[^>]*>/g, "").slice(0, 160),
    }))
    .filter((x) => x.url);
});
console.log(JSON.stringify({ ok: true, channel: "zhihu", action: "search", count: items.length, items }));
```

- Return only the 10 projected items. In the original test, projection reduced 60 KB–1 MB to about 1.4 KB.
- Change `t` to `content` or `people`; paginate with `offset`.
- For full answers, use `https://www.zhihu.com/api/v4/answers/<id>?include=content` and strip markup from `content` before truncating.
- Signed-out requests can return empty `data`. Check `ego.sh state zhihu` before calling it an empty result.

## CNBlogs: On-site Search After User Verification

```js
const task = await taskSpace("reach: cnblogs");
const page = task.page("p1");
await page.goto("https://zzk.cnblogs.com/s/blogpost?Keywords=" + encodeURIComponent("search terms"), { timeout: 45000 });
// Hand control to the user if the site asks for verification.
await task.handOff();
const rows = await page.evaluate(() =>
  [...document.querySelectorAll("div.searchItem")].slice(0, 15).map((n) => ({
    title: (n.querySelector("a.title")?.innerText || "").trim().slice(0, 80),
    url: n.querySelector("a.title")?.href || "",
    author: (n.querySelector("a.author")?.innerText || "").trim(),
    text: (n.querySelector(".searchCon")?.innerText || "").replace(/\s+/g, " ").slice(0, 160),
  })).filter((x) => x.title)
);
console.log(JSON.stringify({ ok: true, channel: "cnblogs", action: "search", count: rows.length, items: rows }));
```

Prefer `web_search` with `site:cnblogs.com <keyword>` when possible. Public article pages can be read without using on-site search.
