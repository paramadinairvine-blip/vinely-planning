# Story 2.5: Lump-Sum Entry

Status: done (autonomous — split-by-category deferred to Story 4.2)

## Summary
Lump-sum is just normal entry via CaptureConfirmSheet with a manually keyed total. Entry point is the `add_card_outlined` icon button inside CaptureTextbox suffix → opens the sheet with a placeholder ParsedTransaction (amount=0, merchant="lump sum"). User fills jumlah + merchant + wallet → saved with `source = 'lump_sum'`.

## Deferred
- **Split-to-multiple-categories modal** — needs Category CRUD (Story 4.2) before it can be meaningful. The lump sum row writes with categoryId = null today, which Story 4.2's "Uncategorized" pseudo-category handles.
- **Date range** — current sheet has single date picker only; multi-day range would conflict with the `occurred_at` schema's single timestamp. If ever needed, model as N transactions sharing a tag.
