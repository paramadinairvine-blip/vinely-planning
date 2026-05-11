# Epic 4: Categories & Tags — Stories 4.1 – 4.4

Status: 4.1 + 4.2 + 4.3 done. 4.4 partial (schema in place, UI wiring deferred).

## 4.1 Default Categories Seeded
- `default_categories.dart`: 9 Indonesia-fit defaults (Makan & Minum / Transport / Belanja Bulanan / Shopping / Tagihan / Hiburan / Kesehatan / Keluarga / Lainnya) with brand icons + sage/terracotta-palette colors.
- `CategoryRepository.seedDefaultsIfEmpty()` is idempotent (no-ops when ≥1 category exists). Wired via `categoriesSeedProvider` which `activeCategoriesProvider` eagerly watches → defaults exist before any picker reads.

## 4.2 Custom Category CRUD
- `CategoryListScreen` from Settings → Organisasi → Kategori (FAB to add, tap row to edit).
- `CategoryFormScreen` with name + 8-swatch color picker. Default categories cannot be deleted (delete button hidden).
- Soft delete via `isActive = false` so historical transactions retain their categoryId until manual clean-up.

## 4.3 Tag Management
- `tag_list_screen.dart`: text field + Tambah button + `Wrap` of `InputChip`s with `onDeleted`.
- UNIQUE constraint on `tags.name` already in schema (Story 1.3). Insert collisions caught and toasted ("Tag X sudah ada atau gagal disimpan.").

## 4.4 Per-Wallet Default Category — Schema in place, UI deferred
- Schema bumped to **v2** with additive `default_category_id INTEGER NULL` on `wallets`. Migration adds the column on upgrade; new installs `m.createAll()` includes it.
- Wallet form does not yet surface this — picker UI deferred to Epic 5 polish pass (when category picker UI exists in confirm sheet, it can reuse the same widget). The data layer is ready: any feature that wants to pre-fill the category for a wallet just reads `wallet.defaultCategoryId`.

## Tests
- `category_repository_test.dart`: seed 9 / idempotent / insert+deactivate / Indonesia names present. 117/117 total.

## Deferred
- 4.4 UI wiring (capture flow auto-fill from wallet default).
- Category picker bottom sheet for the confirm sheet (currently no picker — confirm sheet does not persist categoryId yet either; that wiring lands together with 4.4 polish).
- Subcategory tree UI (`parent_id` column exists but no UI for it — Phase 2).
