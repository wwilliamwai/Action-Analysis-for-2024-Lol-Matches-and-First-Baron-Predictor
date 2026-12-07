# Action Analysis for 2024 LoL Matches and First Baron Predictor
Project for DSC80: Practice and Application of Data Science at UCSD.

Author: William Wong

## Introduction

### General Introduction 

Released in 2009, League of Legends is a highly popular online video game in the MOBA genre, amassing up to eight million concurrent players at its peak. Along with its global success, comes a competitive esports circuit featuring teams and matches around the world. The data set we'll be analyzing is from Oracle's Elixir. The CSV contains information of competitive matches through all of 2024 including T1 and T2 regions, and international tournaments.

Looking at the information in the data set, the central question we want to ask is: Looking at tier-one professional leagues, which league has the most "action-packed" games? This is an interesting question to see which regions play more aggressive or which teams play more passive, and would influence viewership for what to watch. To find the answer of this question, we will explore the data set and look for variables related to "action". Afterwards, we can create graphs and perform hypotheses tests relating to the "action variables" to see if it is statistically significant. 

Action is an important variable for LoL, and with kills, damage, and objectives taken, teams are able to gain control over the map and get an advantage. One of the most important objectives is the Baron Nashor. This project also includes a model to predict whether a team will get the first Baron Nashor at the 20 minute stage of the game.

### Information about the Dataset

The dataset of The Oracle's Elixir dataset contains 122448 rows on lol_matches. Every 12 rows represent information about one LoL match. Since LoL is a game of five players on two sides, Blue vs. Red, the first 10 rows represent gameplay statistics on an individual player on the Blue side, and then the Red side. The last 2 rows represent team and gameplay statistics for the Blue and Red Side. For this project, we'll be focusing on the team statistics.

For a brief introduction on the columns we'll look at:
- `datacompleteness`: represents how complete the data for that match is (whether it contains info for all rows)
- `league`: represents which league the match was played in
- `side`: represents whether the row is on the Blue or Red side
- `position`: represents which lane (`top`, `jng`, `mid`, `bot`, `sup`) or whether it's a `team` statistic
- `ban1` to `ban5`: holds values for which champions were banned by one side for the LoL match
- `gameLength`: is how long the game lasted
- `result`: for a value of `0` represents a loss, while `1` represents a win
- `firstblood`: represents whether the team got the `firstblood` with a value of `0` or `1`
- `ckpm`: is the combined kills per minute for the entire match
- `firstdragon`: represents whether the team got the first dragon objective with a value of `0` or `1`
- `firstherald`: represents which team got the first herald with a value of `0` or `1`
- `void_grubs`: indicates how many of the void_grub objectives did the team get
- `firstbaron`: represents whether the team got the first baron objective with a value of `0` or `1`
- `firsttower`: represents whether the team got the first tower with a value of `0` or `1`
- `firstmidtower`: represents whether the team go the first mid tower with a value of `0` or `1`
- `dpm`: is the damage per minute of that team's side
- `golddiffat20`: is the gold difference between the team's side compared to the other side at 20 minutes
- `xpdiffat20`: is the xp difference between the team's side compared to the other side at 20 minutes

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning and Interesting Aggregates

To only keep `team` statistics, we first query to only keep the row's with a `position` equal to `team`. Afterwards, we do a second query to only keep rows from the 8 major regions we'll look at `['LCK', 'LPL', 'LEC', 'LCS', 'PCS', 'VCS', 'CBLOL', 'LLA']`. 

There are missing values for certain columns for those that have a `datacompleteness` of `partial`. Certain leagues such as the `LPL` are more likely to have missing values, but the variables for "action" that we want to analyze are not missing, so those matches are still viable to analyze. 

Looking at the dataset, `ckpm` (combined kills per minute) for the match, and `dpm` seem like viable measurements of "action". However, the issue with `dpm` is that we want the action for the whole match, not just for one side. To do this, we combine the `dpm` for both the Red and Blue side rows into one variable titled `cdpm`, and we only keep the Blue side row since it will now contain the `cdpm` and `ckpm` for both sides. I also created a new variable `ckpm_cdpm` which is the `ckpm` * `cdpm`, which will be useful for later. All of this is contained in one DataFrame titled `t1_regions`.

