# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [2.3.6] - 2026-12-21

### Fixed

- The frustration dashboard groups compact Claude and GPT revisions with their full forms.
- The model catalog distinguishes the Argon, Carbon, Hydrogen, and Neon Gemini families.
- The catalog maps the affected DeepSeek Flash and Kimi Code aliases to DeepSeek V4.1 Flash and Kimi K3.1 Pro.

### Changed

- Updated OpenTUI Core, Solid, and Keymap together to 0.9.18.
- Updated `@opencode/plugin` to 2.6.3, Babel Core and the TypeScript preset to 8.1.8, and `@types/node` to 26.6.12.

## [2.3.5] - 2026-12-14

### Fixed

- The frustration dashboard groups Databricks Claude with the matching Anthropic model revision.
- The model catalog recognizes Amazon Ergo, MiniMax M4, and Xiaomi MiMo IDs across providers.

## [2.3.4] - 2026-12-14

### Changed

- Updated OpenTUI Core, Solid, and Keymap together to 0.9.17.
- Updated `@opencode/plugin` to 2.4.6 and `@babel/core` and `@babel/preset-typescript` to 8.1.5.

## [2.3.3] - 2026-12-05

### Fixed

- The frustration dashboard groups Verda's DeepSeek V4.1 Flash and Kimi K3.1 Pro aliases with their canonical model revisions.

### Changed

- Updated OpenTUI Core, Solid, and Keymap together to 0.9.12 so the plugin uses one Core version.
- Updated `@opencode/plugin` to 2.4.3, `@types/node` to 26.6.11, `@babel/core` to 8.1.4, and the GitHub release action to 3.0.5.

## [2.3.2] - 2026-11-29

### Changed

- The frustration dashboard shows the model table by default. When the regex filter hides rows, the page explains how to show them.
- The judge defaults to the prompt's selected model and falls back to the host default. The judge panel notes that free models often fail JSON output.

## [2.3.1] - 2026-11-25

### Changed

- Dependency refresh: @opentui/core, @opentui/keymap, and @opentui/solid to 0.9.9; @opencode-ai/plugin to 1.19.6; @opencode/plugin to 2.4.1; @types/node to 26.6.10; @types/bun to 1.4.5; @babel/core to 8.1.3.

## [2.3.0] - 2026-11-15

### Added

- Judge runs use host-reported token usage and cost when available.
- The per-request cost prefers the host-reported cost, otherwise bills the actual input, output, reasoning, cache-read, and cache-write tokens at the effective time-based rates; the pre-run estimate remains the fallback.

### Changed

- The v1 judge transport returns the assistant message cost and tokens.
- The v2 transport returns the extended stateless generate response when the host provides it; older hosts keep the estimate.
- Pricing cards include cache-read and cache-write rates.

## [2.2.2] - 2026-11-14

### Changed

- Expose the upstream logical id, thinking variant, and effort tier on classified models.
- Throw `AmbiguousIdentityError` in strict classification; the dashboard merge keeps lenient behavior.
- Keep expiring upstream aliases active when no observation time is supplied.
- Track the discovery-only taxonomy file in `upstream.json`.

### Fixed

- The upstream watch compares file content instead of commit ids, so no-op commits no longer reopen the watch issue.

## [2.2.1] - 2026-11-15

### Fixed

- Zero profanity on long prompts to match upstream scoring.
- Use upstream dated and off-peak rates for the five models with time-based pricing; all other models keep the host flat rate.

## [2.2.0] - 2026-11-15

### Changed

- Port the full oh-my-pi catalog taxonomy: all 21 classes, class matchers, family and revision rules, variant-collapse rules, and reviewed identity overrides.
- Vendor the upstream frustration judge prompt file so future prompt changes remain tracked.
- Refresh the reviewed upstream pins in `upstream.json`.

## [2.1.2] - 2026-11-14

### Changed

- Dependency refresh: @opentui/core, @opentui/keymap, and @opentui/solid to 0.9.0; @opencode/plugin to 2.3.0; @opencode-ai/plugin to 1.19.5; @babel/core to 8.1.2; @babel/preset-typescript to 8.0.7; babel-preset-solid to 1.9.19; @types/node to 26.6.6.
- Remove the scrollbar thumb workaround that patched OpenTUI 0.6 internals; OpenTUI 0.8 and later size the thumb natively.

### Fixed

- Force effect to 4.1.0, seroval to 1.8.1, seroval-plugins to 1.8.0, and zod to 4.6.7 with npm overrides so the known advisories clear; `npm audit` reports no high or critical vulnerabilities.

## [2.1.1] - 2026-10-23

### Changed

- Dependency refresh: @opentui/core, @opentui/keymap, and @opentui/solid to 0.6.7; @opencode-ai/plugin to 1.19.4; @opencode/plugin to 2.1.3; @types/bun to 1.4.4.

### Fixed

- Force effect to 4.0.1 with an npm override so the toml advisories from the @opencode-ai/plugin dependency chain clear; `npm audit` reports no vulnerabilities.

## [2.1.0] - 2026-10-10

### Added

- Model rows merge by catalog identity (class/family/revision) using a reviewed subset of the pi-catalog taxonomy rules; DeepSeek V4 Flash variants from different providers now share one row, matching upstream's grouping (can1357/oh-my-pi#14199).
- The judge adapts concurrency from 32 up to 256 requests, retries with a 250 ms backoff, batches verdict writes (64 per transaction or every 500 ms), and shows a rate and in-flight count while judging.

