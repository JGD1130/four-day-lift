# Four-Day Lift — Version 5 (Adaptive)

## What changed
- Recommends the next workout based on actual recently trained muscles (soft 48-hour recovery preference), while keeping A1/A2, B1/B2, C1/C2 and D1/D2 available for manual selection.
- Suggest Alternative on each resistance exercise, with options matched by primary muscle and prioritized by matching focus and time since last performed. Swaps are per workout session and retain their own history.
- Skip Set on individual sets; a skipped set is not counted as a completed working set.
- Removes Romanian deadlift/cable pull-through slot, replacing it with lying leg curl.
- De-duplicates exercises by name within a workout, including custom exercises and substitutions.
- Export history + backup / Import restore in Settings. Export JSON includes active sessions, full history and settings.
- Weight/reps typing updates only storage and no longer rebuilds the exercise cards.
- Retains all existing localStorage keys, so prior workout history is preserved on the same device/site.

## Updating
Upload the **contents** of `workout-tracker` to the existing GitHub Pages repository. Do not delete the existing Home Screen app, clear website data, or change the website URL. After deploying, open Settings and **Export history + backup** and save the JSON to Files/iCloud Drive. Restore will replace local app data, so export first.

## Notes
Recommendations are training heuristics, not medical advice. They rely on the muscle groups recorded in workout history and can be overridden. Old workout records may have less detail than V5 records.
