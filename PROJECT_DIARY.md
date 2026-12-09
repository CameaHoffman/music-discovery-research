# Music Discovery Research — Project Diary

A running record of progress, decisions, and the next step. Dates use America/Los_Angeles. Earlier entries were reconstructed from the project conversation and Git history; commit dates may differ from when work began.

## Current position — December 8, 2026

- **Working sample:** 68 eligible track entries from the original 100 EDM search results, released January 1–September 1, 2026, inclusive. No missing or repeated ISRCs within the filtered sample; 143 artist credits represent 133 unique artist IDs.
- **Stream collection:** Playwright retrieved numerical counts for all 68 pilot tracks, with no missing counts. The latest function reuses one browser, saves after each attempt, and remembers the active session across kernel restarts. Resuming skips saved failures as well as successes.
- **Pilot results:** No counts below 1,000; three below 50,000, including one below 5,000. Minimum 3,413; median 615,952.5; maximum 20,421,592. The largest plotted group is 100,000–500,000 streams (27 tracks), which is a frequency range, not the mean.
- **Working tables:** Original metadata and artist tables remain available. `edm_2026_pilot_collection_df` supplies the 68 URLs; `edm_2026_pilot_observations_df` holds track identities, artist names, search genre, counts, UTC timestamps, and statuses. Progress CSVs retain collected observations.
- **Beatport test:** Five complete chart records with ranks 1–5 are saved in the notebook output. The function reads metadata within each row and waits for the fifth row before extracting. Earlier testing required manual human verification; unattended access is not established.
- **Next step:** Build a separate full-chart collection function, keeping the five-track test intact. Add observation timestamps, preserve partial results, and verify 100 unique track URLs and ranks 1–100 before declaring the chart complete. Full-chart collection and Spotify matching of these five records are not yet tested.
- **Current direction:** Test Beatport genre-chart discovery followed by Spotify recording matching. A possible study compares Beatport sales rank with Spotify all-time streams; a discovery app or reusable API remains a potential product, not a finalized implementation plan.
- **Still unresolved:** Suitable and permitted data access, matching reliability, interpretation of blank counts, and coverage beyond the pilot. Chart rank is not a sales quantity, and release age affects cumulative streams. The original below-1,000 threshold remains unchanged; a below-5,000 threshold is only exploratory.

## December 8, 2026 — Successful five-track metadata test

- Reviewed the saved extraction function: its initial navigation allowed 60 seconds, but it waited only 15 seconds for the first row before reading the available rows. Changed the row wait to allow up to 60 seconds for the fifth matching row to be attached; this is a readiness check, not a fixed one-minute pause.
- Confirmed the notebook output contains five complete records with ranks 1–5: “Force Majeure,” “Burning Sky,” “Dārin,” “Crusher Wheels,” and “Wisdom To The Wise” (Joris Voorn Remix). Verified duration conversions of 297, 304, 352, 300, and 291 seconds respectively.
- Added a conclusion to section 15 distinguishing successful five-row extraction from unverified full-chart and unattended collection. The saved test call displays the returned list; assignment to `beatport_test_tracks` was suggested for subsequent dataframe creation, not confirmed as implemented.
- Agreed to preserve this test and next build a separate full-chart function with timestamps, completeness checks, and partial-result saving. No 100-track collection or new Spotify matching was performed in this session.

## December 6, 2026 — Track-row inspection and expanded extraction

- Extended the Beatport access test to extract title, version, and URL. Inspected artist and duration HTML, then obtained the shared row container so fields could be read from the same track rather than matched by separate page-wide lists.
- The supplied row identified “Force Majeure” as credited to Chlär and Primal Instinct Records, released October 30, 2026, with duration 4:57. This corrected the earlier search-result association of that URL with SAMA and a future preorder; the actual chart HTML is the stronger evidence.
- Expanded the function to return chart rank, title, version, all displayed artist credits, label, genre, release date, duration text, duration in seconds, and Beatport URL. The run returned two complete records despite the intended five-record test.
- Manual human-verification prompts interrupted the process. Recorded that collection was human-assisted and that a partial chart must not be treated as a complete or empty dataset. Proposed waiting for five rows before extraction; the successful revised test followed on December 8.

## December 1, 2026 — Genre-search limitations and Beatport discovery tests

