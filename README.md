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

**`leagues`**. The `leagues` DataFrame shows that the PCS has some of the highest average action, with its highest `ckpm`, `cdpm`, and `ckpm_cdpm` values. Meanwhile, the LCK has some of the lowest action with the lowest `ckpm`, `cdpm`, and `ckpm_cdpm`.

| league   |     dpm |   team kpm |     ckpm |   damagetakenperminute |    cdpm |   gamelength |   ckpm_cdpm |
|:---------|--------:|-----------:|---------:|-----------------------:|--------:|-------------:|------------:|
| CBLOL    | 2427.41 |   0.438222 | 0.844419 |                3335.73 | 4815.88 |      1989.99 |     4209.52 |
| LCK      | 2364.63 |   0.393395 | 0.775295 |                3316.96 | 4720.44 |      1936.93 |     3768.58 |
| LCS      | 2458.59 |   0.413092 | 0.823151 |                3428.94 | 4932.79 |      1939.66 |     4184.02 |
| LEC      | 2400.86 |   0.443273 | 0.853203 |                3264.5  | 4733.74 |      1945.05 |     4177.02 |
| LLA      | 2498.43 |   0.476421 | 0.963831 |                3458.66 | 5020.91 |      1871.81 |     5004.07 |
| LPL      | 2433.08 |   0.414323 | 0.810701 |                3332.61 | 4829.49 |      1949.37 |     4044.22 |
| PCS      | 2635.99 |   0.486638 | 0.944907 |                3575.75 | 5248.13 |      1822.98 |     5116.46 |
| VCS      | 2550.88 |   0.467464 | 0.944074 |                3559.06 | 5119.32 |      1946.37 |     4958.32 |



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

From this scatter plot, you can see that `ckpm` and `cdpm` have a weak positive linear relationship. As the combined kills per minute increases, the combined damage per minute increases.  

| league   |   year | split   |   playoffs |    cdpm |   ckpm |
|:---------|-------:|:--------|-----------:|--------:|-------:|
| PCS      |   2024 | Summer  |          1 | 9484.59 | 2.0306 |
| VCS      |   2024 | Summer  |          0 | 8522.31 | 1.5318 |
| CBLOL    |   2024 | Split 2 |          0 | 8441.57 | 1.3252 |
| LEC      |   2024 | Spring  |          1 | 8179    | 1.4129 |
| VCS      |   2024 | Summer  |          0 | 8162.58 | 1.2572 |

| league   |   year | split   |   playoffs |    cdpm |   ckpm |
|:---------|-------:|:--------|-----------:|--------:|-------:|
| PCS      |   2024 | Spring  |          1 | 7240.41 | 2.4782 |
| PCS      |   2024 | Summer  |          1 | 9484.59 | 2.0306 |
| LPL      |   2024 | Summer  |          1 | 6540.97 | 1.9883 |
| LLA      |   2024 | Opening |          0 | 6606.62 | 1.8716 |
| LLA      |   2024 | Opening |          0 | 7229.13 | 1.8646 |

If you sort by `cdpm` and `ckpm` individually you can see that the most extreme datapoints are from the PCS. 

<iframe
  src="assets/ckpm_cdpm_bar.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

This is a bar chart showing the average `ckpm_cdpm` for every T1 region, sorted in ascending order. You can see that the "minor" regions PCS, LLA, VCS and to some extent CBLOL have more action than the remaining "major" regions for LCK, LPL, LEC, and LCS.

## Assessment of Missingness

### NMAR Analysis

In this case, the columns that are NMAR (Not Missing At Random) are the `ban1`, `ban2`, `ban3`, `ban4`, and `ban5` columns. The missingness of these columns wouldn't have trends of missingess related to other columns. The reason for missing values here would be by a player misinput or mistake, that the player themselves did not select a ban at that slot. This means that the missing value is judged by the column itself. 

### Other Missing Values

For rows that have a value of "partial" for its `datacompleteness`, it would have missing values for `doublekills`, `triplekills`, `firstblood`, `firstdragon`, etc. Only `leagues` like the DCup, LDL, LPL, MSI, and lastly the WLDs, have `datacompletness` rows with a value of partial. No other `leagues` have that. In that case those values are perhaps MAR (Missing At Random), dependent on which `league` the match took place in.

Furthermore, some columns such as `firstdragon` (all the dragon stats), `firstherald`, `void_grubs` would also all be missing values if the `position` of the row is a lane such as: top, jng, mid, bot, sup, and not team. The reason is that those columns are team stats and would not be player specific. In that case, those columns would be missing by design dependent on the `position` value of its row.

### Missingness Dependency

#### Missing Dependency on the League Column

For a column like `firstblood` it can be considered MAR with its dependency on the `league` column. The missingness of the `firstblood` column is dependent on `league`. For evidence, here are a few visualizations.

