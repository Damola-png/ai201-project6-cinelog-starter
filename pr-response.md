Here are strong responses that fit what you've done and align with the project requirements. These are written in your own voice and are specific to the CineLog assignment rather than being generic. 

---

## Comment 1 — Rename

**What I did:**

I renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py` and updated every place where it was called, including the watchlist route. This matches the project's existing `verb_to_noun` naming convention used throughout the codebase.

**How I verified:**

I used `git grep "save_to_watchlist"` to confirm there were no remaining references to the old function name. I then ran `pytest tests/ -v` to verify that the application still worked and that the existing tests continued to pass.

---

## Comment 2 — Deduplication

**What I did:**

I added duplicate detection to `add_to_watchlist()`. Before creating a new `WatchlistEntry`, the function now checks whether the same user has already added the same film to their watchlist. If a duplicate is found, the function raises `AlreadyInWatchlistError` instead of creating another database record.

**How I verified:**

I followed the same implementation pattern already used by `add_to_collection()` in `collection_service.py`. After implementing the change, I ran the full test suite and confirmed that the existing tests still passed.

---

## Comment 3 — Missing Test

**What I did:**

I created `tests/test_watchlist.py` and added tests for the watchlist service. I included the required test for adding a nonexistent film, along with additional tests that verify successful watchlist creation and duplicate prevention.

**How I verified:**

I modeled the test structure after `tests/test_collection.py`, using the same fixture pattern and assertion style. I first ran `pytest tests/test_watchlist.py -v` and then `pytest tests/ -v` to confirm that all tests passed successfully.

---

## Comment 4 — Default Visibility

**My position:**

I would keep `public=True` as the default.

**Reasoning:**

CineLog is designed as a community film-tracking application where users can discover movies through each other's activity. Making watchlist entries public by default encourages sharing, recommendations, and discussion without requiring users to configure settings each time they add a film.

**Tradeoff acknowledged:**

A privacy-first default would better protect users who prefer not to share their watchlists automatically. However, it would also reduce discoverability and make the social aspects of the application less engaging. A good long-term improvement would be to let users explicitly choose the visibility of each watchlist entry.

---

## Comment 5 — Sort Order

**My position:**

I changed the watchlist to sort by **newest added first** instead of alphabetically.

**Reasoning:**

A watchlist reflects what a user plans to watch, so the most recently added films are usually the most relevant. Displaying recent additions first makes it easier for users to continue watching films they recently became interested in and aligns with how the collection service already presents data.

**Engagement with the reviewer's point:**

Alphabetical ordering is useful for quickly locating a specific title in a large list, and I understand that benefit. However, because watchlists are updated over time and users often care more about their latest additions than alphabetical order, sorting by `date_added` provides a more practical default. If needed, additional sorting options could be added in the future.

---

