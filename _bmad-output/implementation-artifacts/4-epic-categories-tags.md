# Epic 4: Categories & Tags — Stories 4.1 – 4.4

Status: 4.1 + 4.2 + 4.3 + 4.4 done.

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

## 4.4 Per-Wallet Default Category — DONE
- Schema bumped to **v2** with additive `default_category_id INTEGER NULL` on `wallets`. Migration adds the column on upgrade; new installs `m.createAll()` includes it.
- `WalletFormScreen` now has an "_DefaultCategoryPicker" dropdown (optional, "— Tidak ada —" leaves it null) backed by `activeCategoriesProvider`. Saved on both create + update flows (insert helper followed by an immediate `update()` patch when needed, since the insert helper has a narrow surface).
- `CaptureConfirmSheet` reads `wallet.defaultCategoryId` and pre-selects the category dropdown when the user picks a wallet (suppressed once they manually override the category). The dropdown is added separately from the parser hint so the two signals don't fight.
- A `_CategoryPicker` in the confirm sheet defends against stale category ids (soft-deleted categories) by coercing the dropdown's initialValue back to null when the id no longer exists in `activeCategoriesProvider`.

## Tests
- `category_repository_test.dart`: seed 9 / idempotent / insert+deactivate / Indonesia names present. 117/117 total.

## Deferred
- Subcategory tree UI (`parent_id` column exists but no UI for it — Phase 2).
