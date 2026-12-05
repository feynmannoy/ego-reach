# ego-reach

A read-only research skill for Pi and other Agent Skills clients. Uses `bili` and `gh`, public HTTP endpoints, and ego-browser to fetch posts, comments, captions, and on-site search results.

## Use

Pi discovers the skill by its description. Run `/skill:ego-reach` to invoke it explicitly. See [SKILL.md](SKILL.md) for routing, input, and reporting, [platform notes](references/platforms.md) for coverage and limits, and [browser templates](references/browser-templates.md) for examples.

```bash
bash scripts/reach.sh doctor
bash scripts/reach.sh juejin search 'rust async' 10
bash scripts/reach.sh v2ex hot 10
bash scripts/bili.sh search 'language model benchmarks' 10
bash scripts/ego.sh state all
```

Install only the dependencies for the channels you use: Bash, `curl`, and `jq` for HTTP; `bili` for Bilibili; `gh` for GitHub; and ego-browser for browser channels. The `ego.sh state` command reports whether an existing browser session is signed in. The user handles sign-in and verification.

Results omit empty fields and use short excerpts by default. Cite the source and distinguish excerpts from full text. Do not post, react, or message. After two consecutive failures in one channel, stop and report the failure.

MIT. See [LICENSE](LICENSE).