Lastly, to look at individual `league` statistics, we grouped by each `league` and found the mean for each important variable, into a new DataFrame titled `leagues`.

Both the DataFrame `t1_regions` containing the information for every match in a tier 1 region. and the new DataFrame `leagues` are used for our data analysis

Here are the first 5 rows of the `t1_regions` DataFrame and the `leagues` DataFrame.

**`t1_regions`**

| datacompleteness   | league   | side   | position   |   ckpm |    cdpm |   ckpm_cdpm |   gamelength | ban1   | ban2     | ban3    | ban4    | ban5     |   result |   firstblood |   golddiffat20 |   xpdiffat20 |   firstdragon |   firstherald |   void_grubs |   firstbaron |   firsttower |   firstmidtower |
|:-------------------|:---------|:-------|:-----------|-------:|--------:|------------:|-------------:|:-------|:---------|:--------|:--------|:---------|---------:|-------------:|---------------:|-------------:|--------------:|--------------:|-------------:|-------------:|-------------:|----------------:|
| complete           | LEC      | Blue   | team       | 0.8233 | 3483.6  |     2868.05 |         1749 | Draven | Bel'Veth | LeBlanc | Jax     | Poppy    |        0 |            1 |           2416 |         -152 |             0 |             0 |            6 |            0 |            1 |               1 |
| complete           | LEC      | Blue   | team       | 0.5769 | 3663.87 |     2113.68 |         2080 | Jax    | Nocturne | Kalista | Jayce   | Renekton |        0 |            0 |           -786 |         -444 |             1 |             0 |            5 |            0 |            1 |               0 |
| complete           | LEC      | Blue   | team       | 0.7342 | 5096.3  |     3741.71 |         2370 | Varus  | Poppy    | Ashe    | Vi      | Aatrox   |        0 |            0 |            179 |          667 |             1 |             0 |            3 |            1 |            1 |               1 |
| complete           | LEC      | Blue   | team       | 1.2831 | 5616.11 |     7206.03 |         1964 | Ashe   | Lucian   | Poppy   | K'Sante | Renekton |        0 |            0 |            698 |         1840 |             0 |             0 |            6 |            0 |            1 |               1 |
| complete           | LEC      | Blue   | team       | 0.6518 | 3096.39 |     2018.23 |         1657 | Neeko  | Tristana | Milio   | Poppy   | Jax      |        1 |            1 |           9757 |         5118 |             1 |             1 |            3 |            1 |            1 |               1 |

**`leagues`**

|     dpm |   team kpm |     ckpm |   damagetakenperminute |    cdpm |   gamelength |   ckpm_cdpm |
|--------:|-----------:|---------:|-----------------------:|--------:|-------------:|------------:|
| 2427.41 |   0.438222 | 0.844419 |                3335.73 | 4815.88 |      1989.99 |     4209.52 |
| 2364.63 |   0.393395 | 0.775295 |                3316.96 | 4720.44 |      1936.93 |     3768.58 |
| 2458.59 |   0.413092 | 0.823151 |                3428.94 | 4932.79 |      1939.66 |     4184.02 |
| 2400.86 |   0.443273 | 0.853203 |                3264.5  | 4733.74 |      1945.05 |     4177.02 |
| 2498.43 |   0.476421 | 0.963831 |                3458.66 | 5020.91 |      1871.81 |     5004.07 |


### Univariate Analysis

Here is a distribution of the Combined Kills Per Minute for Red and Blue Side teams in T1 League Matches. Here we see that the distribution is shaped similarly to a normal curve with a few values skewed right.

<iframe
  src="assets/ckpm_hist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Here is a distribution of the Combined Damage Per Minute for Red and Blue Side in T1 League Matches. Here we see the distribution is also shaped similarly to a normal curve.

<iframe
  src="assets/cdpm_hist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

### Bivariate Analysis

Since combined kills per minute (ckpm) and combined damage per minute (cdpm) in a match are both "action" variables, we want to see whether there is a discernible relationship between these two variables.

<iframe
  src="assets/ckpm_cdpm_scatter.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

