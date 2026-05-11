# Story 2.6: Smart Suggestions Engine

Status: partial (parser-based hints shipping; history-based deferred to post-MVP)

## Shipped today
- `NLParser` produces `categoryHint` via keyword dictionary covering ~80 Indonesian merchant/keyword strings across 7 categories (Makan & Minum / Transport / Shopping / Tagihan / Hiburan / Kesehatan / Belanja Bulanan).
- `CaptureTextbox` shows the hint as a live preview chip so the user sees it before opening the confirm sheet.

## Deferred to post-MVP
- **History-based last-used hint** per merchant — needs ≥10 transactions to be meaningful (per AC). The data layer is ready: `TransactionRepository` already streams transactions; a future `SuggestionEngine` will:
  - Build a map of merchant prefix → (most-frequent categoryId, most-frequent walletId)
  - Time-of-day weighting (morning/lunch/dinner buckets)
  - Return best guess + confidence; confidence < threshold → empty fields per AC4 ("tidak ada sugar-coating")
- **Family/recipient detection** — needs contact list integration or manual tagging (Phase 2 territory).

The parser hint is a strong floor; the history engine layers on top without breaking existing UX.
