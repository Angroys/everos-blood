# everos-blood: a local EverOS memory store and MCP server in Blood

everos-blood is a local AI agent memory CLI and MCP server written in [Blood](https://github.com/anomalyco/blood) that covers the model-free Markdown storage part of [EverOS](https://github.com/EverMind-AI/EverOS) using the same file format and folder layout. It stores memories as plain Markdown files on your computer with BM25 keyword search and no model, cloud, index, or background process, for users who want local agent memory without a model or background service. **Semantic search is not covered, and none of the benchmark claims of EverOS apply here**, because search finds words, not meanings. It is not affiliated with EverMind AI, and Blood is an early pre-alpha language, so expect rough edges.

It covers the local part of [EverOS](https://github.com/EverMind-AI/EverOS) that needs no model, and uses the same
Markdown format and folders.

**Semantic search is not covered, and none of the benchmark claims of EverOS apply here.** Search finds words, not
meanings.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood), a collection of open source tools and Python libraries rebuilt in Blood.

## Build

Needs Blood 0.0.23 and Clang 16 or newer. Tested on Apple silicon only.

```sh
blood test
blood build everos.main -o everos-blood
```

## Use

```sh
everos-blood add --subject "Report style" "Alice wants reports in French"
git log -1 | everos-blood add
everos-blood search french reports
everos-blood list --page-size 5
everos-blood update ep_20260601_00000001 "Alice wants short reports in French"
everos-blood delete ep_20260601_00000001
```

Add `--json` for one JSON object per memory. Memories are kept in `~/.everos-blood`; change that with `--root` or
`EVEROS_BLOOD_ROOT`. `--user`, `--app` and `--project` keep separate sets. `everos-blood --help` lists everything.

As an MCP server, for clients that start a command:

```json
{ "mcpServers": { "memory": { "command": "/path/to/everos-blood", "args": ["mcp"] } } }
```

It has five tools: `search_memory`, `add_memory`, `list_memories`, `update_memory` and `delete_memories`.

## How it works

- One file per user and day (UTC): `ROOT/default_app/default_project/users/USER/episodes/episode-2026-06-01.md`. You can
  edit the files by hand.
- Changes take a lock, write a new file and rename it over the old one, so programs can write at the same time and
  readers never see half a file. Ids are never reused.
- Search reads the files each time and ranks with BM25 (k1 1.2, b 0.75) over text and subject.
- Files are readable only by you. Text that looks like a password or key is refused.

## Missing or different

- No semantic search, embeddings, fact extraction, user profiles, cases, skills, knowledge base, sessions, HTTP server
  or web API. EverOS has a model rewrite what you save; this stores your text as it is.
- `add_memory` takes `content` and `subject`, not `user_message` and `assistant_message`. `update_memory` is new.
- Chinese text is split into pairs of characters, not dictionary words. Runs of punctuation don't count as words. Words
  with accents, Cyrillic and so on are kept whole.
- Don't write to a folder that a running EverOS server uses: it doesn't take the same lock, so one of the two changes
  could be lost.

## Measured

Next to EverOS 1.8.0 on one busy Mac, best time of three runs and highest memory, so timings are approximate.

| Memories | Command | everos-blood | EverOS parts |
|---|---|---|---|
| 20 (20 KB) | add | 0.01 s, 2.3 MB | 0.22 s, 44 MB |
| | list | under 0.01 s, 2.4 MB | 0.12 s, 44 MB |
| | search | under 0.01 s, 2.4 MB | 0.65 s, 113 MB |
| 5,000 (3.3 MB) | list | under 0.01 s, 2.6 MB | 0.46 s, 49 MB |
| | search | 0.01 s, 2.8 MB | 2.1 s, 116 MB |
| 60,000 (38 MB) | add | under 0.01 s, 2.4 MB | 0.11 s, 44 MB |
| | list | 0.01 s, 2.7 MB | 1.8 s, 93 MB |
| | search | 0.10 s, 3.8 MB | 23 s, 116 MB |
| 16,000 in one day (10 MB) | add | 0.01 s, 12 MB | 0.63 s, 99 MB |

**This is not the whole of EverOS.** Its database (LanceDB) and some other parts are Rust, which this project does not
install, so only its own Python code for Markdown files and words was run, from a small script and with a stand-in for
one Rust library (pydantic). For search, the script does the BM25 sums in Python and splits every memory again, while
the real EverOS keeps an index. Its real search should be much faster than the last column, and its full server was not
measured.

Memory grows with the largest single day, because one file is read at a time.

## Credit and licence

The file format, word rules, stop words and secret patterns come from [EverOS](https://github.com/EverMind-AI/EverOS) by
EverMind AI. This project is not connected to them. Licensed under [Apache-2.0](LICENSE); see [NOTICE](NOTICE).

## Questions

### Can everos-blood replace EverOS?

Only if you want local Markdown memory files with BM25 keyword search and a stdio MCP server, and you accept that Blood is an early pre-alpha language tested on Apple silicon only. It does not include EverOS's semantic search, embeddings, model-based rewriting, fact extraction, user profiles, cases, skills, knowledge base, sessions, HTTP server, or web API.

### Can everos-blood share a data folder with a running EverOS server?

It uses the same Markdown format and folder layout as EverOS, so you can read and edit the files by hand. However, do not write to a folder that a running EverOS server is using, because they do not take the same lock and one of the two writes could be lost.

### How does the everos-blood MCP server differ from EverOS?

Running `everos-blood mcp` exposes five stdio tools: `search_memory`, `add_memory`, `list_memories`, `update_memory`, and `delete_memories`. Unlike EverOS, `add_memory` takes `content` and `subject` instead of `user_message` and `assistant_message`, `update_memory` is new, and there is no HTTP server or web API.
