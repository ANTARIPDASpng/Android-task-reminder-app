# Team Task Distribution

## Person 1 — Database & Main Screen
- [ ] Initialize Android project, configure `build.gradle`, `AndroidManifest.xml`
- [ ] `Task.java` — model class
- [ ] `DatabaseHelper.java` — SQLite CRUD (insert, update, delete, getAll)
- [ ] `MainActivity.java` — RecyclerView list, FAB, delete on long press
- [ ] `activity_main.xml` — main layout
- [ ] `item_task.xml` — single task row layout

## Person 2 — Add Task & Image Feature
- [ ] `AddTaskActivity.java` — form to add/edit task, date/time picker
- [ ] Image picker (gallery + camera via `ActivityResultLauncher`)
- [ ] Display attached image thumbnail in form
- [ ] Pass task data back to `MainActivity` / save to DB via `DatabaseHelper`
- [ ] `activity_add_task.xml` — form layout with image preview

## Person 3 — Notifications & Dark Mode
- [ ] `ReminderReceiver.java` — `BroadcastReceiver` for alarm
- [ ] `NotificationHelper.java` — create notification channel, build notification
- [ ] Schedule alarm via `AlarmManager` when task is saved
- [ ] `SettingsActivity.java` — dark mode switch using `SharedPreferences`
- [ ] Apply dark mode on app launch by reading `SharedPreferences`
- [ ] `activity_settings.xml` — settings layout
