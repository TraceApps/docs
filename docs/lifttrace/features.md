# Feature tour

A tour through the four flows you will use most. Nothing here requires config beyond a working install. Deep dives on each area live in their own pages, linked at the bottom.

## Log today's workout

![LiftTrace diary on a push day: finished lifts, the current set with last time's numbers, and the session panel](../assets/img/lifttrace/01-diary.png)

Open **Diary**. The date bar defaults to today; arrow keys or the calendar icon jump you around. On an empty day you see a row of quick-load cards for recent workouts, one tap to prefill.

Add an exercise from the **+ Exercise** picker at the bottom. Search matches names, aliases (`BB`, `DB`, `BP`, `OHP`, `DL`, `SQ`, `RDL`), and equipment tags. Tap the exercise and it appears in the diary with one blank set row waiting for weight and reps.

Every set row has:

- **Weight** and **reps** inputs. Long-press either to open the Gym Tools plate calculator or the lbs/kg converter.
- A **completion checkbox**. Ticking it triggers the rest timer and unlocks superset gating.
- An optional **RPE** field. Toggle per-set RPE tracking in Settings > Workout.
- A **warm-up** toggle on the row context menu. Warm-up sets do not count toward volume, PRs, rest-timer firing, or the completion summary.

Sets you finish today auto-prefill next time from the last completed working set for that exercise. When the workout is in an active program, the program's prescription wins.

Finish the workout by tapping the summary bar at the bottom. You get a 1080x1350 completion card with your total volume, top sets, and any PRs the app detected. Native share sheet on mobile, download on desktop.

Full details in [Diary and set logging](diary.md).

In the Android app, from the next release, Back goes one step inside a tab, from any other tab to the Diary, and from the Diary the app goes to the background, as other Android apps do; a workout in progress is kept (from [cooktrace#99](https://github.com/TraceApps/cooktrace/issues/99)). The installed web app works the same way; a browser tab keeps the browser's usual history.

## Follow an active program

![Programs with Push / Pull / Legs active, assigned by a coach, and its preview pane listing the three workouts](../assets/img/lifttrace/03-programs.png)


Open **Programs**. Every fresh install seeds a handful of starter templates (Push/Pull/Legs, Upper/Lower, Full Body 3x, plus two branded programs). Pick one, tap **Activate**, and it becomes your active program. Only one program is active at a time.

Back in Diary, the empty day now shows a **Load today's workout** button that prefills the whole session (exercises, target reps, target weight, warm-ups, RPE targets) from the current template.

Multi-week programs (v1.0.1) add a Week tab strip in the Program editor. Each week gets its own Sets / Reps / Tempo / Rest / Load matrix. Advance modes: `sessions` (default; the app moves you forward after each completed workout) or `calendar` (moves by real days). On the last week you choose whether the plan **holds** or **repeats** from week one. You can also nudge the week cursor manually from the Load Workout sheet.

See [Programs and templates](programs.md).

## Check PRs

![Workout Complete summary with new PRs, the streak, volume, sets and each lift's sets](../assets/img/lifttrace/07-workout-summary.png)


Open **Statistics**. The metric-pill row across the top switches between:

- **Overview**: streaks, workouts in range, average per week, 90-day activity heatmap.
- **Exercise Progress**: pick an exercise, see top-set weight and estimated 1RM over time.
- **Records**: recent PRs plus PRs grouped by muscle category.
- **Volume**: weekly totals plus muscle-group breakdown so imbalances stand out.
- **Frequency**: weekly counts and weekday distribution.
- **Body Measurements**: trend line, min/max, change over range.
- **Cardio** (with **Track Cardio** on in Settings > Workout): cardio minutes by week against your weekly target, and every session in the range. See [Statistics](statistics.md#cardio).

The date range (1W / 1M / 3M / 6M / 1Y / All) applies globally. Warm-ups are excluded from every calculation.

PR detection also runs inline in Diary: when a completed set beats your best from the days before it and every earlier set of that exercise today (top weight or top estimated 1RM), the row surfaces a badge, and the completion summary lists it. A repeat of a set is not a PR.

## Use the radio during a session

![Radio with a list of internet radio stations grouped under SomaFM](../assets/img/lifttrace/05-radio.png)


The **Radio** tab is a full music player, not a background afterthought. Two source types:

- **Self-hosted music server**: Subsonic-compatible (Navidrome, Airsonic, Funkwhale, Gonic), Jellyfin, Plex, or Emby. Configure once in Settings > Radio and browse albums, artists, playlists, and search inside LiftTrace.
- **Streaming stations**: Icecast, Shoutcast, or HLS (`.m3u8`) URLs. Add, group, and edit them on the Radio page. Now-playing metadata comes from `StreamTitle`, `text=` params, RDS Italia, or embedded ID3.

The player runs a mini-bar across every screen so you can log sets without leaving the music. On Android, playback goes through Media3 ExoPlayer with a lockscreen notification and Bluetooth headset controls. On the web, an MSE-based pipeline keeps audio flowing between tracks so a locked phone tab does not stall on auto-advance.

See [Radio player](radio.md).

## Talk to Trace

![Trace answering how today's workout is going, with numbers from the diary](../assets/img/lifttrace/06-trace.png)


The floating Trace assistant is docked bottom-right on every page. Two things it does that a generic chat window does not:

1. **Live workout context.** Every message carries your active program, the last 14 workouts (warm-ups filtered), your top PRs, a 30-day body-weight trend, streaks, and today's coach prescription if there is one. Ask "how was my push day last Thursday" and Trace already knows.
2. **Hold-to-log.** Press and hold the FAB for 700 ms. It turns red, the face swaps to a mic, and voice recording starts. Speak the workout in plain English (`bench 3 sets of 5 at 225, then 3 sets of curls`), release the FAB, and the parsed sets open in the Smart Add review sheet. Slide off more than 100 px to cancel mid-record.

Provider is your call: Claude, OpenAI, Gemini, or any OpenAI-compatible endpoint including a local Ollama or LM Studio. Set once server-side to lock the config for every user, or let each user bring their own key from Settings > AI Assistant.

See [Trace in LiftTrace](trace.md).

## Train without a connection {#offline}

The web app keeps working when the signal drops, in a browser tab or installed as an app, and comes back up offline after a reload. Gyms in basements are the reason this exists.

- **A server that stops answering counts as no connection**: on gym Wi-Fi with a sign-in page, a weak signal, or a server gone quiet behind a VPN, the app opens in a few seconds with what this browser has kept (when your account is kept in this browser), and changes wait to be sent as they do offline. Statistics, history and whole lists get up to 10 seconds on a slow server, and a server that answers again is used again at once. Trace, music, radio, NutriTrace and the exercise sources wait as long as they take.
- **Progress photos**: take one with no signal and it travels inside the entry, becoming an ordinary file on your server when the queue goes up. A photo too large to hold says so rather than being lost quietly.
- **What works offline**: logging a session (sets, reps, weight, notes, adding or removing exercises), deleting a session, body stats, cardio (logging, editing, deleting), starting a program or moving its week, creating, editing and deleting your own exercises, your own profile with its picture, and settings. Reading works for anything this browser has already seen: the diary, your exercise catalog, programs, templates, recent workouts, Statistics, Progress, coach notes and your profile.
- **Coaching offline**: a coach can write a note on a client's session, and a client can reply to one and mark notes read. Prescribed work can be added, changed or removed, and a client can accept or decline it. The conversation is kept on the device: it opens with no connection, and a message written offline waits and is sent once. A note is pinned to the exercise it is about, so it stays on the right lift even if the client reorders the session before the note arrives.
### What does not work offline

These need your server or the internet, and say so plainly rather than failing quietly:

| Not available offline | Why |
| --- | --- |
| Exercise media (a photo or GIF on a custom exercise) | The file has to reach your server |
| Importing an exercise catalog, syncing wger | It downloads from the internet |
| Creating or editing a program or a workout template | Planning work, done against a server that can answer |
| Asking someone to be your client, answering a request, leaving or ending coaching, assigning a program to a client | These decide who can see whose data, so they are never done from a list pulled down hours ago |
| Trace | It talks to an AI provider |
| Workout import, backups, API tokens, webhooks | They move data in or out of your server |
| Radio | It streams |
| Admin: users, invites, server settings, updates | They change your server |
| Signing in, or signing up a new account | The sign-in screen needs your server |

Anything this browser has never seen is not there offline either: a day you have not opened, a program you have not looked at, an exercise picture you have not been shown. Settings, Exercise Catalog has a **Pre-Cache Media for Offline** button if you want the pictures in advance.

The menu button shows an amber cloud while anything is waiting, and red if your server refuses it. What you change is kept in the browser, so it survives closing the tab, and it goes up on its own when the connection returns, replayed against the same routes the Android app replays its own queue against: a session changed in two places merges set by set rather than one copy overwriting the other, and from the next release an exercise, program, session name or note, or measurement changed in two places keeps the newest edit of each field (see [How sync works](../mobile/sync.md#two-edits-of-the-same-thing-the-newer-edit-of-each-field)). Two tabs cannot send it twice. Nothing is sent while you are offline, and the queue is cleared only once your server has confirmed it. If your server refuses one of your changes when it finally reaches it, that one change is set aside and named in plain words ("Your server would not accept the run you logged: ..."), everything else queued behind it still goes up, and the reason is written to **Settings, Diagnostics** so you can find it later. A server that is merely struggling is retried instead.

Signing out sends what is waiting first. If it cannot (you are signing out in a dead zone), it asks before discarding it.

Exercise pictures and animations are kept as you see them, and so are pictures and videos uploaded to your own exercises, under a `BASE_URL` subpath too. **Pre-Cache Media for Offline** fetches the lot in advance, for a gym with no signal at all. It fetches with your browser's sign-in, so behind a proxy that asks for its own login (basic auth, Authelia) it keeps the real pictures, not the proxy's sign-in page.

This is not built on Background Sync, which Safari does not have, so an iPhone behaves the same as everything else. The Android app has its own offline story: connected to a server, it keeps a copy on the phone and sends what you change offline when the connection returns (see [How sync works](../mobile/sync.md)); in local mode it never needs a connection.

## Related

- [Diary and set logging](diary.md)
- [Programs and templates](programs.md)
- [Progress photos](progress.md)
- [Exercise library](exercises.md)
- [Radio player](radio.md)
- [Trace in LiftTrace](trace.md)
- [Workout history import](import.md)
