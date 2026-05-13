# Epic 8: Notifications & Reminders — Stories 8.1 – 8.4

Status: 8.1 / 8.2 / 8.3 / 8.4 done.

## What ships
- `NotificationSettingsValue` immutable + `NotificationSettings` shared_preferences-backed CRUD.
- `NotificationSettingsScreen` (Settings → Notifikasi):
  - Daily reminder switch + time picker (8.1).
  - Weekly summary switch (default Sabtu 10:00, 8.2).
  - Quiet hours start/end + daily cap dropdown (8.3).
  - Updated copy reflects active scheduling.
- `NotificationScheduler`:
  - `computeNextDaily()` honors quiet hours — when the configured time falls
    inside the wrap-around quiet window (e.g. 22:00–07:00), the fire-time is
    pushed to `quietEndHour` of the same day; if that's already past, it
    rolls to the next day.
  - `computeNextWeekly()` finds next Saturday 10:00 (or quiet-end push when
    needed). On a Saturday past 10:00, rolls to next Saturday.
  - `apply()` cancels stale schedules and registers fresh ones via
    `FlutterLocalNotificationsPlugin.zonedSchedule`. No-op when the plugin
    provider is null (unit tests, headless harnesses).
  - Re-applied automatically when any setting toggles (settings screen
    wires `_reapply()` after every write) and once at app start via the
    `_SchedulerBootstrapper` ConsumerWidget in `main.dart`.
- `notification_bootstrap.dart`:
  - `tzdata.initializeTimeZones()` + `flutter_timezone.getLocalTimezone()`
    so `TZDateTime.from(...)` resolves to device-local.
  - Plugin initialization with `AndroidInitializationSettings('@mipmap/ic_launcher')`.
- Android `AndroidManifest.xml`:
  - Permissions: `POST_NOTIFICATIONS`, `SCHEDULE_EXACT_ALARM`,
    `USE_EXACT_ALARM`, `RECEIVE_BOOT_COMPLETED`.
  - flutter_local_notifications receivers: `ScheduledNotificationReceiver`
    + `ScheduledNotificationBootReceiver` (BOOT_COMPLETED, MY_PACKAGE_REPLACED,
    QUICKBOOT_POWERON) so schedules survive reboot.
- pubspec adds `timezone: ^0.11.0` + `flutter_timezone: ^4.1.1`.

## Tests
`test/features/notifications/notification_scheduler_test.dart` covers
isQuietHour (wrap, non-wrap, start==end), computeNextDaily (disabled,
today-vs-tomorrow, quiet-push, quiet-push roll-to-tomorrow),
computeNextWeekly (disabled, mid-week, Saturday-after-10), and an
apply()-with-null-plugin smoke. 12/12 pass.

## Notes
- Daily frequency cap dropdown persists but only constrains 1 reminder
  today (the daily reminder is the only scheduled fire). Becomes
  load-bearing if/when transactional notifications land (Phase 2).
- Device-side verification still owes: actual fire on Samsung A55, behavior
  through Doze / battery optimisation, BOOT_COMPLETED reschedule. Code is
  in place; manual QA in the next physical-device session.