- Revisited the portfolio direction: retain the notebook as the research foundation for a possible DJ discovery app or reusable data API. Discussed rule-based filtering and ranking as alternatives to model training; data-access permissions and a useful discovery source still need validation before building the larger system.
- Obtained a fresh Spotify client-credentials token and tested genre/year searches in the US market. Minimal-techno and hard-techno searches returned tracks without a year filter but no reported 2026 matches. Minimal techno returned older releases in wider ranges but no reported 2025–2026 matches; artist-based search for Charlotte de Witte did retrieve a 2026 release. These results do not establish deliberate hiding or genre removal.
- Added notebook section 14 to document the query tests and evidence limitations. A subsequent 2024-only minimal-techno query returned **5 tracks, not 10**: `limit=10` was the requested maximum. All five were compilation entries with distinct track IDs and ISRCs. The broader 2024 techno query reported **56 matches**, while raw techno returned none; these are query totals, not genre release totals.
- Explored separating genre discovery from Spotify measurement using Beatport. The first “Force Majeure” candidate appeared to be a future preorder and was not confirmed as a match. “Code Dub” by Tom Rotzki produced one Spotify candidate matching artist, title, November 27 release date, and approximately 6:11 duration. Spotify ID: `4xtBRgO8hhR42fgmtLqKiG`; ISRC: `NL3M12640739`. Beatport’s ISRC was not compared, and no stream count was recorded for this example.
- Proposed comparing the Beatport **Techno (Raw / Deep / Hypnotic) Top 100** with Spotify counts. This creates a defined chart sample for studying sales rank versus streaming exposure, not a representative sample of all techno. Beatport rank does not disclose sales quantities, and its current chart and Spotify all-time counts describe different time frames.
- Began section 15 and supplied a small Playwright test to open the chart, print its HTTP status and title, and allow visual inspection. The research tool received a 403 response; browser access and chart extraction were not yet demonstrated. Ended at checking the notebook’s Playwright installation/import before running the test. No new packages or successful chart collection were confirmed in the session.

## November 24, 2026 — Automated collection, progress saving, and pilot analysis

- Investigated third-party stream-data services, then tested direct collection from a known Spotify URL. The HTML returned by `requests` lacked the play-count element; inspecting the browser identified `data-testid="playcount"`, visible while logged out. Playwright retrieved 2,424,369 for “Carne y Tambor,” matching the manual check.
- Built and tested a three-track batch function with track IDs, titles, artist names, integer counts, UTC observation times, and retrieval statuses. Added `search_genre` as the source-query label. Preserved each development stage in a separate notebook section and added the observation dataframe to the reference table.
- Revised the batch function to reuse one browser, then added CSV saving after each attempt using a temporary file before replacing the checkpoint. Added automatic session filenames, an active-session pointer, a fresh-session option, and a check against loading saved tracks outside the supplied dataframe. Saved failures remain unresolved and are skipped on resume, not converted to zero.
- Recovered the latest notebook edits after an accidental revert. Reviewed installation cells, corrected the resume description, and expanded the dataframe reference. Checkpoints include `3a7e535` (single-track retrieval), `1125ddc` (batch retrieval, pushed), and `9a42c5d` (browser reuse and resumable observations).
- Ran collection across all 68 eligible pilot tracks with no missing counts. Found no tracks below 1,000, three below 50,000, and one below 5,000. Corrected the earlier conclusion that there were no tracks below 50,000.
- Examined quantiles and plotted the distribution. Replaced the difficult-to-read log box plot with labeled bars showing counts in explicit stream ranges; the bars total 68 tracks. The 100,000–500,000 range contains the most tracks (27); it is not the mean.
- Discussed possible future app use and user-selected genres, while keeping discovery separate from count retrieval. Considered a below-5,000 threshold and subgenre searches as future research directions; neither establishes representative coverage or confirms that low-stream tracks are underserved.

## November 23, 2026 — Public stream observations and sampling limitations

- **Outcome:** Established a five-track manual baseline and identified the sampling problem that motivated the next day’s automation work. These observations remain separate from the later automated counts because they were collected at different times.
- Created `stream_test_df` from the first five eligible tracks and extracted readable Spotify links. Added it to the DataFrame reference and organized steps 7 (artist credits) and 8 (public stream-count visibility) in the notebook.
- Opened the five links and manually observed counts in the web player: 4,592,700; 2,418,105; 1,704,503; 7,183,220; and 4,355,925. Recorded each observation with its track identity and date in notebook Markdown cells and the simple `observations.md` table.
- Chose a Markdown observation log instead of appending rows to an in-memory DataFrame, avoiding duplicate entries when notebook cells rerun. Kept the table concise, with observation date first and viewing method recorded as web player.
- All five tracks exceeded one million plays. This confirms visible numerical counts for those tracks, but does not establish that low-stream tracks can be found or classified reliably. The five tracks were the first eligible results, not a random sample.
- Paused further manual checks to investigate sampling. Finding low-stream tracks and estimating the percentage of all eligible tracks below 1,000 are different tasks; deliberately selecting low-stream tracks would bias a prevalence estimate. Substack remains deferred until the streaming-data goals are feasible.

## November 21, 2026 — Artist analysis, organization, and feasibility priorities

- Expanded the eligible tracks’ artist lists with `explode()` to create `track_artist_df`, with one row per track–artist credit. Extracted artist IDs and names and retained `track_id` to link each credit back to its track; reset only the new table’s index.
- Counted and independently verified **133 unique artist IDs across 143 credits on 68 tracks**, with no missing artist IDs. Collaborations explain why the artist count exceeds the track count; 37 of the 68 tracks credit multiple artists.
- Added a DataFrame reference near the top of the notebook documenting each table’s contents, source, row meaning, and counts. Included reminders that derived tables must be rebuilt after upstream changes and that track/album indexes must stay aligned until filtering is complete.
- Created the project diary and arranged daily entries newest first, with a current-position summary at the top. Committed and pushed the diary (`905db56`) and its ordering correction (`b1ee5e7`).
- Verified that notebook code runs in order and committed the artist analysis, DataFrame reference, and diary update as `be1bba8` — `feat: analyze artist credits and document EDA dataframes`. Raw JSON remained untracked and unchanged; this commit did not export separate DataFrame files.
- Considered a Substack to communicate the research, then decided to postpone it until the streaming-data goal is shown to be achievable. Shifted the immediate priority from further descriptive analysis to testing stream-count access.
- Proposed a small stream-observation test on **5–10 tracks** before attempting the full sample. No stream observations were collected that day; blank displays remain distinct from confirmed under-1,000 counts, and the collection method still needs to be established.

