# Prompt 15 — 2026-12-28 14:37 IST

> create a checklist users can follow before visiting a place.

## Actions Taken
- Created `ChecklistController` (`lib/providers/checklist_controller.dart`) generating a tailored 6-item pre-visit checklist per culture.
- Wired `ChecklistController` across `EtiqoraApp`, `WelcomeScreen`, `HomeShell`, `ExploreScreen`, `GuidesScreen`, `SavedScreen`, and `CultureDetailScreen`.
- Added an interactive **Pre-Visit Checklist** card with progress bar, checkable items, strikethrough completion state, **Reset** button, and a **Checklist** filter chip.

