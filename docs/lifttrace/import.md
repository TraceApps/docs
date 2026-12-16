# Workout history import

If you have been logging elsewhere, LiftTrace can absorb the history. Five sources are supported: Strong, Hevy, FitNotes, Jefit (all CSV), and Garmin FIT (raw `.fit` file). Every import runs a two-step preview then commit, fuzzy-matches exercise names against your library, and lets you choose skip-versus-replace on duplicate dates.

## The general flow

1. Export your history from the source app (steps per source below).
2. In LiftTrace, open **Settings > Import Workouts**.
3. Pick the source.
4. Upload the export file.
5. Review the preview: number of workouts, number of matched vs unmatched exercises, dates that conflict with existing LiftTrace workouts.
6. Choose **skip** or **replace** for workouts you already have (see [Duplicates](#duplicates)).
7. Commit.

Unmatched exercise names persist as free-text and stay attached to their sets. You can relink them to library entries later from the exercise picker.

## What does not survive

- **RPE** carries through from Strong and Hevy when the set has one. FitNotes and Jefit exports don't include it, so those sets arrive without RPE; you can back-fill it on individual sets after import.
- **Superset grouping** is not exported by Strong, FitNotes, or Jefit. Sets from a superset arrive as ungrouped consecutive exercises. Hevy exports superset markers; the Hevy adapter reconstructs the grouping.
- **Rest-timer values** are exported by some sources but LiftTrace does not currently store per-set rest values on imported workouts.
- **Notes** carry through when the source exports them.
- **Hold times** carry through from Strong, Hevy, FitNotes and Garmin. A set exported with a duration and no reps (a plank, a dead hang) arrives as a [timed set](diary.md#timed-sets-planks-holds-carries) with its time. A row with both reps and a duration stays a rep set.
- **Distances** carry through from Hevy and FitNotes. A set exported with a distance and no reps (a row, a run, a sled push) arrives as a [distance set](diary.md#distance-and-calorie-sets-rower-sled-carries-air-bike) in meters, with its time kept beside it when the file has one. FitNotes distances in m, km, ft, yd or mi are converted; any other unit is left out rather than guessed. Strong's export doesn't say what unit its distances are in, so they are still left out.
- **Body weight** and body-stat entries are not part of workout export files; log those separately.

## Per-source instructions

??? details "Strong (iOS / Android)"
    **Export from Strong**

    1. Open Strong.
    2. Go to Profile > Settings > Export Data (or Settings > Backup).
    3. Choose CSV. Send the file to yourself (email, AirDrop, Files app).

    **Import to LiftTrace**

    1. Settings > Import Workouts.
    2. Pick **Strong** from the source picker.
    3. Upload the `.csv` file.
    4. Review the preview and commit.

    Notes: the iPhone and Android exports both work (the iPhone file separates columns with commas, the Android file with semicolons). The iPhone file doesn't say whether weights are kg or lb, so they are read in your LiftTrace weight unit; set it to match Strong before importing. Strong does not export supersets. Rest values are exported but not persisted.

??? details "Hevy (app or website)"
    **Export from Hevy**

    1. In the Hevy app, go to Profile icon > Settings > Export Data and choose CSV. Or, on Hevy's website, go to Profile > Settings > Export Data.
    2. Save or send the file. Import it as it comes: opening it in a spreadsheet and saving it again can change its dates.

    **Import to LiftTrace**

    1. Settings > Import Workouts.
    2. Pick **Hevy**.
    3. Upload the `.csv`.
    4. Review and commit.

    Notes: Hevy exports superset markers, so the Hevy adapter reconstructs superset groupings during import, and RPE carries through. From the next release, a file exported from the website or in any of Hevy's languages imports too, and weights and distances exported in pounds and miles are converted ([#174](https://github.com/TraceApps/lifttrace/issues/174)). Exercise names come in the language Hevy wrote them in, so names in another language won't match your library by themselves: they come in as free text, and you can link one to a library exercise later with Replace on any workout that has it. If the file's dates can't be read, the import says so; export it again and import it without re-saving it.

??? details "FitNotes (Android)"
    **Export from FitNotes**

    1. Open FitNotes.
    2. Menu (top-left) > Export.
    3. Choose CSV (not the SQLite backup; the CSV is what the importer reads).
    4. Save the file to a location you can move to your LiftTrace instance.

    **Import to LiftTrace**

    1. Settings > Import Workouts.
    2. Pick **FitNotes**.
    3. Upload the `.csv`.
    4. Review and commit.

    Notes: FitNotes does not track supersets or RPE at all, so nothing is lost that was ever there.

    Units and dates come straight from the file. FitNotes records the unit
    against each exercise, so an export mixing kilos and pounds imports both
    correctly, whichever unit LiftTrace is set to. The date is written in your
    phone's own format, so an export from a phone set to Spanish or German
    reads `23/12/2025` rather than `2025-12-23`; both are read, and the whole
    file decides day-first versus month-first rather than each row guessing on
    its own.

??? details "Jefit (iOS / Android)"
    **Export from Jefit**

    1. Open Jefit.
    2. Profile > Settings > Data Management > Export Log.
    3. Choose CSV.

    **Import to LiftTrace**

    1. Settings > Import Workouts.
    2. Pick **Jefit**.
    3. Upload the `.csv`.
    4. Review and commit.

    Notes: Jefit does not export supersets or RPE.

??? details "Garmin FIT (Garmin Connect)"
    **Export from Garmin Connect**

    1. Open Garmin Connect on desktop web (mobile does not offer per-activity export).
    2. Go to Activities.
    3. Filter to a strength-training activity.
    4. Open the activity, click the gear icon (top-right), choose **Export Original**. The download is a raw `.fit` file.
    5. Repeat per activity, or use `garmin-connect-export` scripts to pull multiple.

    **Import to LiftTrace**

    1. Settings > Import Workouts.
    2. Pick **Garmin FIT**.
    3. Upload the `.fit` file.
    4. Review and commit.

    Notes: LiftTrace parses sets, reps, weights, and rest periods from the FIT strength-training schema. Non-strength activities (runs, rides, swims) are skipped cleanly. RPE and supersets are not part of the Garmin FIT strength schema. Import one activity per file today; batch import for a folder of `.fit` files is on the roadmap.

## Fuzzy exercise matching

Every adapter normalizes to a canonical shape (`{ date, name, notes, duration_min, exercises: [{ sourceName, sets, superset_id, superset_size }] }`), then the importer matches `sourceName` against your library using the same fuzzy pipeline the Smart Log parser uses:

1. Exact name match.
2. Starts-with match.
3. Substring match.
4. Token-overlap match.
5. Fallback: keep the source name as free text.

If a source-app exercise does not match anything in your library, it does not block the import; the set is kept with the raw name and shows up in the diary the same way any exercise does. You can relink it to a library entry from the exercise's row menu > **Rename / Relink**.

## Duplicates

A workout in the file counts as one you already have when a workout with the same date and the same name is already logged. A differently named workout on the same day, such as a morning and an evening session, is imported beside yours. The server has always matched this way; from the next release the Android app in Local mode does too.

When the preview finds any, the import asks once for all of them:

- **Skip**: keep your existing workouts and leave out the imported copies.
- **Replace**: put the imported workouts in place of your existing ones.

## Connection

On a phone connected to a server, the import goes straight to the server; it is never saved to send later. From the next release, if the server's answer doesn't arrive, the app says it couldn't confirm the import. The import may still have gone through, so check your workout history before importing the file again.

## What is not supported

- **Apple Health**: no strength-training schema, so there is nothing structured to import. Manual log or Smart Add is the workaround.
- **Google Fit** strength: deprecated by Google. Not supported.
- **Other proprietary formats**: file a request with a sample export and the adapter table can grow.

## Related

- [Diary and set logging](diary.md)
- [Exercise library](exercises.md)