| firstblood_missing   |          AL |         AmCh |       CBLOL |      CBLOLA |          CDF |           CT |        DCup |         EBL |        EBLPA |          EM |         EPL |       ESLOL |          EWC |         GLL |        GLLPA |          HC |          HM |           HW |          IC |        IGNIS |    KeSPA Cup |         LAS |         LCK |        LCKC |         LCO |         LCS |       LDL |         LEC |         LFL |        LFL2 |         LIT |         LJL |         LLA |      LPL |       LPLOL |        LRN |         LRS |      LVP SL |        MSI |        NACL |        NEXO |         NLC |   NLC Aurora Open |         PCL |         PCS |        PRM |        PRMP |         TCL |       TSC |          UL |          USP |         VCS |       WLDs |
|:---------------------|------------:|-------------:|------------:|------------:|-------------:|-------------:|------------:|------------:|-------------:|------------:|------------:|------------:|-------------:|------------:|-------------:|------------:|------------:|-------------:|------------:|-------------:|-------------:|------------:|------------:|------------:|------------:|------------:|----------:|------------:|------------:|------------:|------------:|------------:|------------:|---------:|------------:|-----------:|------------:|------------:|-----------:|------------:|------------:|------------:|------------------:|------------:|------------:|-----------:|------------:|------------:|----------:|------------:|-------------:|------------:|-----------:|
| False                |   0.0168052 |   0.00386961 |   0.0290774 |   0.0305147 |   0.00762866 |   0.00431185 | 0.000331681 |   0.0156996 |   0.00276401 |   0.0441136 |   0.0166946 |   0.0321731 |   0.00210065 |   0.0169157 |   0.00420129 |   0.0127144 |   0.0171369 |   0.00928707 |   0.0075181 |   0.00608082 |   0.00541746 |   0.0319519 |   0.0532901 |   0.0564963 |   0.0170263 |   0.0212276 | 0.0104111 |   0.0325047 |   0.0262028 |   0.0193481 |   0.0164735 |   0.0163629 |   0.0235494 | 0.013212 |   0.0170263 |   0.010061 |   0.0112772 |   0.0267556 | 0.00143728 |   0.0539535 |   0.0176897 |   0.0229966 |        0.00851315 |   0.0377011 |   0.0328364 |   0.026645 |   0.0148151 |   0.0200114 |   0.01183 |   0.0175791 |   0.00420129 |   0.0278612 | 0.0133962  |
| True                 | nan         | nan          | nan         | nan         | nan          | nan          | 0.0129403   | nan         | nan          | nan         | nan         | nan         | nan          | nan         | nan          | nan         | nan         | nan          | nan         | nan          | nan          | nan         | nan         | nan         | nan         | nan         | 0.406183  | nan         | nan         | nan         | nan         | nan         | nan         | 0.515457 | nan         | nan        | nan         | nan         | 0.0560748  | nan         | nan         | nan         |      nan          | nan         | nan         | nan        | nan         | nan         | nan       | nan         | nan          | nan         | 0.00934579 |

If you scroll through, you notice that only the `league` DCup, LDL, LPL, MSI, and WLDs have missing values for `firstblood`, whereas no other region has that missingness. This isn't random but is just the way data was collected from that league. 

You can also run a permutation test and see just how extreme this difference is. Say we have a

**Null Hypothesis**: The distribution of `league` when the `firstblood` column is missing is the same as the distribution of `league` when the `firstblood` column is not missing.

**Alternative Hypothesis**: The distribution of `league` when the `firstblood` column is missing is not the same as the distribution of `league` when the `firstblood` column is not missing.

**Test Statistic**: TVD of proportion of missing and non missing `firstblood` values for each `league`

<iframe
  src="assets/tvd_league_fb.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Here we ran a permutation test, randomly shuffling the `league` column and solving for the TVD for the distribution of leagues for missing and non missing `firstblood` values. You can see that our observed TVD for our data set was already so extreme, that it was so far to the right from anything simulated. Since we have a p-value of 0.0, since 0 of our simulated values were as extreme as our observed, we reject the null hypothesis with a significance level of 0.05 that the distribution of `league` when the `firstblood` column is missing is the same as when it is not missing.

#### No Missing Dependency on the Result Column

To see the difference, you can see that the `firstblood` column is **not dependent** on the `result` column.

| firstblood_missing   |        0 |        1 |
|:---------------------|---------:|---------:|
| False                | 0.500055 | 0.499945 |
| True                 | 0.5      | 0.5      |

For the distribution of missingness of `firstblood` for wins (1) and losses (0), you see that it's exactly 0.5 for both wins and losses. This shows that the `result` column doesn't have an effect on the missingness of `firstblood`

We can also run a permutation test and see how it would look.

**Null Hypothesis**: The distribution of `result` when the `firstblood` column is missing is the same as the distribution of `result` when the `firstblood` column is not missing.

**Alternative Hypothesis**: The distribution of `result` when the `firstblood` column is missing is not the same as the distribution of `result` when the `firstblood` column is not missing.

**Test Statistic**: TVD of proportion of missing and non missing `firstblood` values for each win or loss (result)

<iframe
  src="assets/tvd_result_fb.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

With a significance level of 0.05, we see that our observed TVD value for missing `firstblood` values is not significantly different than what is expected if the `results` column was completely shuffled as the empirical proportion of simulated TVDS as extreme as our observed TVD was 0.994 (almost every one). This shows that it is normal for results to have a 0.5 0.5 split for missing and non-missing firstblood values.

## Hypothesis Testing 


