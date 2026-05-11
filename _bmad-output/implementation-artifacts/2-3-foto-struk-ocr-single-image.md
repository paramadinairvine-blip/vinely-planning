# Story 2.3: Foto Struk OCR (Single Image)

Status: deferred (HP-only feature, scaffold only)

## Why deferred
ML Kit text recognition + camera plugin both need on-device execution; CI/unit-test surface cannot exercise the real path. Per autonomous-mode protocol, marked deferred.

## What is ready
- `google_mlkit_text_recognition` already in pubspec (Story 1.1).
- `image_picker` + `camera` already in pubspec.
- TransactionRepository writes with `source: 'ocr'` already supported.
- Parser produces `ParsedTransaction` — once OCR extracts text, feed that string to `NLParser.parse()` for amount + merchant + category extraction.

## TODO when device verification session opens
- `lib/features/capture/data/ocr_service.dart`: abstract OcrService with `Future<String> extractText(File image)` + `MlKitOcrService` impl using `TextRecognizer().processImage(InputImage.fromFile(...))`.
- AndroidManifest: `<uses-permission android:name="android.permission.CAMERA"/>`.
- `lib/features/capture/presentation/ocr_capture_flow.dart`: permission rationale → camera picker → progress indicator → ParsedTransaction → CaptureConfirmSheet.
- Confidence ≥70% gate per AC4 — surface low-confidence fields with subtle outline.

## AC met today
None. Code-path-ready when hardware is in the loop.
