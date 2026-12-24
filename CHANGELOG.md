# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.1.5] - 2026-12-24

### Infrastructure
- The test environment no longer pins `opentelemetry-api`. The pin worked around a fastapi 0.165.x incompatibility, and the tests pass with current fastapi (0.168.4) and `opentelemetry-api` 1.46.2 (#32).

## [0.1.4] - 2026-12-20

### Dependencies
- Update opentelemetry-api requirement (0f99b7b)

## [0.1.3] - 2026-12-04

### Fixed
- **The plugin reports its real version again.** The 0.1.2 release was tagged with `pyproject.toml`, `plugin.yaml` and `dashboard/manifest.json` still at 0.1.1, so the plugin declared the wrong version. These files are now set by the release itself (see Infrastructure).

### Infrastructure
- **Releases roll themselves.** After CI passes on `develop`, the shared `version` workflow (ggrace519/.github v2.1.0) opens a `chore(release): roll changelog into X.Y.Z` pull request. It moves the `[Unreleased]` entries into the next version and sets that version in `pyproject.toml`, `plugin.yaml` and `dashboard/manifest.json` in the same commit. Merging it opens the promotion pull request. A `develop` with no new changelog entries, such as one with only Dependabot bumps, no longer opens a promotion pull request that cannot pass its `release` check (#33). Pull requests into `develop` get a dry-run preview of the next version.

## [0.1.2] - 2026-12-04

### Infrastructure
- **CI is green again.** `opentelemetry-api` 1.46.0 removed the `get_logger` call signature that fastapi 0.165.x's built-in telemetry uses, so every request in the dashboard API tests raised `TypeError`. Because `promote` only runs after a green `ci`, this also stopped the promotion PR from refreshing. The test environment now pins `opentelemetry-api<1.46` until fastapi ships a fix (fastapi/fastapi#16870). The plugin itself is unaffected: its dashboard runs on Hermes's own fastapi (#30).

## [0.1.1] - 2026-11-17
### Fix
- **Fix tags.**

### Infrastructure
- **Releases are automated.** Every push to `main` tags `vX.Y.Z` and publishes the GitHub release from the top dated section of this changelog (the shared `ggrace519/.github` release workflow). On the promotion pull request it runs as a dry run, so a promotion whose `[Unreleased]` entries are not rolled into a new version fails before it can merge.
- The promotion workflow is pinned to `ggrace519/.github` v1.1.0, whose own checkout step runs on Node 24.

## [0.1.0] - 2026-11-07

### Added
- **A codebase map for every project the agent works in.**
  - **Automatic:** on the first visit, a parser-verified import graph (Tree-sitter, 8 languages) is built in a fraction of a second, with no model calls, and put in the system prompt so even the first turn knows the repo's shape.
  - **Kept fresh:** it is refreshed at every session start and after every edit the agent makes.
- **Five map tools:**
  - `graphlm_overview`: hubs, entry points, cycles, freshness;
  - `graphlm_lookup`: what a file does, imports, and is imported by;
  - `graphlm_find`: locate code by keyword;
  - `graphlm_impact`: blast radius, direct or transitive. With `symbol`, it also shows which importers actually use the symbol, with line numbers;
  - `graphlm_cycles`.
- **Module summaries on your own model.**
  - **Where it runs:** once per project, through Hermes's `ctx.llm`, so there are no extra API keys.
  - **When:** automatically only in conversational sessions; `/graphlm enrich` on demand; `enrich: off` disables it.
  - **Routing:** operators can send it to a cheap model via `auxiliary.graphlm_enrich`.
- **Cycle warnings.** When an edit introduces (or removes) an import cycle, the agent is told on its next turn and Desktop shows a toast. Only parser-proven, import-time imports count.
- **Code Map page in Hermes Desktop:**
  - the repo as a live graph;
  - files pulse as the agent reads (accent) or edits (warning) them, with a trail of its path;
  - cycles ringed;
  - a file panel with importers and imports.
- **Commands:** `/graphlm [status|refresh|enrich|path]`, and `hermes graphlm [map|status|list]`.

### Infrastructure
- **Automatic promotion PR:** after CI passes on `develop`, a workflow opens (or refreshes) the single `develop` → `main` pull request summarising what would be released. Merging it stays a manual decision.
- **Test client on `httpx2`:** the dev/CI test deps swap `httpx` for `httpx2` and require `starlette>=1.2` (the first release whose `TestClient` uses it). Starlette 1.10 deprecates driving `TestClient` with plain `httpx`; tests now run warning-free.
- **CI actions on current Node 24 releases:** `actions/checkout` v7, `actions/setup-node` v7, and `astral-sh/setup-uv` pinned to the immutable `v10.3.3`. setup-uv publishes no floating `@vN` tags past v7, so an exact pin is the only way onto current releases; the old v4/v6 actions targeted the deprecated Node 20 runtime.

[Unreleased]: https://github.com/519lab/hermes-graphlm/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/519lab/hermes-graphlm/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/519lab/hermes-graphlm/releases/tag/v0.1.0
