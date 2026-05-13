# Story 2.6: Smart Suggestions Engine

Status: DONE.

## Shipped
- Parser-based hint (already shipping):
  - `NLParser` produces `categoryHint` via keyword dictionary covering ~80
    Indonesian merchant/keyword strings across 7 categories.
  - `CaptureTextbox` shows the hint as a live preview chip before opening
    the confirm sheet.

- History-based engine:
  - `lib/features/capture/domain/suggestion_engine.dart` — pure-Dart
    `SuggestionEngine`:
    - Normalizes merchant strings (lowercase / trim / collapse whitespace /
      strip trailing punctuation).
    - Buckets by normalized merchant, then prefix-contains matches in either
      direction so "starbucks margocity" hits the "starbucks" bucket and
      vice versa.
    - Returns `Suggestion(categoryId, walletId, confidence, sampleSize)`.
    - Two thresholds: `kMinHistorySamples = 10` (PRD: ≥10 transactions to
      be meaningful) and `kMinConfidence = 50` (winner must hold ≥50% share
      to count). Below either → categoryId stays null, `hasSignal == false`,
      "no sugar-coating" per AC4.
  - `TransactionRepository.watchHistoryForSuggestions({limit = 500})` +
    `suggestionHistoryProvider` give the engine a wide enough window without
    bloating the home feed.
  - `CaptureConfirmSheet` watches the provider, runs the engine against the
    parsed merchant, and applies category + wallet hints exactly once (the
    `_suggestionApplied` flag prevents thrash on rebuilds). User overrides
    are respected via `_categoryManuallySet` / `_walletManuallySet`.
  - A "Saran dari riwayat (xx%)" chip surfaces above the wallet picker when
    a hint actually fires — gives the user a visible signal that the
    suggestion is from history, not the parser.

## Tests
- `test/features/capture/suggestion_engine_test.dart` — 7 cases:
  null/empty query, below-threshold returns no signal, exact match with ≥10
  samples wins, mixed-merchant vote (8/2 → 80% confidence), case+whitespace
  insensitive, prefix containment, below-confidence threshold drops the
  category.

## Deferred to post-MVP
- **Family/recipient detection** — needs contact integration or manual
  tagging (Phase 2).
- **Time-of-day weighting** (morning vs. dinner buckets) — current engine
  is merchant-only; the lift over merchant-only isn't worth the complexity
  for MVP.
