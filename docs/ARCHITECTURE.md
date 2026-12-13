# Where Deep-Memory sits in the stack

```
  coding agent turn
        |
        +--> Deep-Memory skill loop (third-party, upstream)
        |      keyword fingerprint -> experience lookup -> KB retrieval
        |      -> proactive write-back (cold notes -> refined hot store)
        |      data: ~/.deep-memory/ (private, never published)
        |
        +--> MST Protocol gate (author's own, separate repo)
        |      retrieve before task -> record Memory/Skill/Tool bundle after
        |      data: local SQLite registry (private, never published)
        |
        +--> other private memory layers (not published)
```

## Boundaries

- **Code vs data:** Deep-Memory itself separates the installable skill pack
  from the user's private knowledge base; my setup keeps that split. Only
  explanations are published here — no knowledge-base contents, cold notes,
  experience records, or vector indexes.
- **Upstream vs mine:** the four skills (`deep-memory`,
  `chroma-hybrid-search`, `memory-backup`, `memory-import`) are upstream
  MIT-licensed work, installed as-is. My contribution in this repo is
  evaluation/install documentation only.
- **Retrieval honesty:** in my install the ChromaDB/BGE semantic path is not
  built (model downloads deliberately skipped), so retrieval is
  keyword-index only. Any claim about semantic quality would be unverified.
- **Backup:** upstream `memory-backup` can push the knowledge base to a
  private GitHub repo; that requires the user's own auth and, if used, must
  stay private — memory contents are never published.
