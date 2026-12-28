# Prompt 17 — 2026-12-28 14:39 IST

> show one cultural etiquette tip of the day.

## Actions Taken
- Created `DailyTipBanner` (`lib/widgets/daily_tip_banner.dart`) with `getTipOfTheDay()`, which automatically rotates through all 36 cultural etiquette tips based on the current day of the year.
- Replaced the static banner in `ExploreScreen` with `DailyTipBanner`, including culture flag/category metadata, tap-to-open culture guide, and quick heart-to-favorite toggle.

