# Optimizer

Training plan for the Optimizer iPhone app.

- `plan.json` is the live plan. The app downloads it from here whenever it opens, so edits reach the phone without a rebuild.
- Bump `version` and add a `changelog` entry with every change. The app ignores a file whose version isn't higher than the one it already has.
- Workout logs never live here; they stay on the phone.
