# Player Impact on Team Results, NBA 2025-26

**Core idea:** estimate each player's impact on his team's point margin, adjusting for teammates, opponents and home court.

Raw plus-minus credits players for their teammates' success. This project uses ridge regression on game-level data from the 2025-26 NBA regular season to estimate each player's impact on his team's point margin per 48 minutes.

![Model vs raw plus-minus](figures/model_vs_plus_minus.png)

## Key findings

- The model predicts games it has not seen better than simpler alternatives: out-of-sample R² of **0.29**, versus 0.006 for a home-court-only model and a negative R² for plain regression.
- Its estimates correlate **0.59** with raw plus-minus: related, but clearly different, because the model adjusts for teammates and opponents.
- Individual estimates are **noisy**: fitted separately on each half of the season, they correlate only 0.28. They should be read as indications, not as a precise ranking.

## Data

Both data files were downloaded between 10 and 12 November 2026.

| File | Content | Source | In this repository |
|---|---|---|---|
| `2025-26-team-game-results.csv` | One row per team per game (2,460 rows): scores, point differential, home/away | [BoxScore Lab](https://boxscorelab.com/downloads/), licensed CC BY 4.0 | Yes, in `data/` |
| `nba_dailyleaders_full.csv` | One row per player per game (28,716 rows): minutes, box-score stats, plus-minus | [NBA - PLAYER STATS - SEASON 25/26](https://www.kaggle.com/datasets/eduardopalmieri/nba-player-stats-season-2526) by eduardopalmieri on Kaggle | No, download it yourself |

**Team data.** BoxScore Lab states that its statistics come from NBA Stats and that it is not affiliated with the NBA.

**Player data.** The original source of the statistics could not be confirmed and the license terms on the Kaggle page could not be verified. For that reason the file is not redistributed here. **To run the notebook, download it from Kaggle and place `nba_dailyleaders_full.csv` in the `data/` folder.**

The player file also contains playoff games. The notebook keeps regular-season games only.

## Method

1. **Clean the data** and keep regular-season games only (see Data cleaning below).
2. **Minutes share:** each player's minutes divided by his team's total minutes in that game. This keeps overtime games comparable, because every team-game sums to 1.
3. **Target:** point margin per 48 minutes, `margin x 240 / team minutes`.
4. **Model table:** one row per team per game (2,460 rows) and one column per player (582), plus a home-court column. A team's own players hold their minutes share as positive values and the opponent's players as negative values. Home court is +1 for home games, -1 for away games and 0 for neutral-site games.
5. **Model:** a player's contribution to the margin is `effect x minutes / 48`. The predicted margin of a team in a game is therefore:

   `sum over own players (effect x minutes / 48) - sum over opposing players (effect x minutes / 48) + home court`

   The effects are the unknowns the model has to find.
6. **Ridge regression:** the model minimizes the squared prediction error plus a penalty on the size of the effects. The penalty keeps estimates stable for teammates who rarely play apart.
7. **Choosing the penalty:** 5-fold cross-validation over a grid of penalty values. Both rows of every game (one per team) are kept in the same fold to avoid leakage. The chosen penalty is about 0.59.
8. **Reading the results:** coefficients are divided by 5 (five players are on the court), giving each player's **impact per 48 minutes** relative to an average player. Multiplying by minutes played and dividing by 48 gives points added over the season, and dividing by about 30 gives a rough estimate of wins added.

## Data cleaning

- Dropped empty `Unnamed` columns from the player file and converted dates and `"40:59"`-style minutes to real dates and decimal minutes.
- Team abbreviations differed between the two files (BRK/BKN, CHO/CHA, PHO/PHX). Mapped them to one convention and verified that both files contain the same 30 teams.
- The player file continues into the playoffs. Kept games only for the regular season.
- NYK and SAS appeared with 83 games because the player file includes the NBA Cup final, which does not count toward the regular season. Removed it, so every team has exactly 82 games.
- Found 5 neutral-site games where the source marks both teams as away. Set their home-court value to 0.
- **Validation checks** (in the notebook): team minutes add up to 240 plus whole overtimes, player points add up to the official team points in all 2,460 team-games, and each team's player plus-minus adds up to 5 times its final margin (checked on the 2,452 games with complete plus-minus data).

## Results

**How to read the numbers:** A player's impact per 48 minutes is measured in points of team margin, relative to an average player. An impact of +4 means that replacing an average player with him for a full game of 48 minutes is associated with a team margin about 4 points better. It is not a percentage.

**Home court:** The model estimates a home-court effect of about +1.6 points per team, so roughly 3.2 points between a home and an away team.

**Out-of-sample fit** (cross-validated R², with both rows of each game kept together):

| Model | R² |
|---|---|
| Home court only | 0.006 |
| Plain linear regression (no penalty) | -1.61 |
| **Ridge regression (tuned)** | **0.29** |

The plain regression overfits badly, which is why the penalty is needed. A first version used leave-one-out cross-validation, which looked better (R² of about 0.45) but was misleading because each game appears twice in the table (once per team) as mirror images, so the held-out row's twin leaked into training. Keeping both rows of a game in the same fold fixed this.

**Versus raw plus-minus:** Among players with at least 500 minutes (378 players), the model's estimates correlate 0.59 with raw plus-minus per 48 minutes. The model tends to raise players on losing teams and lower players who benefit from strong teammates, which is the effect the adjustment is meant to produce. Estimates range from about -10 to +8 points per 48 minutes.

![Highest and lowest estimated impact](figures/top_bottom_players.png)

**Stability:** Fitting the first and second half of the season separately, players' estimates correlate at only **0.28** (322 players with at least 250 minutes in both halves), compared with 0.53 for raw plus-minus. Raw plus-minus is more stable partly because it includes team strength, which stays constant, but team strength is also exactly what the model tries to remove.

![Stability across the season](figures/stability.png)

The full table of player estimates is in `output/player_impact_2025-26.csv`.

## Limitations

- **Individual estimates are noisy.** They contain real signal (positive out-of-sample R²) but should not be read as a precise ranking of players.
- **Game-level, not stint-level data.** The model knows how many minutes each player played, not who was on the court at the same time, so teammates who always play together are hard to separate.
- **One season only**, and players are identified by name (the files have no player IDs). Players traded during the season keep a single column, so the model assumes the same impact on each team.
- Impact is measured **within the player's role and system**, not as an abstract skill rating, and it merges offense and defense into one number.
- The target is point margin per 48 minutes, not per 100 possessions, so pace is only partly controlled.
- The conversion to wins (about 30 points per win) is a rough rule of thumb.

## Possible next steps

- Stint or play-by-play data to know who shares the court, and margin per 100 possessions.
- Several seasons together, or priors from box-score statistics, to reduce noise.
- Separate offensive and defensive models, and a lasso variant.
- Comparison with public RAPM tables and with 2025-26 MVP voting.

## How to run

1. Download or clone this repository.
2. Download the player file from [Kaggle](https://www.kaggle.com/datasets/eduardopalmieri/nba-player-stats-season-2526) and place `nba_dailyleaders_full.csv` in the `data/` folder (the team file is already there).
3. Install the libraries: `pip install -r requirements.txt`
4. Open `notebook.ipynb` from the project folder (Jupyter, VS Code or similar) and run the cells from top to bottom.

To run it in Google Colab, upload the project folder to Google Drive as `MyDrive/nba_project`. The first cell mounts Drive and moves into that folder.

## Repository structure

```
nba-player-impact/
├── README.md
├── requirements.txt
├── notebook.ipynb
├── data/        team file (player file to be added by the user)
├── figures/     charts used in this README
└── output/      table of player estimates
```

## References

- Rosenbaum, D. (2004). *Measuring how NBA players help their teams win* (adjusted plus-minus).
- Sill, J. (2010). *Improved NBA adjusted +/- using regularization and out-of-sample testing.* MIT Sloan Sports Analytics Conference.

## About

Kontogiorgi Athina · [LinkedIn](https://www.linkedin.com/in/athina-kontogiorgi/) · [GitHub](https://github.com/athenakontogiorge)

The code is released under the MIT license (see `LICENSE`). The data files have their own terms, described in the Data section.
