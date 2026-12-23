# TaskRoot

A study and task scheduler with a hacker-terminal look. Add tasks, mark each as theory or practical, and TaskRoot builds your timetable, rings an alarm when each slot starts, tracks how much of today you finished, and estimates where your pace could take you in your field.

## Features

- **Accounts:** register and log in with a username and password. Passwords are salted and hashed in the browser (PBKDF2).
- **Greeting:** greets you by name in text and voice (Hindi accent, Hindi or Indian English).
- **Tasks:** add, edit, delete and tick off tasks with a name, topic, type (theory or practical), duration, priority, difficulty, date and alarm.
- **Auto timetable:** orders tasks by priority and difficulty, never puts more than two of the same type in a row, adds breaks, and flags tasks that do not fit your day. One tap moves the overflow to tomorrow.
- **Theory vs practical:** shows how many tasks and how much time today's schedule gives each.
- **Progress:** completion ring, tasks done, time done and time left for today, a 7-day chart and a streak.
- **Recommendations:** what to do first and why, overload and balance warnings, long tasks to split, theory-before-practical sequencing, and catch-up advice when you fall behind.
- **Standing estimate:** a model-based estimate such as "Top 12%" after 12 months at your pace, a table for 30 minutes to 4 hours a day, and the daily time needed for Top 25%, 10% and 5%. It is an estimate, not a measured ranking.
- **Alarms:** sound, vibration and notification at each slot, with snooze.
- **Performance comparison:** today vs yesterday and this week vs last week, with bars, change arrows and a day-by-day chart.
- **Study mode:** tap the MODE switch in the header to start a focus timer for your next task.
- **Natural voice:** picks the best Hindi or Indian English voice installed on your phone, with a voice picker in Settings.
- **Logs and backup:** full activity log, JSON backup and restore.
- **Installable:** works as a Progressive Web App with its own icon and offline support.

## Install on your phone

1. Upload every file in this folder to a public GitHub repository.
2. In the repository open **Settings, Pages**, choose branch `main` and folder `/ (root)`, then save.
3. Open `https://YOUR-USERNAME.github.io/REPO-NAME/` in Chrome on Android.
4. Tap the three-dot menu, then **Install app**.

For an `.apk`, paste that address into [PWABuilder](https://www.pwabuilder.com), choose **Package for stores**, then **Android**.

## Updating an installed copy

Upload the new files to the same GitHub repository, replacing the old ones. Open the app twice (the first load fetches the update, the second shows it). If it still looks old, clear the site data for the address once.

## Alarms: what to expect

Alarms ring while TaskRoot is open, in the foreground or recently in the background. A web app cannot wake a closed or sleeping phone. Keep the app open and turn on **Keep screen awake** in Settings when you rely on an alarm. For guaranteed background alarms a native Android app is needed.

## Data and privacy

Everything is stored only in the browser on your device. Nothing is sent to a server. Clearing browser data deletes your tasks, so download a backup now and then (Settings, Download backup). There is no password reset.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | Name, icons and colors for installing |
| `sw.js` | Offline support and notification clicks |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App icons |
