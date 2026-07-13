# PR Response Doc — CineLog Watchlist Feature

## AI Usage
I used Claude Code (an AI coding assistant) throughout this project. Specific ways:

1. **Codebase orientation.** Before writing any watchlist code, I had it summarize `models.py`, explain `add_to_collection()` step by step (including exactly what happens when `film_id` doesn't exist), and describe the pattern used across `test_collection.py`. This is what my watchlist tests and service functions are based on.

2. **Debugging setup issues.** When the app first returned a 404 and later a 403 in the browser, I asked it to help figure out why. It turned out the 404 was actually expected (there's no frontend route), and separately my fork was missing the `feature/watchlist` branch entirely because I'd left "Copy the main branch only" checked. It helped me add the original repo as an `upstream` remote and fetch the branch from there instead of re-forking.

3. **Catching a bug beyond what I asked for.** While working on Comment 5 (sort order), it found that `get_watchlist()` was completely broken independent of sort order — `WatchlistEntry` had no relationship to `Film` defined, so `entry.film` raised an `AttributeError`. It flagged this to me and asked how I wanted to handle it before touching anything, rather than just fixing it silently. I asked it to bundle the fix with the sort-order commit, since the sort order couldn't be tested without `get_watchlist()` working in the first place.

4. **Drafting Comment 4 and Comment 5.** I asked it to write both design responses directly, taking a clear position, naming what I was optimizing for, and engaging with the tradeoff/reviewer's point, per the assignment's requirements. For Comment 4, it argued for keeping `public=True` by default since CineLog is a community app and most users won't proactively flip a privacy setting, while acknowledging that a watchlist can reveal more of someone's current interests than a collection does. For Comment 5, it argued for switching to `date_added` sorting to match the reviewer's preference and to stay consistent with `get_collection()`, while agreeing that alphabetical still makes sense for the film catalog specifically. I read through both arguments against my own understanding of the app and kept them as my final answers, since the reasoning matched how I actually think about the product.

5. **Verifying commit format before finalizing.** Before finishing, I had a separate, fresh AI session (no memory of the work done) independently inspect my `git log --oneline` output and the actual diffs, and asked it directly whether the messages followed conventional commit format and whether any commit bundled multiple logical changes that should be split. It confirmed one commit I already knew was bundled (intentionally, and already explained above) and flagged one more possible case, which I considered and chose not to change since it matched a pattern already used in the project's own first commit.

I didn't just accept AI output at face value — for anything described as a bug, I ran the actual code myself (a real Flask test client request, or a manual script hitting the service functions) to confirm before committing a fix, and ran the full test suite after every change.

## Comment 1 — Rename
**What I did:** Renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py` so it matches the verb_to_noun naming pattern the rest of the codebase uses, like `add_to_collection()`. I also updated the import and the one place it was called in `routes/watchlist/watchlist.py`.
**How I verified:** I searched the whole project for `save_to_watchlist` to make sure I didn't miss a reference, and got nothing back, so the rename was complete. I also ran the test suite (`pytest tests/`) afterward and all 4 tests still passed.

## Comment 2 — Deduplication
**What I did:** Added a check in `add_to_watchlist()` that looks for an existing `WatchlistEntry` with the same `user_id` and `film_id` before creating a new one, same as `add_to_collection()` does. If one already exists it raises a new `AlreadyInWatchlistError` instead of just adding a duplicate row. I defined that error in `watchlist_service.py` the same way `collection_service.py` defines its own errors.
**How I verified:** I wrote a small script that added the same film to a user's watchlist twice and confirmed the second call raised `AlreadyInWatchlistError` instead of silently creating a second entry. I also ran the existing test suite and all 4 tests still passed.

## Comment 3 — Missing test
**What I did:** Created `tests/test_watchlist.py` and wrote `test_add_to_watchlist_nonexistent_film_raises`, which mirrors `test_add_to_collection_nonexistent_film_raises` from `test_collection.py`. It uses the same `app` and `sample_user` fixture pattern and checks that calling `add_to_watchlist()` with a film_id that does not exist raises `FilmNotFoundError`. One difference from the collection test: film_id here is a plain integer instead of a UUID, since this branch predates the UUID refactor on main, so I used a fake integer id (`999999`) instead of a fake UUID string.
**How I verified:** Ran `pytest tests/test_watchlist.py -v` and it passed. Also ran the full suite (`pytest tests/`) afterward and all 5 tests passed.

## Comment 4 — Default visibility
**My position:** I think `public=True` should stay as the default for `WatchlistEntry`.
**Reasoning:** CineLog is described as a community film tracking app, so the whole point of the product is that people can see what other people are watching and want to watch. If a new watchlist entry defaulted to private, most users would probably never think to go flip it to public, since changing a default setting is not something most people do. That would mean the watchlist feature basically never gets used for its main purpose, which is letting friends see what you want to watch so they can recommend things, plan a watch party, or just see what is popular. I am optimizing for the person who just wants to add a film and move on, not the person who is thinking carefully about their privacy settings every time they add something.
**Tradeoff acknowledged:** The real cost here is that a watchlist can say more about someone than a collection of films they already watched. It is closer to showing your current interests or mood, which some users might not want visible right away, especially before they have had a chance to think about it. Someone could add a film to their watchlist assuming it is just for themselves and be surprised later that other users could see it. If we wanted to reduce that risk without changing the default, a reasonable middle ground would be to make sure the API response always includes the `public` field clearly (which it already does) and to make it easy to change per entry, so users are not stuck with a choice they did not realize they were making.

## Comment 5 — Sort order
**My position:** I went with the maintainer's preference and changed `get_watchlist()` to sort by `date_added` descending (newest first), instead of alphabetically by title.
**Reasoning:** A watchlist is really a list of things you recently decided you want to watch, so the most useful view is usually "what did I just add," not "what starts with A." This also makes the watchlist behave the same way as the collection, since `get_collection()` already sorts by `date_added` descending. Having one endpoint sort alphabetically and the other sort by recency would be a confusing inconsistency for anyone using both endpoints, since they would have to remember which one behaves which way.
**Engagement with reviewer's point:** I agree with the reviewer that alphabetical ordering makes more sense for something like the film catalog, where you are browsing and might want to find a specific title quickly, which is why `list_films()` sorts by title. But a personal watchlist is not a catalog someone is searching through, it is closer to a queue of intent, and recency is the more useful signal there. While implementing this I also found that `get_watchlist()` was actually broken before this change, since `WatchlistEntry` had no relationship defined back to `Film`, so `entry.film` raised an `AttributeError` regardless of what we sorted by. I added that relationship as part of this same fix, since there was no way to test or use the new sort order without it working in the first place.

## Comment 6 — Rebase
**What conflicted:** `models.py`. The `feature/watchlist` branch was created before main's `refactor: migrate film IDs from integer to UUID` commit. That refactor changed `Film.id` from an integer to a UUID string and updated `CollectionEntry.film_id` to match, but since the watchlist feature was not on main yet, the refactor commit also deleted the entire `WatchlistEntry` class as a side effect. So when I rebased onto main, git could not figure out where `WatchlistEntry` was supposed to go, since the class it was patching against no longer existed on the new base.
**How I resolved it:** I put the `WatchlistEntry` class back in `models.py`, but updated `film_id` from `db.Column(db.Integer, ...)` to `db.Column(db.String(36), ...)` so it matches the new UUID `Film.id`, the same way `CollectionEntry.film_id` was already updated in the refactor. I kept the `film` relationship line from my Comment 5 fix as part of the same class. After that, I went through the rest of the watchlist code and found a few leftover references that assumed integer film IDs from before the rebase: a docstring in `watchlist_service.py`, a docstring in `routes/watchlist/watchlist.py`, and the fake film_id in `test_watchlist.py` (`999999`, which I changed to a fake UUID string like the one used in `test_collection.py`). None of these caused test failures, since a nonexistent integer or a nonexistent UUID both just fail to match, but they were misleading given the rest of the codebase is UUID-based now.
**How I verified no conflict remains:** After `git rebase --continue`, I ran `pytest tests/ -v` and all 5 tests passed. I also wrote a small manual script that created a `User` and two `Film` rows, called `add_to_watchlist()` with the real UUID film ids, confirmed the entry stored the UUID correctly, confirmed calling it again with the same film_id still raised `AlreadyInWatchlistError` (Comment 2 still works), and confirmed `get_watchlist()` still returned films newest-first (Comment 5 still works).

I then ran `git fetch origin` followed by `git rebase origin/main` directly, and got "Current branch feature/watchlist is up to date," confirming my branch was already fully rebased onto the latest `origin/main` (both pointed at the same commit, `bbe206c`). Finally, I ran `git log --oneline --merges main..feature/watchlist`, which returned no output, confirming there are no merge commits anywhere in my branch history, matching the CONTRIBUTING.md rule against merging main into a feature branch.

I also went back and cleaned up my commit history so every commit (not just the ones I wrote from scratch) uses conventional format and represents one logical change. Two commits I inherited from the starter branch needed work: one had no prefix at all and literally read "added watchlist model and endpoint / fixed a bug / more changes" (which is almost word-for-word CONTRIBUTING.md's own "not acceptable" example), so I reworded it to `feat: add watchlist service and add_to_watchlist endpoint`. Another one, `fix: update film retrieval method to use db.session.get...`, actually bundled two unrelated changes: a `Query.get()` → `db.session.get()` modernization, and an unrelated fix moving the watchlist blueprint import inside `create_app()` (the original top-level import in `app.py` would have crashed with a circular import, since it ran before `db` was even defined). I split that into two commits using an interactive rebase (`git rebase -i`, reword + edit + reset + two commits + continue).

Before finalizing, I had a fresh AI session (with no memory of my work, so it couldn't just agree with me) independently review `git log --oneline` and inspect each commit's actual diff, and asked it directly: do these follow conventional commit format, and are any of them bundling multiple logical changes? It confirmed one already-known bundled commit (the sort-order fix above, which I'd already decided to leave as one commit since the relationship bug had to be fixed before the sort order could even be tested) and raised one additional point: that my initial `feat: add watchlist service and add_to_watchlist endpoint` commit technically adds two endpoints (GET and POST) under one commit. I considered this and decided not to split it further, since `main`'s own first commit, `feat: initial CineLog API with film collection feature`, does the exact same thing (bundles multiple endpoints under one feature commit) — splitting mine further would be inconsistent with the project's own precedent. I also double-checked the full history myself against the Conventional Commits spec afterward (valid types, imperative mood, no trailing periods) rather than just taking the AI review at its word.

**Final commit history** (screenshot below), confirming at least 4 commits with conventional messages and no merge commits:

![git log --oneline output showing 12 commits, the top 8 with conventional feat/fix/refactor/test prefixes](screenshots/git-log.png)

(Note: this screenshot was taken right after the history cleanup above. One more commit, `fix: return 404/409 instead of 500 for watchlist add errors`, was added afterward — see the PR Description below for why.)

## PR Description

### What this feature does
This adds a watchlist to CineLog, separate from the existing "collection" (films already watched). A user can add a film they want to watch later, view their whole watchlist, and the API prevents adding the same film twice.

- `GET /watchlist/<user_id>` — returns all films on a user's watchlist, newest-added first.
- `POST /watchlist/<user_id>/add` — adds a film to a user's watchlist. Body: `{ "film_id": "<uuid>" }`.
  - Returns `201` with the new entry on success.
  - Returns `404` if the film_id doesn't exist.
  - Returns `409` if the film is already on that user's watchlist.

### Design decisions
- **Default visibility (`public=True`):** New watchlist entries default to public. CineLog is a community app, and most users won't proactively flip a privacy setting, so defaulting to public is what makes the feature actually useful for its intended purpose (friends seeing what you want to watch). The tradeoff: a watchlist can reveal more of someone's current interests than an already-watched collection does, and a user could be surprised their entry is visible to others. See Comment 4 above for the full reasoning.
- **Sort order (`date_added` descending):** `get_watchlist()` returns films newest-added first, matching `get_collection()`, instead of alphabetically by title. A watchlist is closer to a queue of intent than a catalog to browse, so recency is the more useful signal. See Comment 5 above for the full reasoning, including a bug this uncovered (a missing `WatchlistEntry.film` relationship that made `get_watchlist()` crash regardless of sort order).

### How to manually test
1. Start the app: `python app.py` (runs on `http://127.0.0.1:5000`).
2. Create a user and a film in the database (there's no signup/admin endpoint — easiest is a short Python shell using `app.app_context()`, `db.session.add(...)`, `db.session.commit()`, same as the test fixtures do).
3. Add a film to the watchlist:
   ```
   curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
     -H "Content-Type: application/json" \
     -d '{"film_id": "<film_id>"}'
   ```
   Expect `201` and the new entry back, with `"public": true`.
4. View the watchlist:
   ```
   curl http://127.0.0.1:5000/watchlist/<user_id>
   ```
   Expect a `200` with a list containing that film.
5. Add the same film again with the same request from step 3. Expect `409` with an "already on this user's watchlist" error, not a duplicate entry.
6. Add a film_id that doesn't exist, e.g. `"00000000-0000-0000-0000-000000000000"`. Expect `404`, not a server error.
7. Add a second film with a later timestamp than the first (or just add it after some time has passed) and re-check step 4 — the most recently added film should appear first in the list.
8. Run the automated test suite: `pytest tests/ -v`. All 5 tests should pass.
