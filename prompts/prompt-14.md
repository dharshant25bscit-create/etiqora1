# Prompt 14 — 2026-12-28 14:36 IST

> let users save tips to a favorites  list .

## Actions Taken
- Created `FavoritesController` (`lib/providers/favorites_controller.dart`) using `ChangeNotifier` to track saved tip IDs and resolve saved `(Culture, EtiquetteTip)` entries.
- Wired `FavoritesController` across the app with live badge count on the Saved tab and heart toggle buttons on every etiquette tip card.
- Upgraded `SavedScreen` into a full **Favorites** list with remove button, category/culture tags, tap-to-open culture page, and empty state.

