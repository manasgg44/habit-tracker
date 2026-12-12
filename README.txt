IDENTITY / Version 1.0
Mobile-first personal habit and task tracker

INSTALL ON ANDROID (PWA)
1. Unzip this package.
2. Deploy the files in this folder (index.html, manifest.webmanifest,
   sw.js, icon-192.png, icon-512.png) together to a static HTTPS web host.
   No build step, backend, account system, or API keys are needed.
   For example, use a static site host or GitHub Pages. Keep the same URL
   for subsequent visits so your local data remains accessible.
3. Open the published HTTPS URL in Chrome on Android. Use Chrome's
   three-dot menu and choose Add to Home screen / Install app (wording
   depends on browser version). Open IDENTITY from the home screen.
4. Load the app online at least once so the service worker can cache it.
   Later visits are designed to work offline.

TRY WITHOUT HOSTING
The separate IDENTITY.html download is a self-contained browser version.
Open it in a browser that allows local HTML JavaScript and storage. Some
Android file viewers and Chrome configurations block these features.
The standalone file is not an APK and cannot install as a PWA directly.

HOW TO USE
Today: tick the daily habits, add normal tasks, edit today's priorities.
Plan next day: enter up to 3 priorities, save, and switch to the next date.
Calendar: tap a date to view and edit its commitments.
Insights: seven-day performance and consecutive perfect-habit days.
Settings: reorder, rename, add and archive habits; export/restore backups.
End-of-day review: move unfinished ordinary tasks and plan the next day.

DATA & LIMITS
Progress is stored locally in the browser using localStorage. No cloud
sync, account, reminders, or notification permissions are implemented.
Export JSON backups under Settings and restore them after changing
browser, host or device. Clearing site data deletes local progress.
The app starts with a suggested habit list; no historical Excel data was
imported. New habits start on the day added; archived habits stop tomorrow.
Renames and reorderings apply to historical display, but do not erase ticks.
Changing priority text creates a new unchecked priority; moving ordinary
unfinished tasks removes them from their old date. Unfinished priorities
remain on their original date unless explicitly edited.

TESTING
The UI, checkbox toggling, date-specific priorities, task completion,
reordering, calendar, insights and restoring saved state were exercised
in desktop Chromium with a mobile viewport and simulated localStorage.
The environment blocks normal web navigation, so actual Android Chrome
installation, service worker caching and device persistence could not be
verified here. Test and export a backup before relying on the app daily.
