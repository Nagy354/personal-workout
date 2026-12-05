# Sportacus

*Built August 2026 · in daily use since*

A home workout tracker for a 9-week bodyweight plan, built as a single HTML file that runs in the browser and can be added to a phone's home screen like an app.

**Live:** https://nagy354.github.io/personal-workout/

## Features

- **Daily plan:** shows today's session based on the weekday: strength (Mon/Wed/Fri), walk (Tue/Thu/Sat) or rest (Sun).
- **Two phases:** a short starter routine for weeks 1–3, then a longer one from week 4, with a daily step target that ramps from 5,000 to 8,000.
- **Checklist:** tick off each exercise and the daily steps.
- **Timer:** countdown with presets and a stopwatch, with sound and vibration. It keeps the right time even if you switch tabs or lock the phone.
- **Progress:** day streak, a grid of completed days, and a countdown to a target date.
- **Push-up ladder:** 7 steps from knee push-ups to archer push-ups; move up after 3 × 12 clean reps.
- **Weight log:** weekly weigh-ins with the change from your starting weight.
- **Backup:** copy your data as text and paste it back to restore, since everything is stored in the browser only.

## How it works

Everything lives in `index.html`: plain HTML, CSS and JavaScript, no frameworks and no build step. Data is saved in the browser's `localStorage`, so nothing is sent to a server.

## Run it

Open `index.html` in a browser, or use the live link above. On Android (Chrome), use **Add to Home screen** to install it.
