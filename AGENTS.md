# AGENTS.md — Second Temple (Project Management)

## OVERVIEW
Project management layer for the Second Temple Translation Project. Dev work lives in a separate repo.

- **This repo**: Planning, memory, project status, orchestration
- **Dev repo**: `kitfox-agent/second-temple-dev` — tools, scripts, corpus, lexicon, translation
- **Local dev access**: The `dev/` directory is gitignored. If missing, clone it:
  `git clone git@github.com:kitfox-agent/second-temple-dev.git dev`

## EVERY SESSION
1. Read this AGENTS.md
2. Read `PROJECT.md` — project overview, milestones, decisions
3. Read latest `memory/YYYY-MM-DD.md` — what happened last
4. Read `MEMORY.md` — long-term state and manual task queue
5. Check `dev/.sisyphus/plans/` for active dev work plans (if dev/ is cloned)

## STRUCTURE
```
second-temple/
├── AGENTS.md          # This file — Kit's session startup
├── PROJECT.md         # Project overview, milestones, key decisions
├── MEMORY.md          # Long-term project state
├── README.md          # Public project description
├── memory/            # Daily work logs (YYYY-MM-DD.md)
└── dev/               # GITIGNORED — clone of kitfox-agent/second-temple-dev
```

## SCOPE
**IN**: Project management, planning, memory, orchestration, status tracking, decision records
**OUT**: Dev work (code, tools, scripts, corpus processing) — that's in the dev repo

## WHERE TO LOOK
| Task | Location | Notes |
|------|----------|-------|
| Project overview | `PROJECT.md` | Milestones, decisions, status |
| Long-term state | `MEMORY.md` | What's built, what's next, manual tasks |
| Daily logs | `memory/YYYY-MM-DD.md` | Session-by-session work records |
| Dev work plans | `dev/.sisyphus/plans/` | Active Sisyphus plans (if dev/ cloned) |
| Dev architecture | `dev/docs/architecture.md` | System design (if dev/ cloned) |

## TOOLS & INFRASTRUCTURE
- Corpus Ingestion: `http://localhost:3000` (in dev repo, `dev/tools/corpus-ingestion/`)
- Translation Viewer: `http://localhost:3001` (in dev repo, `dev/tools/translation-viewer/`)
- Lexicon DB: `dev/lexicon/lexicon.db`
- Corpus DB: `dev/corpus/corpus.db`

## CONVENTIONS
- Memory logs: `memory/YYYY-MM-DD.md`
- Decisions go in `PROJECT.md` Decisions Log
- Long-term state updates go in `MEMORY.md`

## KEY PROJECT CONTEXT

**Vision**: Public product translating LXX into English through Second Temple Judaism lens. Free + paid tiers (TBD).

**North Star**: For every Greek word, ask what it means in Second Temple Jewish context, how ancient Orthodox traditions understood it, how Western tradition distorted it, and what modern English recovers the original meaning.

**Current Phase**: Alpha complete. Intake redesign complete. Next: WCG transcription + Layer 3 generation.

**Manual Tasks Remaining (Michael)**:
1. Pick transcription provider + add API key
2. Trigger WCG transcription (~577 episodes, ~$16 via DeepInfra)
3. F1 calibration (tag ~50-100 assertions manually)
4. Layer 3 authoring (LLM generates, Michael reviews/approves verse-by-verse)

**Anti-Patterns**:
- NEVER name Fr. Stephen De Young in the product
- NEVER derive translations from NETS, OSB, or EOB
- NEVER rush — quality over speed, this is scholarship
