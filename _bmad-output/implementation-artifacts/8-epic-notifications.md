# Epic 8: Notifications & Reminders — Stories 8.1 – 8.4

Status: 8.4 done (settings UI). 8.1 / 8.2 / 8.3 partial — preferences modeled, native scheduling deferred to device session.

## What ships today
- `NotificationSettingsValue` immutable + `NotificationSettings` shared_preferences-backed CRUD wrapper.
- `NotificationSettingsScreen` (Settings → Notifikasi):
  - Daily reminder switch + time picker (Story 8.1).
  - Weekly summary switch (Story 8.2 — default Sat 10:00).
  - Quiet hours start/end (Story 8.3).
  - Daily frequency cap dropdown (1/2/3/5).
- `NotificationSettingsValue.isQuietHour(hour)` helper handles wrap-around (e.g., 22:00–07:00).

## What is deferred to device session
- `flutter_local_notifications` initialization in main.dart, AndroidManifest channel declarations.
- Actual scheduling: `flutterLocalNotificationsPlugin.zonedSchedule(...)` daily/weekly + cancel when toggled off.
- A `NotificationScheduler` service that reads `NotificationSettings`, computes the next fire-time honoring quiet hours + cap, registers with the plugin.
- Background task for reschedule on boot (Android `BOOT_COMPLETED`).

The preference layer + UI is the most fragile-to-design part; native scheduling is mostly straightforward translation from settings → API calls.
