# Second Temple Translation Project

A Second Temple Judaism-informed English translation of the Septuagint (LXX), starting with Genesis. Extracts translation methodology from a ~8.5M word podcast+book corpus and applies it systematically to the Greek text.

## Two-Repo Structure

This project is split into two repositories:

- **This repo** (`kitfox-agent/second-temple`) — project management, planning, memory, and high-level orchestration.
- **Dev repo** (`kitfox-agent/second-temple-dev`) — tools, scripts, corpus, lexicon, and translation output.

## Quick Start

To set up the development environment, clone the dev repo into the `dev/` directory:

```bash
git clone git@github.com:kitfox-agent/second-temple-dev.git dev
```

All technical work, including running tools and scripts, should be done within the dev repo.

## Current Status

- **Alpha complete**: Infrastructure, corpus ingestion, and translation viewer are all functional.
- **Intake redesign complete**: 3-column workbench layout, attention inbox, and tree sorting implemented.
- **Testing**: 217 tests (198 bun + 19 Playwright) passing.
- **History**: 39 commits in the dev repo.
