# PROJECT.md — Second Temple Translation Project

_Last updated: 2026-02-19_

## Vision

A public product that translates the Septuagint (LXX) into English through a Second Temple Judaism hermeneutic lens. Free + paid tiers (paywall structure TBD). Extracts Fr. Stephen De Young's translation methodology from his corpus (~8.5M words) and applies it systematically to the Greek text.

## Current Status: Alpha Complete

The alpha plan (20 implementation tasks + 4 verification tasks) is **fully complete** as of 2026-02-19. 39 commits on main. 217 tests (198 bun + 19 Playwright) pass. 0 `as any` in production code.

## What's Built

| Component | Details | Status |
|-----------|---------|--------|
| Corpus Ingestion Tool | Express app (port 3000) — queue URLs, download audio, multi-provider transcription, dark theme dashboard | ✅ Done |
| Intake Dashboard Redesign | 3-column workbench layout, attention inbox, tree sorting, Playwright E2E tests | ✅ Done |
| Searchable Corpus | ~2M words (81 LoS + 5 books), FTS5 search, 1,578 verse refs indexed | ✅ Done |
| Lexicon DB | 295 lemmas, 49 renderings, 17 NKJV divergences, 10 Tier 1 seed words | ✅ Done |
| Genesis 1-3 Translation | 80 verses, Layer 1 interlinear (1853 words), Layer 2 phrase — Layer 3 template ready | ✅ Done |
| Translation Viewer | Express app (port 3001) — hover Greek for lexicon, toggle layers, expand verse comparison | ✅ Done |
| Extraction Pipeline | LLM assertion extractor (dry-run ready), WCG verse index, Whisper post-processing | ✅ Done |

## Manual Tasks Remaining

1. **Task P** — Pick transcription provider + add API key to ingestion UI. DeepInfra ($0.00045/min) cheapest; OpenAI Whisper ($0.006/min) simplest if key already exists.
2. **WCG Transcription** — Trigger via corpus ingestion UI (port 3000) → "Transcribe Selected". ~577 episodes, ~$16 via DeepInfra.
3. **F1 Calibration** — Manually tag ~50-100 assertions in LoS transcripts, compare to LLM output, compute F1 score to establish trust thresholds (0.7/0.85/0.93).
4. **Layer 3 Authoring** — LLM generates (Opus) using extracted rendering decisions + WCG passage context. Michael reviews + approves verse-by-verse in translation viewer UI. NOT ready until WCG extraction pipeline is populated.

## What's Next

WCG transcription → F1 calibration → full extraction from ~5.8M word corpus → Layer 3 generation → translation viewer deployment (Cloudflare Pages/Workers)

---

## The Three Layers

1. **Interlinear** — Greek word → morphology → glosses → De Young rendering options. Mechanical, precise.
2. **Phrase-level** — Clause-by-clause translation using lexicon renderings. Shows the compositional logic.
3. **Modern English** — Fluent, readable English that captures Second Temple meaning. LLM-composed (Opus), grounded in extracted rendering decisions and WCG passage context, reviewed and approved by Michael verse-by-verse in the translation viewer UI. NOT generic AI output — corpus extraction is what makes it informed.

All three layers are visible to the reader. Click any Greek word → see the lexicon entry, the rendering rationale, the NKJV divergence, and the source citation.

## Alpha Milestones

### Alpha-A — "I can use the tools and search the corpus"

| Deliverable | Description | Status |
|-------------|-------------|--------|
| Corpus ingestion tool | Web UI at localhost:3000 for importing URLs, downloading audio, managing transcription queue | ✅ Done |
| Genesis 1-3 Greek text | Extracted from CenterBLC/LXX via Text-Fabric, with full morphological data (80 verses) | ✅ Done |
| LoS + EPUBs searchable | 81 transcripts + 5 books imported into FTS5-indexed SQLite (~2M words) | ✅ Done |
| Lexicon schema | 7-table SQLite database, initialized and tested | ✅ Done |
| Project cleanup | Consolidate PLAN-REVIEW files, update PROJECT.md | ✅ Done |

