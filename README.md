# What Drives Streams for an Independent Artist?

**A Spotify for Artists case study on my dad's music**

| | |
|---|---|
| **Role** | Data analyst (solo project) |
| **Tools** | R, tidyverse, ggplot2, changepoint, R Markdown |
| **Data** | 1,036 days of Spotify for Artists metrics (Jan 2024 – Nov 2026) and all-time streams for 48 songs |

[View the analysis code](spotify_analysis.Rmd)

*The data comes from a private Spotify for Artists account and is not included in the repository.*

---

## How this started

My dad, Joseph Deeb, writes, records, and releases his own music on Spotify. A while back he noticed a surprising number of streams coming from one small town in Maryland and asked me if I could figure out why. That question turned into a bigger one: what actually drives his streams, and what can he do to get more steady and frequent listening?

## At a glance

| A typical day | Release lifts lasted | Intentional listeners |
|---|---|---|
| **About 2 streams** | **5 weeks to almost 4 months** | **Grew from 63% to 84%** |

---

## The data

I downloaded two datasets from his Spotify for Artists account. The first has daily metrics like streams, listeners, saves, playlist adds, followers, and Spotify's 28-day listener counts (monthly, active, and super listeners). The second has the all-time streams and release date for each of his 48 songs, going back to 2007.

Before any modeling, I cleaned and matched the date formats between the two files, fixed two release dates that only listed the year, and built new variables like a 28-day rolling average, days since his last release, and whether a given day was a release day.

## My approach

1. **Explore the distributions** to see what a normal day looks like and where the unusual days are.
2. **Run regressions** to see which metrics move with streams, and which ones come before streams go up.
3. **Use a change point model** to find the dates where his everyday streams shifted to a new level and stayed there.
4. **Compare active and passive listening** across those periods to understand why some releases led to a lift and others didn't.

---

## Key insights

### 1. Most days have little streaming activity, with a few big moments

![Daily streams over time, with the November 2024 and August 2026 spikes labeled](streams-over-time.png)

A typical day for Joseph is about 2 streams. Two moments stand out: 848 streams on November 21, 2024, and a run of roughly 250 to 300 streams a day from August 3 to 8, 2026. Outside of these spikes, the share of days with 3 or more streams still grew from 44% in 2024 to 56% in 2026.

### 2. Some releases lift his everyday streams, but not all of them

