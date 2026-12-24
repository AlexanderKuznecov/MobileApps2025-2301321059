# HealthyHabits+

An Android app for planning and tracking daily habits. It works fully offline, with no account needed.

[Документация на български](README.bg.md)

<p>
  <img src="screenshots/home.jpg" alt="Home screen with completion statistics" width="240">
  <img src="screenshots/add.jpg" alt="Form for adding a new habit" width="240">
</p>

*The app interface is in Bulgarian.*

## Features

- Add, edit and delete habits, with a date picker and automatic day of the week
- Habits grouped by date, with upcoming and past ones shown separately
- Completion percentage that updates as habits are ticked off
- Sharing a habit through the Android share sheet

## Architecture

MVVM with a repository layer:

```
Compose UI  →  HomeViewModel  →  HabitRepository  →  Room (HabitDao)
```

- The UI observes `StateFlow`, so changes in the database appear without a manual refresh.
- Hilt provides the database, DAO and repository.
- Unit tests cover the completion statistics and the ViewModel, using a fake DAO.

**Built with:** Kotlin, Jetpack Compose (Material 3), Room, Hilt, Coroutines and Flow, JUnit

## Run it

```bash
git clone https://github.com/AlexanderKuznecov/MobileApps2025-2301321059.git
```

Open the project in Android Studio and run it on an emulator or a device with Android 7.0 or newer. A prebuilt APK is in [`apk/app-release.apk`](apk/app-release.apk).

Run the unit tests with `./gradlew test`.
