# S.C. Gandhi BCA College – Digital Marketing Attendance

A static website (HTML, CSS, JavaScript). All records are saved permanently in your browser's IndexedDB. No server and no paid service.

## Run locally
Double-click `index.html` to open it in Chrome or Edge, or run `python -m http.server` in this folder and open http://localhost:8000.
Default password: `admin@123` (change it under Settings).

## Publish on GitHub Pages
1. Upload `index.html` (the whole website is inside this one file; no folders needed) to the `main` branch of the `Atsc` repository.
2. Repository → Settings → Pages → Source: "Deploy from a branch" → Branch `main`, folder `/ (root)` → Save.
3. After a minute your site is at https://atclg.github.io/Atsc/
Always open this same address in the same browser: the data belongs to that address. Updating the files later does not erase saved data.

## Import students (CSV or Excel)
Students → Import CSV / Excel. Column 1 = Roll Number, column 2 = Student Name. A header row is optional. You see how many rows are valid and which will fail (missing values, duplicates, already registered) before confirming. Excel (.xlsx) needs internet once to load its reader; CSV always works.

## Take attendance
Take Attendance → choose the date and lecture number → mark each student Present or Absent (or "Mark all present") → Save attendance → confirm. Opening a date and lecture that is already saved loads it so you can edit and save again. Each date + lecture has exactly one record.

## Reports
Attendance Reports → pick a month (clear it for all-time). The monthly table is sorted by percentage, rows under 75% are red, and it exports to CSV. Pick a student for their report (percentage, progress bar, monthly summary, date-wise history) and use Print.

## Backup and restore
Backup & Restore → "Download backup" saves one JSON file with all students and attendance. Do this every week and keep copies on Google Drive or email. To restore, choose the file: it is validated first, and by default only missing records are added. Tick "Replace ALL" to overwrite everything.

## Browser storage limits
Data lives only in this browser on this device. It is lost if you clear site data or history, use private/incognito mode, switch browser or computer, or the website address changes. Backups are your safety net. The password is only a convenience lock, not real security. Forgot it? Open the browser console on the site and run `localStorage.removeItem('pw')`, then log in with `admin@123`.
