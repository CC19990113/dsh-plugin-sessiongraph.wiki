**English** · [中文](Home.zh)

# sessiongraph

Every DSH and Codex session on this machine, indexed as one searchable corpus. Ask *"when did I say or do this"* and get the answer in milliseconds — no scrolling the sidebar, no grepping compressed logs.

## Install

```sh
npx @deepseek-ai/dsh plugin --profile web add dsh-plugin-sessiongraph
```

Restart DSH. A `sessiongraph` tool appears in the session, plus a **Session search** tab in settings.

## Asking it things

Talk to the agent in plain language:

- "Which session did we change the dbgraph partition limit in?"
- "Where did we write that SQL against Doris?"
- "Pull up the exact paragraph we wrote about the Rust kernel yesterday"

The agent calls `search` and comes back with the session id and the original text.

**Chinese is tokenised as overlapping character bigrams**, so a two-character term such as `广告` matches. That is the main difference from the host's built-in `session_search`, whose `unicode61` tokenizer treats a whole Chinese run as one token.

## The nine operations

| operation | What it answers |
|---|---|
| `search` | Full-text search; filter by session, workspace, source, or time |
| `session` | One session by full id or unique prefix |
| `event` | One unabridged raw event, with an optional window around it |
| `trace` | Session lineage, or one event's replacements and citations |
| `timeline` | Sessions by time |
| `workspaces` | Sessions grouped by workspace |
| `touched` | The files one session touched, with counts and tool names |
| `status` | Index size and freshness |
| `index` | Build or refresh the index |

## vs. memory and the built-in search

| | Memory (OpenViking) | Built-in `session_search` | sessiongraph |
|---|---|---|---|
| Stores | Extracted conclusions | Semantic text projected from events | **Raw entries**: message bodies, tool names and arguments |
| Scope | Machine-wide | **The caller's workspace only** | Machine-wide, across workspaces |
| Chinese | Semantic embeddings | **Effectively unusable** | Two-character terms match |
| Finds the exact words | No | Partly, as an excerpt | **Yes, commands and arguments included** |

Memory answers *"what is the conclusion"*, the built-in search answers *"which session mentioned it"*, sessiongraph answers *"what was actually said"*.

## FAQ

**How big is the index?** About 170 MB for a 100k-entry corpus, at `~/.dsh/sessiongraph`.

**Is indexing slow?** The Rust kernel does a full rebuild in 6.76 s, an incremental refresh in 59–107 ms, and answers queries in 0.1–6.9 ms. Without the native binary it falls back to TypeScript — about three times slower, same result.

**Nothing found?** Run `status` first. With no index, every operation except `status` fails loudly; run `index` once and it works.

## Links

- [GitHub](https://github.com/CC19990113/dsh-plugin-sessiongraph)
- [npm](https://www.npmjs.com/package/dsh-plugin-sessiongraph)
- [README](https://github.com/CC19990113/dsh-plugin-sessiongraph#readme) / [中文](https://github.com/CC19990113/dsh-plugin-sessiongraph/blob/main/README.zh.md)
