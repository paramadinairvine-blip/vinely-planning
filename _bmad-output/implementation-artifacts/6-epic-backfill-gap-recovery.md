# Epic 6: Backfill & Gap Recovery — Stories 6.1 – 6.3

Status: all done (autonomous mode)

## 6.1 Gap Detection
`GapDetector` queries `MAX(occurred_at)` from non-transfer transactions. Reports a `GapInfo` (start, end, dayCount) when the last entry is ≥ `kGapThresholdDays` (2 days) before today. Shipped as `gapInfoProvider` and `shouldShowBackfillBannerProvider`.

## 6.2 Backfill Flow Screen
`BackfillScreen` shows the gap range + 3 OptionCards (Foto struk bulk → toast "Phase 2"; Lump-sum → dismisses + hints user to use CaptureTextbox lump-sum icon; Tandai tidak tercatat → confirmation flow).

## 6.3 "Tidak Tercatat" Status
"Tandai tidak tercatat" stores the range key in shared_preferences (`kAcknowledgedRangeKey`). Banner suppresses that range forever. No guilt-trip copy.

## Banner
`BackfillBanner` widget sits at the top of Home above NetWorthHero when `shouldShowBackfillBannerProvider` resolves to a GapInfo. Cream/amber bg (uses VinelySemanticColors.warning), explicit copy "Ada N hari belum tercatat. Mau bantu rekonsiliasi sekarang?", with "Nanti" (dismisses for today) and "Bantu" (opens BackfillScreen) actions.

## Dismissal model
- "Nanti" → persists today's yyyymmdd; banner returns tomorrow if gap still exists.
- "Tandai tidak tercatat" → persists range key; banner won't show for this specific range again.

## Deferred
- Per-day fine-grained "untracked" marker (currently a coarse range-level acknowledgement). Sufficient for MVP UX intent.
- Bulk OCR (Story 2.4) integration with date-range pre-fill — toast placeholder for now.