| Period | Start | End | Median streams/day | Length | Release near start | Total releases |
|---|---|---|---|---|---|---|
| 1 | Jan 1, 2024 | Oct 31, 2024 | 2 | 10 months | None | 4 |
| **2** | **Nov 1, 2024** | **Jan 25, 2025** | **7** | **2.8 months** | **VOTE!** | **9** |
| 3 | Jan 26, 2025 | May 8, 2025 | 2 | 3.4 months | None | 0 |
| **4** | **May 9, 2025** | **Jun 15, 2025** | **13** | **5 weeks** | **Wrongin', Time Flies** | **2** |
| 5 | Jun 16, 2025 | Jul 16, 2026 | 2 | 13 months | None | 6 |
| **6** | **Jul 17, 2026** | **Nov 1, 2026** | **8** | **3.6 months (ongoing)** | **(Don't You Say) Bye-Bye Baby** | **2** |

*Periods of steady streaming found by the change point model. Lifted periods are in bold. "Release near start" covers 2 weeks before or after a period begins.*

The change point model split the data into six periods. In three of them, his streams rose to 7 to 13 a day and stayed there for anywhere from 5 weeks to almost 4 months, and each of these started around a song release. However, 10 other releases came out during his baseline periods without changing his streams at all. This told me that releasing more music isn't enough on its own. What seems to matter is how each release reaches people.

To make sure the result wasn't just a product of my settings, I tested minimum period lengths of 2 weeks, 1 month, and 2 months, and the number of periods stayed about the same.

### 3. Each lift looked different in terms of who was listening

| Period | Median streams/day | Monthly listeners | Active share |
|---|---|---|---|
| 1 | 2 | 24 | 63% |
| **2** | **7** | **129** | **41%** |
| 3 | 2 | 31 | 71% |
| **4** | **13** | **69** | **88%** |
| 5 | 2 | 28 | 84% |
| **6** | **8** | **115** | **89%** |

*Median monthly listeners and the share who listened actively, by period. Lifted periods are in bold.*

VOTE!, a collaboration with about six different voices on the song, brought in his largest audience at 129 monthly listeners, but only 41% of them were listening actively. That lines up with his followers jumping from 49 to 68 on November 21, 2024, and then dropping by about half within a few weeks. His most recent lift brought in a similarly large audience of 115 monthly listeners, but 89% were active, and it has lasted the longest. One reach-focused lift faded quickly, while the other turned new listeners into returning ones.

### 4. One song carries the catalog

![All-time streams for the top 10 songs, with VOTE! highlighted](top-songs.png)

VOTE! accounts for about a quarter of all his all-time streams. This makes his catalog heavily dependent on one song, but it also shows what's possible when a release reaches beyond his usual audience.

---

## Recommendations

- **Treat each release like a campaign.** Since releasing more often didn't raise his streams, promoting each release on social media and at his weekly gigs is more likely to make a difference.
- **Use collaborations and playlists for reach.** VOTE! reached the most people, and it was recently added to the "This is Ruben Ramos" playlist on Spotify.
- **Follow up to keep new listeners.** When a song reaches new people, new music or posts soon after could help turn them into regular listeners instead of losing half, like after VOTE!.
- **Track what he tries.** Logging posts, gigs, and playlist adds with dates would make it possible to measure what actually works.

## What didn't work

I also tried a CausalImpact model to measure the lift from VOTE!'s release. The result only confirmed what the chart already made obvious, so I left it out and focused on the change point model, which answered a more useful question about whether his baseline actually changed.

## Limitations and next steps

This data only covers Spotify and Joseph's personal account, so it leaves out other platforms and the music he has released with other bands. Spotify for Artists also doesn't let you download listener locations, so I was never able to answer the original question about the town in Maryland. As next steps, I would add location data if it becomes available, track his promotions going forward, and compare future releases against these results.

## What I learned

This project taught me to be careful about what a model can and can't say. Several of my early ideas, like release days driving streams, didn't hold up in the regressions, but digging into why led me to the change point model and the active vs. passive comparison, which ended up being the most useful parts of the analysis.

---

## About this repository

| File | What it is |
|---|---|
| `README.md` | This case study |
| `spotify_analysis.Rmd` | The full analysis in R Markdown, from data cleaning to models and charts |
| `streams-over-time.png`, `top-songs.png` | Charts used in this case study |

### Running the code

The data comes from a private Spotify for Artists account, so it is not included here. To run the analysis with your own Spotify for Artists exports, place the two files in a `data/` folder next to the Rmd:

- `data/UPDATED_spotify_data.xlsx` (daily audience metrics)
- `data/Joseph Deeb-songs-all.csv` (song catalog)

The analysis uses these R packages: `tidyverse`, `readxl`, `readr`, `lubridate`, `zoo`, `broom`, `changepoint`, and `knitr`.

### Data dictionary

**Daily metrics** (one row per day, Jan 1, 2024 – Nov 1, 2026)

| Column | Meaning |
|---|---|
| `date` | The day the metrics were recorded |
| `listeners` | Unique listeners that day |
| `monthly_listeners` | Listeners who streamed in the past 28 days |
| `monthly_active_listeners` | Listeners who intentionally streamed in the past 28 days from active sources, like the artist profile, release pages, or their own library and playlists |
| `super_listeners` | Listeners who streamed 15 or more times in the past 28 days |
| `streams` | Plays of 30 seconds or more that day |
| `playlist_adds` | Times a song was added to a listener's playlist that day |
| `saves` | Times a song was saved that day |
| `followers` | Total followers recorded that day |

**Song catalog** (one row per song, 48 songs)

| Column | Meaning |
|---|---|
| `song` | Song title |
| `streams` | All-time streams since release |
| `release_date` | Release date on Spotify |
