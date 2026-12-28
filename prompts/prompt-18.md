# Prompt 18 — 2026-12-28 14:40 IST

> let the users mark tips as helpful or share them with others .

## Actions Taken
- Created `shareEtiquetteTip()` helper (`lib/utils/share_tip.dart`) using Flutter's built-in clipboard API to copy formatted tips ready to share anywhere offline.
- Extended `FavoritesController` with `helpfulTipIds`, `isHelpful()`, and `toggleHelpful()`.
- Added **Helpful** toggle and **Share** action buttons to every tip card in `CultureDetailScreen` and `SavedScreen`.

