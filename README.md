# Four-Day Lift V6 — Smart Coach

Static, offline-capable workout tracker for GitHub Pages. Upload **the contents** of this folder to the existing repository root. Keep the existing URL and installed Home Screen app to preserve browser storage.

## New in V6
- Generates a workout based on completed exercise sets in the last 14 days, muscle-group exposure, and your expected next visit (tomorrow / 2–3 days / unknown).
- Duration choice: about 40 / 60 / 75 minutes.
- Suggests exercise progression from prior completed sets; rotates movement choices while keeping some previously performed anchor exercises.
- Uses your existing A/B/C/D rotation as a manual alternative.
- Remembers substitutions as a small preference signal.
- Records workout effort (easy / good / hard) in completed history.
- Keeps all existing localStorage keys and V5 export/import support.

## Important
- The Smart Coach is a rules-based recommendation system, not a medical recovery measurement or cloud AI.
- Back up history in Settings immediately after the update. Never delete the existing Home Screen app or clear site data during an update.
- Smart workouts are saved with their exercise catalog so completed sessions remain readable in history even after the next plan is generated.
- Smart plans are stored on this device only. A saved backup is the safest way to move to another device.