## November 17, 2026 — Data preparation, dates, and duplicate checks

- Confirmed 100 entries and 15 original top-level columns with no top-level missing values. Clarified that `isna()` does not inspect inside dictionaries or lists, and that `json_normalize()` flattens structure rather than cleaning values.
- Expanded album dictionaries into `album_df`, inspected dates, and converted `release_date` with `pd.to_datetime(..., errors="coerce")`. Checked for failed or missing dates and kept validation focused on fields used in the research.
- Created `filtered_album_df` for the inclusive January 1–September 1 window: 68 entries qualified and 32 were later releases. Used the retained indexes to create the corresponding `filtered_tracks_df`; original tables remained available.
- Distinguished Spotify track IDs from ISRC recording identifiers. Extracted ISRCs into a new column before creating filtered copies, then checked missing ISRCs and duplicates. The 68-entry sample has no missing or repeated ISRCs.
- Organized notebook headings into inspection, preparation, study-window selection, and duplicates while preserving existing code and comments. The full dataset's shared ISRC belongs to two releases of “Confused,” one inside the window and one after it; filtering removes the later entry.
- Committed successive notebook checkpoints: `d91c283` (initial exploration), `c964ae2` (date validation and filtering), `dd3b321` (aligned filtered tracks), and `2451fe3` (EDA organization and ISRC extraction). Later notebook edits remain subject to their own review and commit.

## November 16, 2026 — Repository and notebook setup

- Initialized the project repository under `Documents/GitHub/music-discovery-research`. Created the README-only first commit: `d1f5cab` — `docs: define research mission and pilot scope`.
- Published the repository on GitHub and set its description and topics. Established the distinction between local commits and pushing them to GitHub; raw data remained untracked.
- Discussed an AI-assisted portfolio approach emphasizing research decisions, verification, and understanding. Decided to explore in a Jupyter notebook before extracting reusable Python functions.
- An initial generated EDA was too elaborate for the desired learning pace and was removed, preserving the opening research questions. Restarted incrementally: load JSON, create `tracks_df`, inspect structure, and check missing values.

## November 14, 2026 — Recovering the project and defining its mission

- Located the original project and all ten downloaded JSON files. Combined the batches without altering the source files; the combined file was subsequently renamed `100_edm_tracks.json`.
- Verified 100 distinct Spotify track IDs and 99 distinct ISRCs in the full dataset. Discussed reusable processing and reviewed the Music Metadata Engine and ETL Kit as related projects.
- Drafted a README covering research questions, scope, data requirements, counting rules, and limitations. Proposed reusable music processing in the Music Metadata Engine while keeping study-specific decisions in this project; no integration was implemented.
- Added a future question about whether strategic genre labeling in underserved categories affects discoverability. Recorded it as a hypothesis requiring evidence, alongside ambiguity and search indexing as alternative explanations.
- Reviewed the README, removed collaboration-specific instructions from the public document, and discussed neutral project-focused wording. Selected `music-discovery-research` as the repository name.

## November 1, 2026 — API setup and feasibility tests

- Defined an initial study of techno releases dated January 1–September 1, 2026, starting with about 100 tracks. Target fields included track and artist IDs, release dates, ISRCs, Spotify URLs, and eventual public stream observations.
- Created a Spotify developer app and used Terminal requests to authenticate, search, and retrieve track metadata. Also tested user authorization and reading an owned playlist; that playlist contained older music and served only as an access test.
- Investigated unexpectedly sparse techno search results through genre, year, and artist comparisons. A known Marcel Dettmann track was retrievable directly and by title, but disappeared when genre filters were added. Techno searches reported 61 matches for 2024, one for 2025, and none for 2026; these were query results, not actual release totals. FUTURE QUESTION: Does incorrect genre
- Broadened the pilot to EDM using `genre:"electronic dance music" year:2026`. Downloaded ten batches of ten entries. The folder timestamp `20261102T021833Z` is UTC and corresponds to November 1 in Los Angeles.
- Observed blank public play counts in the desktop app and web player. Kept “blank/not displayed” separate from a presumed under-1,000 classification because the meaning of every blank has not been verified.

## Diary maintenance

- Insert each new dated entry above the previous daily entry (newest first) on workdays summarizing completed work, important findings or decisions, and remaining questions. Keep entries brief and distinguish discussion from implementation.
- Update “Current position” when the working dataset or next action changes. Record commits when relevant, but do not treat a local commit as evidence of a successful push.
