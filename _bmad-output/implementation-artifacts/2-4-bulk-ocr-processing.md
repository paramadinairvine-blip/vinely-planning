# Story 2.4: Bulk OCR Processing

Status: deferred (HP-only feature, scaffold only)

Same deferral rationale as Story 2.3. Once single-image OCR lands, bulk processing is a loop wrapping the same `MlKitOcrService.extractText()` + queue manager. UX: image_picker multi-image → list with per-image progress + per-image confirm sheet. Implement together with Story 2.3 in the device-verification session.
