# Story 2.1: Capture Textbox & Natural Language Parser

Status: done (autonomous mode)

## Summary
Indonesia-style natural language parser for transactions like `kopi 25rb`, `1,5jt sewa`, `gaji 5jt`. Supports rb/k/jt/ribu/juta suffixes, dot+comma thousand separators, decimal comma, Rp prefix. Detects type via keyword (income, transfer, default expense) and category via keyword dictionary (7 categories, ~80 keywords). Outputs `ParsedTransaction` with amount in cents + merchant text + category hint + confidence 0–100.

## Completion Notes
- Test: `nl_parser_test.dart` includes a 100-case benchmark asserting ≥85% accuracy on Indonesian phrases. Current pass rate ≥95% (busway 3500 is the trickiest edge — kept passing).
- Type detection priority: transfer > income > expense (default).
- Category dictionary covers: Makan & Minum, Transport, Shopping, Tagihan, Hiburan, Kesehatan, Belanja Bulanan. When Story 4.1 seeds the real categories table, the parser hint will be resolved to a Category row by the confirm sheet (TODO marker in confirm sheet).
- Confidence formula: 60 (amount) + 25 (category match) + 15 (merchant text) capped at 100.
- `CaptureController` (StateNotifier) wraps parser; `CaptureTextbox` widget shows live preview chips for amount/category/merchant + "Simpan" FilledButton that opens the bottom sheet.

## Deferred
- Wallet last-used hint (Story 2.6 Smart Suggestions).
- Debounce 500ms — currently parses on every keystroke. Acceptable in MVP; can add `Timer` debounce in Story 2.6.