### Alpha-B — "I can read Genesis 1-3 in three layers"

| Deliverable | Description | Status |
|-------------|-------------|--------|
| WCG corpus | ~577 episodes transcribed via API (DeepInfra, ~$16), searchable | ⏳ Manual task |
| Tier 1 lexicon | 10 seed words fully populated with renderings, divergence, context notes | ✅ Done (295 lemmas, 49 renderings) |
| Assertion extraction | LLM-based extraction with queue-by-book, spot-check validation | ✅ Pipeline built — awaiting WCG corpus |
| Genesis 1-3 translation | Three-layer output with lexical apparatus, viewable in browser | ✅ Layers 1-2 done; Layer 3 awaiting WCG |
| Translation viewer | Web-based viewer (not CLI) showing all three layers with clickable Greek words | ✅ Done |

## Key Decisions

| Decision | Rationale |
|----------|-----------|
| WCG is primary corpus (~5.8M words) | Verse-by-verse commentary, richest source of rendering decisions |
| No single Greek source text | De Young reads manuscripts eclectically; we extract rendering decisions directly |
| Rahlfs 1935 via CenterBLC/LXX for Genesis | Free, morphologically tagged, Python-accessible. Göttingen differences minor for Genesis. |
| API transcription, not local Whisper | $16 via DeepInfra vs weeks of local compute on M4 Mini |
| No automated API spend | ALL paid API calls require explicit user approval via UI |
| Divergence against NKJV only | Not NETS, Brenton, OSB, or EOB |
| Witness languages: Ge'ez, OCS, Old Georgian | Hard no on Syriac, Armenian, Coptic |
| Three-layer translation | Interlinear → phrase → modern English. All visible. |
| Bun runtime | bun:sqlite built-in, bun test for TDD, Express server |
| Translation viewer is web-based | Not CLI — Greek text with morphology and lexicon links needs a visual interface |

## Corpus Sources

| Source | Type | Size | Status |
|--------|------|------|--------|
| Whole Counsel of God podcast | ~577 episodes, solo speaker, verse-by-verse | ~5.8M words (est.) | Need to transcribe via API |
| Lord of Spirits podcast | 81 transcripts (134 total episodes) | ~1.68M words | ✅ Imported and searchable |
| De Young books (5 EPUBs) | Religion of the Apostles, God is a Man of War, etc. | ~384K words | ✅ Imported and searchable |

## Anti-Patterns (Hard Rules)

| Rule | Rationale |
|------|-----------|
| **NEVER** name Fr. Stephen De Young in the product | Focus on methodology, not personality |
| **NEVER** derive translations from NETS, OSB, or EOB | Must be original from Greek |
| **NEVER** use CATSS/CenterBLC data commercially without license | Academic/non-commercial use only |
| **NEVER** discard EPUB footnotes/endnotes | Scholarly citations are critical |
| **NEVER** use Syriac, Armenian, or Coptic as witness languages | Out of scope for this project |
| **NEVER** treat this as Orthodox dogmatic consensus | This is scholarship, not dogma |
| **NEVER** impose a single Greek source text | Eclectic manuscript reading |
| **NEVER** auto-trigger paid API calls without explicit user approval | Cost control |
| **NEVER** rush — quality over speed | Scholarship requires precision |

