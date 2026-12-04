# Engines, calls, quotas and pricing

## Tier 0: free, use it up first

| Need | Tool | Cost |
|---|---|---|
| Docs for a library, framework, SDK, CLI | **Context7**, never web search for this | free |
| Reddit search, a thread with every comment and its score | MCP `reddit` (`reddit-readonly-mcp`), see [Reddit](#reddit) | free, no key |
| Read a page whose URL you already have | `WebFetch` | tokens only |
| Simple factual question, one expected answer | native `WebSearch` | included in the subscription |

A technical docs question often stops at tier 0.

## Tier 1: search engines

### Parallel Search, the reference engine

```bash
curl -s -X POST https://api.parallel.ai/v1/search \
  -H "x-api-key: $PARALLEL_API_KEY" -H "Content-Type: application/json" \
  -d '{"objective":"...","search_queries":["...","..."],"mode":"advanced"}'
```

- Results carry a **publication date**: that is what makes the freshness filter real.
- Community pass: through the free MCP, put `site:reddit.com` and `site:news.ycombinator.com` in `search_queries`. Through the API, the same restriction is a source policy:

```json
"advanced_settings": {
  "source_policy": {
    "include_domains": ["reddit.com", "news.ycombinator.com"]
  }
}
```

Data: Parallel keeps queries and may train on them below its Scale plan, see [What each engine keeps](#what-each-engine-keeps).

API pitfalls: once the account's credit is gone, every API call answers HTTP 402, search included, while the MCP keeps working for free. `max_results` is rejected at the root; `processor` and `max_chars_per_result` are deprecated in favour of `mode` and `excerpts.max_chars_per_result`. The MCP endpoint is `search.parallel.ai/mcp`, never `mcp.parallel.ai`.

### The other engines, for what they do best

| Tool | Its strength |
|---|---|
| **Firecrawl search** | Native freshness `--tbs qdr:h/d/w/m`, categories `--categories github,research,pdf`, geography `--location` / `--country`, `--scrape` returns the full content in one call. Good for a GitHub repo, a paper, a French-language or very fresh topic |
| **Exa** | The only **semantic** engine: searches by meaning. Signature move: `findSimilar` from a URL. Filters by category (`research paper`, `github`, `news`, `company`, `pdf`, `tweet`) and by date. Good for a poorly named field, competitors, a family of sources |
| **Tavily** (MCP `tavily`) | Short excerpts filtered by relevance, a ranking different from Parallel's. To cross-check a doubtful result or widen a field that is too narrow |
| **Firecrawl agent** | Natural-language synthesis over a fixed set of URLs (`--urls`), `--max-credits` required. To compare a precise point across 3 to 5 known pages |

Exa directly, when the `exa` MCP is not enough:

```bash
# semantic search, dated results
curl -s -X POST https://api.exa.ai/search \
  -H "x-api-key: $EXA_API_KEY" -H "Content-Type: application/json" \
  -d '{"query":"...","type":"auto","numResults":10,
       "startPublishedDate":"<YYYY-MM-DD>",
       "contents":{"text":{"maxCharacters":800}}}'

# start from a URL and find the same family of content
curl -s -X POST https://api.exa.ai/findSimilar \
  -H "x-api-key: $EXA_API_KEY" -H "Content-Type: application/json" \
  -d '{"url":"https://...","numResults":10}'
```

Reflex: when you find an excellent source, pass its URL to `findSimilar` rather than rephrasing a query.

### Firecrawl CLI

npm package `firecrawl-cli` (`npm i -g firecrawl-cli`); with nvm, it is only on the PATH under the Node version that installed it. Help: `firecrawl <command> --help`.

## Tier 2: heavy reading with Firecrawl Local

`firecrawl-local` runs scrape, crawl and map on this machine: no credits, no rate limit, JavaScript pages rendered in the installed Chrome, PDFs and Office files parsed locally. Rust crate, installed and updated with `cargo install firecrawl-local` (about 6 minutes of compilation). Search does not run locally: it stays on tier 1.

```bash
# a batch of known URLs, fetched 16 at a time, one JSON item per page
firecrawl-local scrape <url> <url> ... --public-only > /tmp/batch.json
jq -r '.[] | [.data.metadata.sourceURL, .data.source, (.data.blocked // false), (.data.markdown | length)] | @tsv' /tmp/batch.json

# a whole doc or blog, one markdown file per page
firecrawl-local crawl https://docs.example.com --limit 50 --public-only --out /tmp/pages

# every URL of a site, from its sitemaps and start page
firecrawl-local map https://docs.example.com --search pricing
```

`--markdown` concatenates several pages without their URLs: keep it for a single page. `--public-only` refuses localhost and private addresses, which a page carrying hidden instructions could otherwise steer a read towards.

| Trap | What to do |
|---|---|
| In the default `--browser auto`, Chrome only starts when the static HTML looks empty: a pricing tab loaded in JavaScript comes back missing, with no warning | Pricing page or number-bearing table: `LANG=en_US.UTF-8 firecrawl-local scrape <url> --browser always --markdown --public-only`, then check the expected number is in the output |
| Chrome follows the machine's locale: a French locale gets the French page, with `8,00 $US` instead of `$8.00` | `LANG=en_US.UTF-8` on the command |
| A site with bot protection comes back `"blocked": true`. With the default `FIRECRAWL_CLOUD=auto`, Firecrawl Cloud fetches it instead, marks it `"source": "firecrawl-cloud"` and bills it on the account | Fine for public research. `FIRECRAWL_CLOUD=off` keeps every URL on the machine |
| No `json` or `summary` format, no browser actions, no agent | Firecrawl Cloud through the `firecrawl` CLI |
| `firecrawl-local init` rewrites the MCP config of every AI tool on the machine | Never run it: the CLI is enough |

## Reddit

Reddit has refused logged-out reading since 2026-11-13: Firecrawl (Cloud and Local) and WebFetch get a login page, and Reddit no longer issues API keys.

| Need | Tool |
|---|---|
| Find the threads on a topic | `parallel-search` MCP with `site:reddit.com` |
| Search Reddit, read a thread with every comment and its score, a subreddit's top posts | MCP `reddit`: `search_reddit`, `get_post_comments`, `get_top_posts` |
| The `reddit` MCP fails, or a subreddit's newest posts | `scripts/reddit-browser`, which reads old.reddit.com in the user's logged-in Chrome through agent-browser (`ab`) |

```bash
~/.claude/skills/deep-research/scripts/reddit-browser search "<query>" [-r <sub>] [-s relevance|new|top|comments] [-t day|week|month|year|all] [-n 25] [-a <after>]
~/.claude/skills/deep-research/scripts/reddit-browser listing <sub> [-s hot|new|top|rising] [-t week] [-n 25] [-a <after>]
~/.claude/skills/deep-research/scripts/reddit-browser thread <post url> [-n 100]
```

| Trap | What to do |
|---|---|
| `browse_subreddit` sorted `new` or `hot` answers 403 | `search_reddit` sorted `new`, `get_top_posts`, or `reddit-browser listing <sub> -s new` |
| The `reddit` MCP borrows the Android app's anonymous token and its internal GraphQL queries: Reddit can break it any day | the `doctor` tool names the failing channel, then switch to `reddit-browser` |
| `reddit-browser` reads as the user, on their own account. Reddit's user agreement forbids unapproved automated access, and heavy use can get the account restricted | it waits 7 s between reads, stops at 100 reads an hour and pauses 30 min after a refusal (exit code 2). Keep it for what the MCP can't do, never retry it in a loop |

## Tier 3: Parallel Task, the contrarian

```bash
curl -s -X POST https://api.parallel.ai/v1/tasks/runs \
  -H "x-api-key: $PARALLEL_API_KEY" -H "Content-Type: application/json" \
  -d '{"input":"<detailed objective + source and date constraints>",
       "processor":"core",
       "task_spec":{"output_schema":{"type":"text","description":"<expected format>"}}}'
```

Fetch by polling `/v1/tasks/runs/<id>` then `/result`, in the background (`run_in_background` + a polling script). The `parallel-task` MCP (`createDeepResearch`, `getStatus`, `getResultMarkdown`) does the same.

| Processor | Use | Cost per run |
|---|---|---|
| `lite` | basic metadata, 10 to 60 s | $0.005 |
| `base` | factual question | $0.010 |
| `core` | comparison, 1 to 5 min | $0.025 |
| `pro` | real market study | $0.100 |
| `ultra` → `ultra8x` | never without the user's approval | $0.30 → $2.40 |

## What each engine keeps

Read on 2026-12-04 on each vendor's own pages. Plans in use: free or pay-as-you-go, none with zero data retention.

| Engine | What it keeps | Use of the data | Zero retention | Source |
|---|---|---|---|---|
| Parallel, MCP and API | queries and results | may train its models on them, de-identified | Scale plan ($1,000 a month, signed agreement) or Enterprise. MCP: only through `search.parallel.ai/mcp-oauth` | docs FAQ, pricing page, customer terms effective 2026-11-10 |
| Exa, MCP and API | query text and results | trains and fine-tunes its models on queries | Growth plan ($1,000 a month, billed yearly) or Enterprise, own API key only | privacy policy updated 2026-06-29, pricing FAQ |
| Tavily, MCP and API | queries, unless "Allow use of query data" is off in app.tavily.com settings | may use part of the queries to improve its answers | that setting off: queries neither stored nor used. Enterprise zero retention on request | privacy policy updated 2025-11-24, help center |
| Tavily, fallback | when its own index has nothing, the query goes to a third-party index such as Google, without account or IP | that index's own policy | none | Tavily privacy policy |
| Firecrawl Cloud, `firecrawl` CLI | requests and results in the account's activity logs, search queries at its upstream search provider | the terms grant it an irrevocable licence on any content submitted | Enterprise only (`zeroDataRetention`, `enterprise: ["zdr"]`) | security docs, terms revised 2026-10-07 |
| Firecrawl Local | nothing leaves the machine, except a blocked page handed to Firecrawl Cloud | as Firecrawl Cloud for that page | `FIRECRAWL_CLOUD=off` keeps every URL local | |
| `reddit` MCP | Reddit sees the query, under an anonymous app token | Reddit's policy | none | |
| `reddit-browser` | Reddit sees the query under the user's own account | Reddit's policy | none | |

## Monthly free quotas

| Provider | Free quota | Then |
|---|---|---|
| Context7, `reddit` MCP, WebFetch | unlimited in practice | |
| Parallel | up to 5,000 requests and $5 of credits, the $5 only with a card on file. MCP search stays free | $0.005 per `advanced` search |
| Exa | $10 of credits, about 1,400 searches | $7 / 1,000 searches, $1 / 1,000 content pages |
| Firecrawl Cloud | 1,000 credits, 2 credits per batch of 10 results, about 500 searches. Free plan scrapes capped around 10 per minute | subscription, rate depends on the tier |
| Firecrawl Local | unlimited, runs on the machine | |
| Tavily | 1,000 credits | $0.008 per credit |

## Parallel unit pricing

| Call | Cost |
|---|---|
| Search `turbo` / `fast` | $0.001 |
| Search `basic` / `advanced` | $0.005 |
| Results beyond 10 | $0.001 each ($1 / 1,000) |
| Task `lite` / `base` / `core` / `pro` | $0.005 / $0.010 / $0.025 / $0.100 |
| Task `ultra` → `ultra8x` | $0.30 → $2.40 |
| Responses `low` / `medium` / `high` | $0.010 / $0.050 / $0.250 |

Failed runs are not billed. To compute the real cost of a study, count the calls actually billed, not validation errors.

## Rotating a key

Edit the key file loaded by the shell. Codex MCP servers read environment variables; Claude Code's keep their own copy in `~/.claude.json`, to be updated with `claude mcp remove <name> -s user` then `claude mcp add`.