### Changed

- Refreshed @opentui packages to 0.5.17 and the remaining Dependabot bumps; solid-js updates are ignored while @opentui/solid pins it to exactly 1.9.12.

### Fixed

- The v2 judge sends the system prompt with the prompt text.
- Forced seroval and seroval-plugins to 1.6.9 for GHSA-p6vx-979v-rg4c (critical).

## [2.0.0] - 2026-10-04

### Added

- Frustration dashboard: `/frustration` reports how often user messages sound annoyed, aimed at the assistant, or angry, per model version.
- LLM judge: a chosen model rates each user message; verdicts are cached by prose hash and unjudged messages fall back to regex signals.
- Judge run controls: model picker, cost estimate, progress, cancel, and a circuit breaker after repeated failures.
- Per-message stats store in Mouth's state directory (`stats.db`): scans ingest every user message with its prose, hash, signals, model, and provider; pending judging and dashboard tallies run as SQL over it.

### Changed

- Pinned upstream references to `dfbf3cc`; track `FrustrationRoute.tsx` instead of the removed `BehaviorRoute.tsx`.

### Removed

- The `/behavior` dashboard and slash command; `/frustration` is now the only dashboard, matching upstream's redesign.

## [1.1.0] - 2026-09-05

### Added

- Global scope: press `g` in the dashboard to toggle between the current
  project and every session across all projects; global reads OpenCode's
  SQLite database directly via `bun:sqlite` (the embedded Bun runtime does
  not implement `node:sqlite`)
- `scope` configuration option (`project`, `directory`, or `global`) to
  pick the starting scope
- Per-session metrics cache keyed by session row counts, so rescans only
  re-read sessions that changed; the first global scan pays once, later
  ones are near-instant
- Batched scanning that yields between batches so the progress bar stays
  live while scanning
- By-model table caps at 12 rows with an overflow hint; the long tail
  stays reachable through the model filter

### Fixed

- Scrollbar thumb now reflects the real scroll distance: opentui clamped
  it to half the track regardless of range, and panel backgrounds hid it
  outside the gap rows
- Dashboard header keeps its spacing when the by-model table grows long
- Model table no longer overflows into the scrollbar column

### Changed

- Development dependencies updated: @opentui packages to 0.5.10 in
  lockstep, @opencode-ai/plugin to 1.18.25, @types/node to 26.4.1;
  Dependabot no longer proposes @opentui bumps (they are host-provided
  and bumped manually in lockstep)

## [1.0.1] - 2026-08-28

### Added

- Contract tests for the built bundle: valid ESM, imports restricted to
  host-provided modules, no dynamic imports
- End-to-end installer tests covering fresh install, config preservation,
  reinstall idempotency, and uninstall
- Cross-platform CI job running the suite on macOS and on the oldest
  supported Node version

### Changed

- Release script now works with the protected default branch: it opens a
  release PR, squash-merges it once checks pass, and tags the squash commit
- Development dependencies updated: @opentui packages to 0.5.8 in lockstep,
  solid-js to 1.9.15, TypeScript to 7

## [1.0.0] - 2026-08-28

### Added

- `/behavior` command and full-screen TUI dashboard for OpenCode
- Behavior metric engine ported from oh-my-pi (`packages/stats/src/user-metrics.ts`, MIT):
  yelling (CAPS), profanity with a curated word list, anguish, negation, repetition, and blame
- Assistant-side analyzer that scores profanity and yelling in model replies
  without the user-tuned prose-length guard
- Profanity counts in user messages of any length. This deviates from
  oh-my-pi, which zeroes all signals on prompts with three or more prose
  lines; Mouth keeps that guard only for the emotional signals
- Prose-only scoring: code fences, inline code, XML tags, URLs, quoted lines,
  and file mentions never count toward signals
- Two dashboard views toggled with `tab`: **you** (your prompts, OMP parity)
  and **model** (the model's replies, dirty vocabulary, favorite word)
- Time range filter (`1`-`5`: 24h, 7d, 30d, 90d, all) applied to every panel
- Model filter (`f`) backed by the native OpenCode select dialog
- Trend chart with metric cycling (`m`) and automatic day-bucketing so wide
  ranges stay within 15 bars
- Summary cards, per-model rate table, signal breakdown panel, and
  top-offenders word list
- Per-word profanity tallies aggregated across the scanned range
- Session scanning through the OpenCode SDK with progress display,
  concurrency limit, per-session failure tolerance, and subagent exclusion
- Live theme support: all colors read reactively from the active OpenCode theme
- Build step (`npm run build`) that compiles Solid JSX with the same Babel
  options OpenCode's runtime loader uses and bundles to `dist/tui.js`
- One-line installer with release, clone, and uninstall modes that manages a
  marked plugin entry in `~/.config/opencode/tui.jsonc`
- Release helper script for version bumps, checks, tagging, and pushing
- CI workflow covering ShellCheck, typecheck, build, and tests
- Release workflow that attaches `tui.js` and the npm tarball to GitHub releases
- Upstream watch workflow that opens an issue when oh-my-pi changes its
  behavior feature, pinned in `upstream.json`
- Dependabot configuration for npm and GitHub Actions updates
- Behavioral test suite for the metric engine and aggregation run by `node --test`
