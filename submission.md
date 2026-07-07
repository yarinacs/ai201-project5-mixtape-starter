# Mixtape — Project 5 Submission

## AI Usage

I used Claude Code (Opus) throughout, but deliberately kept it in a **read/explain/verify** role
rather than a "find the bug for me" role — the guidance that AI is reliable for explaining code
I've already located but unreliable for diagnosing bugs blind matched what I saw in practice.

**Navigation & comprehension (where AI helped most).** I had it read `models.py` and each service
and summarize responsibilities, then trace the route → service call chains (e.g. `POST
/songs/<id>/rate` → `rate_song`). This built the Phase 1 codebase map quickly and pointed me at the
exact functions to open myself. For the notification bug, asking it to diff the two parallel
actions in the same file — `add_to_playlist` vs `rate_song` — surfaced the structural asymmetry
(one calls `create_notification`, the other doesn't) faster than reading them separately would have.

**Verification I insisted on doing by running code, not by trusting explanation.** Every diagnosis
was confirmed by executing the code with controlled inputs before any fix:
- Issue #1: ran the Sunday streak test and confirmed `weekday() == 6` is what falsifies the guard.
- Issue #5: ran the playlist test and read the actual returned list (Track 1–4) rather than assuming.
- Issue #4: ran a scratch script counting notifications before/after `rate_song`.

**Where AI's first instinct was wrong / incomplete — and I corrected it by testing.** The clearest
case was **Issue #3 (search duplicates)**. The `outerjoin(song_tags)` in `search_songs` *looks* like
a textbook duplicate-rows bug, and that's the plausible-but-wrong answer AI (and I) would have
"fixed" on sight. When I actually ran the search tests they **passed**, and querying the raw join
returned 1 row, not 3 — because SQLAlchemy 2.0.51 de-duplicates single-entity `Query.all()` results.
So I couldn't reproduce it in this environment and swapped in Issue #4 instead. This is exactly the
failure mode the brief warns about: fixing before verifying would have produced a "fix" for a bug
that doesn't manifest here. I also used AI to answer a narrow factual question once I'd narrowed the
Sunday bug to a date comparison — the difference between `datetime.weekday()` (Mon=0…Sun=6) and
`isoweekday()` (Mon=1…Sun=7) — then confirmed the value myself in the test output.

Bottom line: AI accelerated *finding my way around* the code and *explaining* it; the actual
root-cause confidence came from running each function with specific inputs and reading the results.

## Phase 1: Codebase Map

Mixtape is a social music-sharing REST API built with **Flask + SQLAlchemy**. Users share
songs, rate them, listen to them (building a daily streak), collect them into collaborative
playlists, get notified when friends interact with their shared songs, and view a feed of what
friends are playing.

### Main files and what each one does

| File | Responsibility |
|---|---|
| `app.py` | Application factory. `create_app()` configures SQLAlchemy (SQLite `mixtape.db` by default), initializes `db`, registers the four blueprints under URL prefixes (`/songs`, `/playlists`, `/users`, `/feed`), and calls `db.create_all()`. `db = SQLAlchemy()` is defined here at module level so everything else imports it from `app`. |
| `models.py` | All 7 database entities plus 3 association tables. |
| `routes/` | HTTP layer — one blueprint per resource. Parses request input, calls a service, formats the JSON response and status code. **No business logic.** |
| `services/` | Business logic layer — all DB queries, rules, and cross-entity effects live here. |
| `seed_data.py` | Populates the DB with sample users/songs/etc. for manual testing. |
| `tests/` | Pytest suite. |

### The data model (`models.py`)

7 models and 3 association tables:

- **User** — has a self-referential many-to-many `friends` relationship (via the `friendships`
  join table), and carries `listening_streak` + `last_listened_at` directly on the row.
- **Song** — `shared_by` FK to the User who shared it; many-to-many `tags`.
- **ListeningEvent** — one row per "user X played song Y at time T". This is the **atom the
  feed and the streak are both derived from** — neither is a stored field that gets pushed to;
  they are computed by querying these events.
- **Rating** — a 1–5 `score`, with a `UniqueConstraint(user_id, song_id)` so a user can only
  have one rating per song (the service upserts rather than duplicating). Note: unlike the
  example in the prompt, ratings here are a **separate model**, not stored on the Song.
- **Playlist** — many-to-many `songs` through the **`playlist_entries`** association table,
  which is *not* a plain join table: it adds `position` (explicit ordering), `added_by`, and
  `added_at` columns. So playlist order is explicit, not insertion order.
- **Notification** — has a `read` flag and a `notification_type` string.
- **Tag** — labels, many-to-many with Song.

Every model except `Tag` and the association tables defines a `to_dict()` for JSON serialization.

### Data flow — sharing/adding a song triggers a notification

The clearest "action → notification" flow is **adding a song to a playlist**:

1. `POST /playlists/<playlist_id>/songs` hits `add_song()` in `routes/playlists.py`. The route
   pulls `song_id` and `added_by` from the JSON body and validates they exist.
2. It calls `notification_service.add_to_playlist(playlist_id, song_id, added_by)`.
3. That service loads the Song, the adding User, and the Playlist (raising `ValueError` →
   translated to a 400 if any is missing), then appends the song to `playlist.songs` and commits.
4. **The notification side effect:** if `song.shared_by != added_by_user_id` (i.e. you added
   someone *else's* shared song), it calls `create_notification()` with type
   `"song_added_to_playlist"` and a message like *"Alice added your song 'X' to the playlist 'Y'."*
   That writes a `Notification` row addressed to the **original sharer**.
5. Later, the sharer calls `GET /users/<user_id>/notifications` → `get_notifications()` →
   returns their notification rows, newest first.

The rating flow is parallel: `POST /songs/<id>/rate` → `notification_service.rate_song()`
upserts a `Rating` (creating or updating the existing one to respect the unique constraint).

And the feed flow is **pull-based, derived from events**: `POST /songs/<id>/listen` →
`streak_service.record_listening_event()` writes a `ListeningEvent` and updates the streak;
then a friend's `GET /feed/<user_id>/listening-now` → `feed_service.get_friends_listening_now()`
queries friends' events within the last 24h, deduped to the most recent song per friend.

### Patterns I noticed

- **Strict route → service delegation.** Every route function does the same three things and
  nothing more: parse input, call one service function inside a `try/except ValueError`, and
  `jsonify` the result. All business logic and every DB query lives in `services/`. (The one
  small exception is `routes/users.py`'s `get_user`, which queries `User` directly instead of
  going through a service.)
- **`ValueError` as the cross-layer error channel.** Services never touch HTTP — they raise
  `ValueError("... not found")`, and routes catch it and choose the status code (404 for
  lookups, 400 for actions). This keeps the service layer framework-agnostic.
- **Notifications are a side effect of *action* services, not their own endpoint family.**
  `notification_service` owns both the `create_notification` primitive *and* the two actions
  that generate notifications (`add_to_playlist`, `rate_song`). Notifications are only ever
  *read* via the users blueprint, never created directly over HTTP.
- **Derived-not-stored feeds/streaks.** The feed and activity views are computed on read from
  `ListeningEvent` rows rather than maintained as denormalized state.
- **UUID string primary keys** everywhere, generated by `generate_uuid()` as the column default.
- **Circular-import avoidance via deferred imports** — blueprints are imported *inside*
  `create_app()`, and `add_to_playlist` imports `Playlist`/`get_playlist_songs` inside the
  function body, to break the `app ↔ models ↔ services` import cycle.

### Bookmarks for later phases (behavior that looked non-obvious)

Not investigated yet — just noting where the code did something surprising:
- `get_playlist_songs` returns `songs[:-1]` (drops the last song).
- `update_listening_streak` has a `today.weekday() != 6` (Sunday) condition not in its docstring.
- `add_to_playlist` appends to `playlist.songs` but never sets the `position` column that
  `playlist_entries` requires.

---

## Phase 2: Bug Reproduction

Chosen bugs: **Issue #1 (streak)**, **Issue #4 (rating notification)**, **Issue #5 (playlist last song)**.

> Originally I planned #1/#3/#5. **Issue #3 (search duplicates) could not be reproduced** in this
> environment and was swapped for #4 — see the note at the bottom of this section.

### Issue #1 — Listening streak keeps resetting (`streak_service.py`)

- **State needed to trigger:** the streak-reset only misfires *when "today" is a Sunday*. So you
  need two listens on consecutive calendar days where the second day is a Sunday (e.g. Sat →
  Sun). Any other consecutive pair works fine, which is why it looked intermittent to the user.
- **How I reproduced it:** ran the existing `tests/test_streaks.py::test_streak_increments_on_sunday`,
  which calls `update_listening_streak(u, saturday=2024-06-15)` then
  `update_listening_streak(u, sunday=2024-06-16)`.
- **Observed:** streak `assert 1 == 2` — after the Sunday listen the streak **reset to 1** instead
  of incrementing to 2. All the non-Sunday streak tests pass, confirming the Sunday-specific path.

### Issue #5 — Last song in a playlist never shows (`playlist_service.py`)

- **State needed to trigger:** any playlist with **≥1 song**. The bug drops the highest-`position`
  entry unconditionally, so it shows on every non-empty playlist (an empty playlist is unaffected).
- **How I reproduced it:** ran `tests/test_playlists.py` against the `seed_playlist` fixture (a
  playlist seeded with 5 songs at positions 1–5), calling `get_playlist_songs(playlist_id)`.
- **Observed:** `test_playlist_returns_all_songs` → `assert 4 == 5` (returns Track 1–4, "Track 5"
  missing); `test_playlist_returns_songs_in_order` → list ends at "Track 4". Confirms the last
  positional song is dropped.

### Issue #4 — No notification when a friend rates my song (`notification_service.py`)

- **State needed to trigger:** two users where user B rates a song **shared by user A**
  (`song.shared_by == A`, rater `== B`). Then inspect A's notifications.
- **How I reproduced it:** in a scratch app context — created `sharer` + `rater`, a song shared by
  `sharer`, counted `sharer`'s notifications, called
  `rate_song(rater.id, song.id, 5)`, recounted.
- **Observed:** notification count `before=0`, `after=0` (expected 1). `rate_song()` writes the
  `Rating` but never calls `create_notification()`, whereas the parallel `add_to_playlist()` action
  does. So rating is silent while playlist-adds notify — exactly the reported asymmetry.

### Note: Issue #3 (search duplicates) — could not reproduce, swapped out

- **What the issue claims:** a song with multiple tags shows up multiple times in search results.
- **Why the code looks guilty:** `search_songs` does `outerjoin(song_tags, …)`, so a 3-tag song
  produces 3 joined rows.
- **Genuine attempt:** ran `tests/test_search.py` (multi-tag song seeded with 3 tags) — **all 5
  tests passed, no duplicates**. I then queried the raw join directly: `db.session.query(Song)
  .outerjoin(song_tags, …).all()` returned **1 row**, not 3.
- **Root reason it won't reproduce here:** on the installed **SQLAlchemy 2.0.51**, a single-entity
  legacy `Query.all()` de-duplicates entities by identity, collapsing the joined rows. The bug is
  real in principle but *masked* by this ORM version, so it can't be triggered in this environment.
  Per the "try a different one" guidance, I substituted Issue #4.

### Incidental finding (not one of my three)

While building a playlist-add control for the #4 test, `add_to_playlist()` raised
`IntegrityError: NOT NULL constraint failed: playlist_entries.position` — it appends to
`playlist.songs` without supplying the required `position`. Noted as a backup bug (this is Issue #4's
neighbor in `notification_service.py`, not on the official five-issue list).

---

## Phase 3: Root Cause Analysis & Fixes

### RCA — Issue #1: My listening streak keeps resetting

- **How I reproduced it:** Ran `tests/test_streaks.py::test_streak_increments_on_sunday`, which
  updates a user's streak on Saturday 2024-06-15 (streak → 1) then Sunday 2024-06-16. Observed the
  streak **reset to 1** instead of incrementing to 2 (`assert 1 == 2`). The other four streak tests
  (new user, mid-week consecutive, same-day, skipped-day) all passed, which localized the fault to
  the Sunday case specifically.
- **How I found the root cause:** Traced from the endpoint down: `POST /songs/<id>/listen`
  ([routes/songs.py:43](services/../routes/songs.py)) → `record_listening_event()` →
  `update_listening_streak(user, now)` in
  [services/streak_service.py](services/streak_service.py). Reading the branch that decides
  increment-vs-reset, line 73 read `elif days_since_last == 1 and today.weekday() != 6:`. The moment
  of certainty: `datetime.weekday()` returns **6 for Sunday**, so `today.weekday() != 6` is `False`
  every Sunday — meaning a legitimate consecutive-day listen on a Sunday skips the increment branch
  and falls straight through to the `else: user.listening_streak = 1` reset. That extra `and`
  condition is the whole bug, and it's not mentioned anywhere in the function's own docstring.
- **The root cause:** The consecutive-day increment branch had an unnecessary guard,
  `and today.weekday() != 6`. Because `datetime.weekday()` numbers Sunday as `6`, that guard is
  false on Sundays, so `days_since_last == 1` was ignored and the code reset the streak to 1 instead
  of adding 1. Every streak whose next listen landed on a Sunday was silently reset — exactly the
  "keeps resetting" the user reported, and it looked random because it only bit on Sundays.
- **My fix and side-effect check:** Removed the `and today.weekday() != 6` clause so the branch is
  simply `elif days_since_last == 1:`. This restores the documented rule (consecutive day → +1)
  regardless of weekday. Side-effect check — re-ran the full `test_streaks.py`: same-day still
  no-ops (`days_since_last == 0`), a skipped day still resets (`days_since_last > 1` → `else`), and
  both consecutive-day cases (mid-week and Sat→Sun) now increment. I verified both sides of the
  boundary: day-gap 1 increments, day-gap 2 resets. 5/5 pass.

### RCA — Issue #5: The last song in a playlist never shows up

- **How I reproduced it:** Ran `tests/test_playlists.py` against the `seed_playlist` fixture, which
  builds a playlist with 5 songs at positions 1–5 and calls `get_playlist_songs(playlist_id)`.
  Observed `test_playlist_returns_all_songs` fail with `assert 4 == 5` (only Track 1–4 returned) and
  `test_playlist_returns_songs_in_order` show the list ending at "Track 4". The empty-playlist test
  passed, so the fault only showed on non-empty playlists.
- **How I found the root cause:** Traced `GET /playlists/<id>/songs`
  ([routes/playlists.py](routes/playlists.py) `get_songs`) → `get_playlist_songs()` in
  [services/playlist_service.py](services/playlist_service.py). The query itself was correct — it
  joins `playlist_entries`, filters by playlist, and orders by `position`. The tell was the very
  last line: `return [song.to_dict() for song in songs[:-1]]`. The `[:-1]` slice drops the final
  element of an already-correct, position-ordered list. Since the list is ordered ascending by
  position, `[:-1]` always removes the **highest-position (last-added) song** — matching the report
  precisely.
- **The root cause:** The return statement sliced the result list with `songs[:-1]`, discarding the
  last song on every non-empty playlist. The database query and ordering were fine; the truncation
  happened purely in the Python return expression. On an empty playlist `[][:-1]` is still `[]`,
  which is why the empty case never surfaced the bug.
- **My fix and side-effect check:** Changed `songs[:-1]` to `songs` so every song is serialized.
  Side-effect check — re-ran `test_playlists.py`: the 5-song playlist now returns all 5 in position
  order (`Track 1..5`), and the empty-playlist case still returns `[]` without error (boundary on
  both sides: 0 songs and N songs). 3/3 pass. No query change was needed, so ordering and the
  `get_playlist`/`get_user_playlists` paths that share this service are unaffected.

### RCA — Issue #4: Notified when a friend added my song to a playlist but not when they rated it

- **How I reproduced it:** In a scratch app context I created two users (`sharer`, `rater`) and a
  song shared by `sharer`, counted `sharer`'s notifications (0), called
  `rate_song(rater.id, song.id, 5)`, and recounted. The count stayed at **0** — no notification was
  generated for the sharer. (Issue #3 was originally slated here; it couldn't be reproduced on
  SQLAlchemy 2.0.51 — see the Phase 2 note — so #4 took its place.)
- **How I found the root cause:** Traced `POST /songs/<id>/rate`
  ([routes/songs.py](routes/songs.py) `rate`) → `rate_song()` in
  [services/notification_service.py](services/notification_service.py). Both the rating action and
  the playlist-add action live in the *same* file, so I diffed them side by side. `add_to_playlist()`
  ends with a `create_notification(...)` call gated on `song.shared_by != added_by_user_id`;
  `rate_song()` had **no equivalent call at all** — it committed the `Rating` and returned. That
  structural asymmetry between two otherwise-parallel "friend interacts with your song" actions was
  the moment it was clearly the cause, not just suspicious.
- **The root cause:** `rate_song()` was missing the notification step entirely. It persisted the
  rating and returned, so the song's original sharer was never told their song had been rated. The
  playlist-add path had the notify step; the rating path was simply never given one. Nothing was
  "wrong" in the rating logic itself — a required side effect was absent.
- **My fix and side-effect check:** After the `db.session.commit()` in `rate_song()`, added a
  `create_notification()` call — `notification_type="song_rated"` with a human-readable body —
  guarded by `if song.shared_by != user_id:` so users aren't notified for rating their own songs,
  mirroring `add_to_playlist()`'s guard exactly. Verified both sides of that guard: a friend rating
  the song produces exactly one `song_rated` notification for the sharer; the sharer rating their own
  song produces none. Ran the full suite (`pytest tests/`) — 13/13 pass, so the rating upsert and
  the existing playlist-add notification behavior are unaffected.
