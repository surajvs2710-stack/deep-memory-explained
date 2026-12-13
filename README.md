# Deep-Memory, explained — how it fits in my agent setup

By [Suraj Singh](https://github.com/surajvs2710-stack).

> **This repo contains no Deep-Memory code.** Deep-Memory is a third-party
> open-source project by **Kevin Tsai** —
> [github.com/kevintsai1202/deep-memory](https://github.com/kevintsai1202/deep-memory)
> (MIT License; itself a refactor/rename of
> [toolsai/auto-skill](https://github.com/toolsai/auto-skill)).
> All credit for the software goes upstream. This repo only documents, in my
> own words, what it is, how I evaluated and installed it, and how it sits
> alongside the memory layers I built myself. The docs here are Apache-2.0;
> that licence covers only these documents, not Deep-Memory.

## What Deep-Memory is (upstream)

A self-evolving memory skill pack for coding agents. On every turn it
extracts keywords, checks past experience/pitfalls, retrieves relevant
knowledge, and proactively records what worked. Storage is hot/cold tiered:
curated `knowledge-base/` + `experience/` (hot) and raw
`cold-notes/raw.jsonl` (cold, refined into the hot store over time).
Semantic retrieval is local ChromaDB hybrid search (BM25 + vectors) with a
BGE reranker, on CPU. It ships four skills: `deep-memory` (core loop),
`chroma-hybrid-search` (retrieval), `memory-backup` (private-GitHub
backup/restore of the knowledge base), and `memory-import` (import
ChatGPT/Claude-Code/auto-skill exports). See the upstream README for the
authoritative description, install instructions, and licence.

## How I evaluated it before installing

- Inspected the advertised installer (`npx skills add kevintsai1202/deep-memory`)
  before running it: read the bundled CLI from the npm tarball and confirmed
  writes stay under the user's home directory (per-agent skill folders) — no
  sudo, no system directories.
- Installed a pinned version of the skills CLI, previewed with `--list`
  first, then installed all four skills globally.
- Created the Python environment the upstream README describes and verified
  the retrieval dependencies import cleanly; ran the upstream seed script to
  populate the knowledge base with its bundled seed categories.
- **Deliberately skipped the vector-index build**: it downloads embedding and
  reranker model weights, which I did not want pulled without an explicit
  decision. Until that step is run, retrieval falls back to the keyword
  index. That is a limitation of my installation, not of the upstream tool.
- Verified: skills installed, seed knowledge base populated, cold-note write
  path and backup/import scripts parse and show help. Not verified: semantic
  search quality (index not built) and the GitHub backup push (needs the
  user's own `gh` auth; not done).

## How it fits alongside my own memory layers

Deep-Memory is one layer among several in my setup, and it is the only one I
did not write:

- **Deep-Memory (third-party)** — conversational experience capture and
  keyword/hybrid retrieval of curated knowledge for coding agents.
- **MST Protocol (mine)** —
  [surajvs2710-stack/mst-protocol](https://github.com/surajvs2710-stack/mst-protocol):
  a Memory/Skill/Tool registry with a retrieval gate before substantive
  tasks and a recorded bundle after them. Where Deep-Memory captures
  experience organically, MST records structured, versioned artifacts.
- Other private layers (long-term fact memory, journals) stay private; only
  code and design are published, never memory contents.

The practical rule: third-party memory tools are used as-is from upstream,
attributed, and never republished as my own work; anything I publish from my
memory stack is my own code/design with all data left out.

## Using Deep-Memory yourself

Go upstream: [kevintsai1202/deep-memory](https://github.com/kevintsai1202/deep-memory).
Follow its README for installation and its MIT licence terms. Do not copy
code from this repo — there is none; these are notes about someone else's
project.

## Docs

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — where it sits in the stack
- [`AGENTS.md`](AGENTS.md) — rules for AI agents working in this repo
