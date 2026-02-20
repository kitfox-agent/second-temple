# MEMORY.md - Long-Term Project State

_Last updated: 2026-02-20 (repo split)_

## Current Phase: Alpha Complete → Manual Tasks + Layer 3

The alpha plan (20 implementation tasks + 4 verification tasks) is **fully complete** as of 2026-02-19. 39 commits on main. 217 tests (198 bun + 19 Playwright) pass. 0 `as any` in production code.

### What Was Built (Alpha)

| Component | Status | Details |
|-----------|--------|---------|
| Corpus Ingestion Tool | ✅ | Express app (port 3000) — queue URLs, download audio, multi-provider transcription, dark theme dashboard |
| Intake Dashboard Redesign | ✅ | 3-column workbench, attention inbox, tree sorting, 19 Playwright E2E tests |
| Searchable Corpus | ✅ | ~2M words (81 LoS + 5 books), FTS5 search, 1,578 verse refs indexed |
| Lexicon DB | ✅ | 295 lemmas, 49 renderings, 17 NKJV divergences, 10 Tier 1 seed words |
| Genesis 1-3 Translation | ✅ | 80 verses, Layer 1 interlinear (1853 words), Layer 2 phrase — Layer 3 template ready |
| Translation Viewer | ✅ | Express app (port 3001) — hover Greek for lexicon, toggle layers, expand verse comparison |
| Extraction Pipeline | ✅ | LLM assertion extractor (dry-run ready), WCG verse index, Whisper post-processing |

### Remaining Manual Tasks (Michael only)
1. **Task P**: Pick transcription provider + add API key to ingestion UI. DeepInfra ($0.00045/min) is cheapest; OpenAI Whisper ($0.006/min) is simplest if Michael already has a key. NOT required for extraction (extractor uses Claude/Anthropic).
2. **Task 15 Step 1b**: Trigger WCG transcription through corpus ingestion UI (port 3000) — click "Transcribe Selected"
3. **Task 17 Step 4**: F1 calibration — manually tag ~50-100 assertions in a few LoS transcripts, compare to LLM output, compute F1 score to establish trust threshold
4. **Layer 3**: Write human-authored translations in `translation/genesis-1-3/layer-3-drafts/` (template at `layer-3-template.md`)

### Open Questions / Issues Flagged by Michael (2026-02-19)
- **UI deployment**: Alpha plan said "localhost only" but Michael wants translation viewer on Cloudflare. Ingestion tool stays local (filesystem, sqlite). Viewer could be Cloudflare Pages (static export) or Workers + D1. Needs a plan.
- **DeepInfra**: Michael didn't know why it was chosen. Clarified: it's the cheapest transcription option, not the extraction LLM. Optional — OpenAI Whisper works too.

### What's Next (after manual tasks)
- WCG transcription unlocks the full ~5.8M word primary corpus
- F1 calibration enables trusted automated extraction from WCG
- Translation viewer → Cloudflare Pages/Workers deployment
- Layer 3 authoring is the first real scholarly output — Michael writes, pipeline validates

### Key Decisions

**Repo Structure**
- **Repo Structure**: Dev work in `kitfox-agent/second-temple-dev`, project management in `kitfox-agent/second-temple`

**Corpus**
- WCG is primary corpus (~5.8M words), not LoS
- No single Greek source text — extract rendering decisions directly from De Young's output
- Rahlfs 1935 via CATSS sufficient for LXX Genesis; CenterBLC/LXX for Text-Fabric workflow
- LoS transcripts already scraped — imported directly (already `.md`, no pipeline needed)
- 5 EPUBs in `corpus/books/`: imported; rebuild script at `dev/scripts/rebuild-corpus-local.sh`
- **corpus.db committed to git** (contains paid WCG transcription data, can't regenerate)

**Schema / Lexicon**
- SQLite lexicon with 7 tables (lemma, word_family, rendering, divergence, context_note, cognate, lemma_assertion)
- Columns: `rendering.status` (provisional/reviewed/confirmed), `rendering.source_date`, `rendering.superseded_by`
- `lemma.tier INTEGER DEFAULT 4`
- `source_ref` format: `{type}:{corpus_source_id}` e.g. `los:42`, `wcg:183` — stays TEXT
- Multi-author schema: `author` table + `author_id FK` on `corpus_source`; De Young is `role='primary'`

**Rendering / Contradiction Policy**
- Newer rendering surfaces as `provisional`, Michael reviews/approves/rejects, old kept via `superseded_by`
- Full provenance always logged; old renderings never deleted

**Translation Layers**
- Layer 1: word-for-word interlinear
- Layer 2: phrase-level translation
- Layer 3: modern English — **LLM generates (using Opus) with: extracted rendering decisions from corpus, theological concepts pulled from Fr. Stephen's translations, WCG passage context. Michael reviews + approves in the translation viewer UI (not file-based). NOT generic AI output — corpus extraction is what makes it informed. NOT ready to build yet — depends on WCG transcription + extraction pipeline being populated first. Genesis 1:1, 1:2, etc. worked through sequentially.**

**Trust / Automation**
- Trust calibration: manual baseline → F1 scoring → thresholds (0.7/0.85/0.93) → progressive automation
- No auto-spend: every paid API call requires explicit UI button click
- Witness languages: Ge'ez, Old Church Slavonic, Old Georgian only (hard no on Syriac/Armenian/Coptic)

**Seed Words**
- Tier 1 (10): pistis, dikaiosyne, dikaioo, charis, nomos, hamartia, sarx, metanoia, soteria, hilasterion

**Git**
- Straight to main; no branching overhead
- corpus.db committed (not gitignored)

### Tools & Infrastructure
- Corpus Ingestion: `http://localhost:3000` (port 3000, `dev/tools/corpus-ingestion/`)
- Translation Viewer: `http://localhost:3001` (port 3001, `dev/tools/translation-viewer/`)
- Lexicon DB: `dev/lexicon/lexicon.db`
- Corpus DB: `dev/corpus/corpus.db`
- DeepInfra: Michael needs to create account (for LLM extraction)

### Prior Sessions (archived)
- Prometheus (OpenCode): `ses_390ca2c50ffeqmm2ahLEJ7aTTs` — completed alpha plan (archived)
- Dev work now lives in kitfox-agent/second-temple-dev
