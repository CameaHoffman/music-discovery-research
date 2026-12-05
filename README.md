# Music Discovery Research

Research into electronic-music discovery, release metadata, and differences between sales-chart performance and streaming exposure.

## Mission

Develop a transparent workflow for discovering electronic music across platforms, matching recordings accurately, and comparing their visibility. The initial Spotify pilot tested metadata preparation and public stream-count collection. The current exploration uses Beatport genre charts as a discovery source and Spotify as a source of matched recording metadata and observed play counts.

The immediate question is whether tracks performing well on Beatport also accumulate substantial Spotify streams. A possible longer-term outcome is a DJ discovery app or reusable music-data API. Neither is implemented; reliable discovery, permitted data access, and matching quality must be established first.

## Current exploration: Beatport chart rank and Spotify streams

- **Source:** Beatport’s [Techno (Raw / Deep / Hypnotic) Top 100](https://www.beatport.com/genre/techno-raw-deep-hypnotic/92/top-100), captured as a dated chart snapshot.
- **Comparison:** Beatport sales rank versus Spotify all-time stream counts observed at collection time. Chart rank is not a sales quantity, and the two measures describe different time frames.
- **Matching:** Search Spotify by title and artist, then compare version, duration, release metadata, and ISRC where available. Keep ambiguous and unmatched records visible.
- **Scope:** A chart-selected sample, not all techno releases. This exploration is separate from the original 2026 EDM pilot and its release window.
- **Status as of December 5, 2026:** Playwright opened the chart successfully (HTTP 200), and the ranked page was visually confirmed. A track-title HTML element was inspected. Automated chart-row extraction and a full matched chart dataset have not yet been verified.

Research questions for this phase:

1. How many chart entries can be matched confidently to the same recording on Spotify?
2. How are available Spotify stream counts distributed across the matched tracks?
3. Which tracks combine a high Beatport chart position with relatively low Spotify counts?
4. How do release age, version differences, and unmatched or missing observations affect the comparison?

The title-and-artist search for **“Code Dub” by Tom Rotzki** returned one strong Spotify candidate, with a matching release date and approximately 6:11 duration. A shared ISRC across both sources has not been verified, and no stream observation has been recorded for that example.

## Original pilot research questions

For releases dated **January 1 through September 1, 2026, inclusive**, the initial questions were:

1. How many qualifying tracks can be identified through the documented collection method.
2. How many unique credited artists are associated with those tracks.
3. How many identified recordings have fewer than 1,000 all-time Spotify streams at the time of observation, if a reliable classification method can be established.
4. What percentage of the eligible sample falls below that threshold, with unknown cases reported separately.

All-time stream counts are measured as of observation, not as of the release-window cutoff. The separate rolling 12-month royalty eligibility threshold is outside this study.

## Original Spotify pilot scope

- **Music:** EDM, initially operationalized through Spotify search using `genre:"electronic dance music"`.
- **Release window:** January 1–September 1, 2026.
- **Catalog availability:** United States. The account used for collection is registered in the US.
- **Pilot size:** Approximately 100 raw search results, with potentially fewer eligible recordings after date checks and deduplication.
- **Sampling method:** Search-returned results, not a random or representative sample of all EDM releases.
- **Completed phase:** Metadata preparation and stream collection for the eligible pilot. No model training has been performed.

The scope began with techno. Tests showed that Spotify's techno genre filter excluded known examples and returned very few recent matches. Broader EDM searches returned results, but broader wording does not establish comprehensive coverage.

## Findings so far

- Combined ten Spotify search batches into `100_edm_tracks.json`: 100 distinct track IDs and 99 distinct ISRCs.
- Filtered to 68 eligible release entries, with no missing or repeated ISRCs within that sample. Expanded 143 artist credits representing 133 unique artist IDs.
- Retrieved displayed Spotify counts for all 68 tracks using Playwright. Collection supports browser reuse, saving after each attempt, and resuming an active session.
- Observed no tracks below 1,000 streams, three below 50,000, and one below 5,000. Counts ranged from 3,413 to 20,421,592; the median was 615,952.5. These are saved pilot observations, not live counts.
- Genre-search tests exposed limited coverage: on December 1, the 2024 minimal-techno query reported five matches and the broader techno query reported 56. Recent artist-based search worked even when tested genre/year combinations returned no matches. The cause remains unknown.
- Beatport chart access has passed an initial browser test; cross-platform collection remains exploratory.

The API’s reported search total describes that query’s results, not the number of releases in a genre. The pilot’s absence of below-1,000 observations does not establish their absence from the wider catalog. Low streams alone do not prove a recording is underserved.

## Data to retain

For each source record, retain:

- Source and Spotify track ID.
- Track title and Spotify URL.
- Every credited artist's name and Spotify ID.
- Album or release ID, release date, and date precision.
- ISRC, when available.
- Collection query, market, source batch, and collection timestamp when known.
- Public play-count observation, observation date, and collection method when collected.
- Derived classification, its basis, and any uncertainty.
- For chart research: Beatport track ID and URL, chart URL/category, rank, snapshot timestamp, version, label, and duration when available.
- Cross-platform matching status and evidence, including unmatched or ambiguous candidates.

Keep original observations separate from derived values. Missing information must remain identifiable rather than being silently filled in.

## Cleaning and counting rules

1. Preserve the original downloaded files.
2. Standardize source-specific fields into a shared track-record structure.
3. Check required fields and report missing, invalid, or incomplete values.
4. Apply the date rules for the specific study. The original pilot uses its inclusive release window; chart snapshots are a separate sample. Flag dates whose precision prevents a confident decision.
5. Identify repeated track IDs and shared ISRCs. Preserve links to every source release when grouping recordings.
6. Count unique artists by Spotify artist ID, including collaborators.
7. Report raw entries, eligible release entries, deduplicated recordings, unique artists, exclusions, and unresolved cases separately.

An album's release date is not necessarily a recording's original release date. Reissues and compilations require an explicit inclusion rule before final research counts are produced. A missing ISRC must not cause unrelated records to be merged.

## Stream-count feasibility

The pilot demonstrated retrieval of displayed numerical counts for 68 tracks. That technical result does not establish reliable access for every track or permission to operate a public collection service. Data-access and redistribution requirements remain to be verified for the intended product.

Spotify's official Web API does not supply all-time track stream counts. During initial checks, some public play counts appeared blank in both the desktop app and web player.

The working hypothesis is that these blanks may indicate fewer than 1,000 streams, but it has not been verified that every blank has that meaning. Record **blank/not displayed** as the observation. Any **presumed under 1,000** classification must be clearly labeled as an assumption and reported separately from confirmed classifications.

Before calculating the final percentage, define the classification evidence, treatment of unknowns, and denominator. The feasibility study may conclude that this research question cannot yet be answered reliably with the available data.

## Relationship to existing projects

### Music Metadata Engine

Proposed home for reusable music-specific processing: a Spotify JSON importer, a standard track structure, release-date handling, and recording identity checks. Its current focus is CSV-based DJ-library metadata; extending it is a proposed next stage, not completed integration.

### ETL Kit

Provides a useful pattern: read, validate, separate accepted and rejected records, and save outputs. Its current name-and-age validation is not directly applicable to music records. Reuse the design where useful; a package dependency is not required at this stage.

### This research project

Owns the study questions, collection provenance, dataset snapshots, date-window configuration, stream observations, analysis, and limitations. Research-specific decisions should remain visible here even when reusable processing lives in another project.

## Future research question: genre labeling and discoverability

Investigate whether some artists, labels, or distributors strategically label releases in genres they perceive as underserved to improve visibility, and whether mismatches between labels and musical content make discovery less useful for listeners.

Treat this as a hypothesis, not an established explanation for search results. Distinguish intentional misrepresentation from reasonable genre overlap, inconsistent terminology, missing metadata, and Spotify's own classification or search indexing. An unexpected search result alone does not establish who assigned a genre or why.

Future work should define what “underserved” means, establish a consistent method for assessing genre fit, and seek evidence about how labels are assigned before making claims about intent. This question is exploratory and does not change the initial pilot's scope.

## Viewing and reproducing the work

- [Exploration notebook](01_explore_spotify_releases.ipynb): preparation, pilot observations, analysis, search experiments, and the Beatport access test. Saved outputs and plots can be reviewed on GitHub without running the code.
- [Project diary](PROJECT_DIARY.md): dated progress, decisions, and open questions.
- [Manual observations](observations.md): the initial Spotify web-player checks.

Raw JSON, progress CSVs, and the active-session file are currently kept locally and are not included in the repository. Running the notebook from the beginning therefore requires the input data and the appropriate Python environment. Browser-based collection requires Playwright and its browser installation; fresh observations may differ from saved counts. Do not store credentials in notebook cells or outputs.

## Next steps

1. Test extraction of a few Beatport chart rows and verify titles, versions, artists, ranks, and links against the displayed chart.
2. Establish suitable access and data-use conditions before expanding chart collection or planning a public service.
3. Match a small set to Spotify, recording evidence and unresolved matches separately.
4. Collect available stream counts and retain observation timestamps and release-age context.
5. Evaluate matching coverage and collection reliability before expanding to a full chart snapshot or choosing an app/API architecture.