## Technical Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   CORPUS INGESTION                       │
│  Web UI (localhost:3000)                                │
│  ├── URL input / RSS bulk import                        │
│  ├── Auto-download audio (free)                         │
│  ├── Manual batch transcription (paid, user-approved)   │
│  └── EPUB extraction (pandoc, footnotes preserved)      │
├─────────────────────────────────────────────────────────┤
│                   CORPUS DATABASE                        │
│  corpus.db (SQLite + FTS5)                              │
│  ├── WCG transcripts (~5.8M words)                      │
│  ├── LoS transcripts (~1.68M words)                     │
│  ├── EPUB extracts (~384K words)                        │
│  └── Full-text search with source attribution           │
├─────────────────────────────────────────────────────────┤
│                   LEXICON                                │
│  lexicon.db (SQLite, 7 tables)                          │
│  ├── word_family → lemma → rendering → divergence       │
│  ├── context_note, cognate, lemma_assertion             │
│  └── Confidence: derived / inferred / independent       │
├─────────────────────────────────────────────────────────┤
│                   LXX GREEK TEXT                         │
│  CenterBLC/LXX (Text-Fabric, Rahlfs 1935)              │
│  ├── genesis-greek.db (word-level morphology)           │
│  └── genesis-1-3-vocab.json (frequency + flags)         │
├─────────────────────────────────────────────────────────┤
│                   TRANSLATION OUTPUT                     │
│  Web viewer (browser-based)                             │
│  ├── Layer 1: Interlinear (Greek → morph → gloss)       │
│  ├── Layer 2: Phrase-level (clause translation)         │
│  ├── Layer 3: Modern English (LLM-composed, approved)   │
│  └── Clickable Greek words → lexicon entries            │
└─────────────────────────────────────────────────────────┘
```

## Seed Words (Tier 1)

| Greek | Transliteration | Our Rendering | Standard (Western) |
|-------|----------------|---------------|-------------------|
| πίστις | pistis | faithfulness | faith |
| δικαιοσύνη | dikaiosyne | covenant justice | righteousness |
| δικαιόω | dikaioo | to set right | to justify |
| χάρις | charis | favor / generous gift | grace |
| νόμος | nomos | Torah / instruction | law |
| ἁμαρτία | hamartia | missing the mark / corruption | sin |
| σάρξ | sarx | mortality / corruptible nature | flesh |
| μετάνοια | metanoia | transformation of mind | repentance |
| σωτηρία | soteria | deliverance / rescue | salvation |
| ἱλαστήριον | hilasterion | mercy seat | propitiation |

## Technical Environment

- **Runtime**: Bun (JavaScript/TypeScript)
- **Database**: bun:sqlite (built-in)
- **Web Server**: Express.js
- **Testing**: bun test (TDD) + Playwright (E2E) — 217 tests passing
- **Transcription API**: DeepInfra, fal.ai, or OpenAI
- **Text Processing**: Python with Text-Fabric for LXX parsing
- **Hardware**: Mac Mini M4, 16GB RAM

## Decisions Log

### Phase Decisions
- 2026-02-17: Project initiated. Genesis 1 as first milestone. De Young as methodology North Star but not named in product.
- 2026-02-18: Consolidated planning across 5 review rounds. Alpha phase structure (M1–M6) adopted.
- 2026-02-19: Alpha complete. 20 tasks, 17 commits, 115 tests. Manual tasks remain (WCG transcription, F1 calibration, Layer 3).
- 2026-02-20: Repo split: dev work moved to kitfox-agent/second-temple-dev. This repo is project management only. Intake redesign completed (3-column workbench, attention inbox, tree sorting, 19 Playwright tests).

### Corpus Decisions
- WCG is primary corpus (~5.8M words), not LoS
- No single Greek source text — extract rendering decisions directly from De Young's output
- Rahlfs 1935 (via CenterBLC/LXX) sufficient for LXX Genesis — Rahlfs differences from other editions minor
- corpus.db committed to git (contains paid WCG transcription data, can't regenerate)

### Lexicon Decisions
- SQLite schema: 7 tables (lemma, word_family, rendering, divergence, context_note, cognate, lemma_assertion)
- Assertion index serves dual purpose: validation AND translation engine cross-check
- Trust calibration: manual baseline → F1 scoring → thresholds (0.7/0.85/0.93) → progressive automation
- Tier 1 seed words (10): pistis, dikaiosyne, dikaioo, charis, nomos, hamartia, sarx, metanoia, soteria, hilasterion

### Translation Output Decisions
- Three-layer output: word-for-word interlinear → phrase-level translation → LLM-generated modern English (reviewed and approved by Michael)
- All three layers visible to user
- Layer 3 is LLM-composed (Opus), grounded in extracted rendering decisions and WCG passage context — NOT generic AI output, NOT human-authored from scratch
- Witness languages: Ge'ez, Old Church Slavonic, Old Georgian (theologically loaded terms only)
