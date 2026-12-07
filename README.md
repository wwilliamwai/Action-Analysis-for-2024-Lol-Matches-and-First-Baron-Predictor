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

### Data Cleaning

To only keep `team` statistics, we first query to only keep the row's with a `position` equal to `team`. Afterwards, we do a second query to only keep rows from the 8 major regions we'll look at `['LCK', 'LPL', 'LEC', 'LCS', 'PCS', 'VCS', 'CBLOL', 'LLA']`. 

There are missing values for certain columns for those that have a `datacompleteness` of `partial`. Certain leagues such as the `LPL` are more likely to have missing values, but the variables for "action" that we want to analyze are not missing, so those matches are still viable to analyze. 

Looking at the dataset, `ckpm` (combined kills per minute) for the match, and `dpm` seem like viable measurements of "action". However, the issue with `dpm` is that we want the action for the whole match, not just for one side. To do this, we combine the `dpm` for both the Red and Blue side rows into one variable titled `cdpm`, and we only keep the Blue side row since it will now contain the `cdpm` and `ckpm` for both sides. I also created a new variable `ckpm_cdpm` which is the `ckpm` * `cdpm`, which will be useful for later. All of this is contained in one DataFrame titled `t1_regions`.

Lastly, to look at individual `league` statistics, we grouped by each `league` and found the mean for each important variable, into a new DataFrame titled `leagues`.

Both the DataFrame `t1_regions` containing the information for every match in a tier 1 region. and the new DataFrame `leagues` are used for our data analysis

### Univariate Analysis





