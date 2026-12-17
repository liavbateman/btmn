<p align="center"><img src="icons/icon-512.png" width="128" alt="BTMN icon"></p>
<h1 align="center">BTMN</h1>
<p align="center">A workout tracker for the gym, installed on the phone's home screen.<br>
<a href="https://liavbateman.com/btmn/">liavbateman.com/btmn</a></p>

## What it does
- **Workouts:** a week strip, today's plan, and editable workout templates. Log every set on a big keypad built for gym hands (half kilos included), with a rest timer and the screen kept awake.
- **Exercise library:** recommended exercises for each body area and each part of it (upper chest, rear delts…), with technique demos and the muscles each one works.
- **Progress:** history, progress photos, and body measurements with charts. You can photograph a body-composition report and Claude reads the numbers into the app.
- **Recommendations:** training tips from the app's own rules, plus a review by Claude.
- **Cardio and music** inside the workout screen.
- **Hebrew or Swedish**, picked in settings.
- **Works offline** (service worker). Your data stays on the phone, with a backup option.
- Tap the logo for an easter egg: BATEMAN ARC, where the picture turns into a record you can scratch like a DJ.

## How it's built
A Progressive Web App in plain HTML, CSS and JavaScript, with no framework and no build step. `index.html` loads the scripts in `js/` in order, and they share one global scope:

- `core.js`: language
- `workout.js`: the workout tab
- `actions.js`: timer, wake lock, backup
- `library.js`: exercise library
- `demos.js`: technique demos
- `history.js`: history and progress
- `body.js`: body metrics
- `recs.js`: recommendations
- `bateman*.js`: the easter egg
- `main.js`: rendering and boot

Exercise demos come from [free-exercise-db](https://github.com/yuhonas/free-exercise-db).

Built with AI-assisted development ("vibe coding") by [Liav Bateman](https://liavbateman.com).
