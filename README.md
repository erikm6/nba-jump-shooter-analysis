# NBA Jump Shooter Analysis

This project explores what makes a player one of the top **5 %** jump shooters in the NBA.  We use real per‑game statistics from the last ten seasons (2014–15 through 2023–24) gathered from **Basketball Reference**【619631776127496†screenshot】.  A player is considered a *jump shooter* based on their three‑point shooting; players must have attempted at least **100 three‑point shots** in a season to be included.

## Files

| File | Description |
| --- | --- |
| `nba_jump_shooters.csv` | Combined dataset of players from the last ten seasons with age, team, games played, three‑point percentage (`3P%`), field‑goal percentage (`FG%`), points per game and a `JumpMetric` equal to `3P%`.  The file also contains a `Top5Flag` column indicating whether a player’s three‑point percentage is in the top five percent across all seasons. |
| `jump_shooter_analysis.ipynb` | Jupyter notebook that downloads per‑game stats from Basketball Reference, cleans the data, computes the 95th percentile threshold for `3P%`, and uses **SQL** within Python to examine top shooters.  It ends with a short summary of findings. |
| `nba_jump_shooter_analysis.xlsx` | Excel workbook containing two sheets: a **Data** sheet with the full dataset and a **Summary** sheet showing average age, three‑point attempts, shooting percentages and points for the top 5 % group versus the remainder.  This workbook can be further explored with pivot tables. |
| `README.md` | This file explaining the project. |

## Methodology

1. **Data collection.**  For each season between 2014–15 and 2023–24, we scrape the NBA per‑game statistics page from Basketball Reference【619631776127496†screenshot】.  Each page lists player per‑game stats such as games played (`G`), field‑goal attempts and makes, three‑point percentage (`3P%`), and other shooting metrics.
2. **Cleaning.**  Players who played for multiple teams in a single season are represented by individual team rows and a `TOT` (total) row.  We retain the `TOT` row for such players to avoid double‑counting and drop the individual team entries.
3. **Filtering.**  We calculate total three‑point attempts (`3PA` × `G`).  To focus on meaningful jump shooters, we include only players with at least **100 three‑point attempts** in a season.
4. **Defining the jump‑shot metric.**  For each player we use their three‑point percentage (`3P%`) as the jump‑shot metric (`JumpMetric`).  The dataset also retains field‑goal percentage, points per game and age for context.
5. **Top 5 % identification.**  Across all seasons, we compute the 95th percentile of `JumpMetric`.  Players with `JumpMetric` greater than or equal to this threshold (~0.42, or 42 % three‑point accuracy) are flagged as **Top5Flag = 1**.
6. **Analysis.**  The notebook calculates summary statistics for top shooters vs. everyone else using both pandas and SQL.  The accompanying Excel workbook reproduces this summary and can be used for further analysis.

## Findings

- The 95th percentile threshold for three‑point percentage over the last decade is about **42 %**.  Players meeting or exceeding this threshold are considered elite jump shooters.
- On average, top jump shooters are **slightly older** (~27.6 years) than the rest of the sample (~26.5 years) and attempt **more three‑pointers** per game (≈4.7 vs. 4.0).  This suggests that accuracy combined with volume and experience contributes to elite jump shooting.
- Top shooters also have a **higher overall field‑goal percentage** (~47 % vs. 44 %), indicating efficiency across shot types.

## Using the data in Tableau

You can import `nba_jump_shooters.csv` or the Excel workbook into Tableau.  Here are a couple of visualization ideas:

- **Scatter plot:** Plot three‑point percentage (`3P%`) on the vertical axis and three‑point attempts per game (`3PA`) on the horizontal axis.  Color the points by the `Top5Flag` to highlight elite shooters and size them by points per game (`PTS`).
- **Bar chart or pivot table:** Compare average age, three‑point attempts, field‑goal percentage and points for the top shooters versus the rest.

These visualizations can help illustrate the differences between elite jump shooters and typical players, and can be expanded with additional fields (such as position or team) to explore other dimensions of shooting performance.
