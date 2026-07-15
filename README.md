# NBA Statistical Analysis

**Predicting Wins and Losses Using the Four Factors of Basketball Performance**

Final project for an undergraduate Statistical Learning class (Wake Forest, dated 2025-04-22).

## Question

Dean Oliver's "Four Factors," from *Basketball on Paper*, are shooting (eFG%), turnovers (TOV%), offensive rebounding (OREB%), and free throws (FTARate). Can a team's performance on those four factors, and its opponent's, predict whether the team wins a given game, and which factor matters most?

## Data

NBA Advanced Box Score (Four Factors) dataset from Kaggle, regular-season games 2017 to 2022: 10,871 rows, 10,780 after dropping one incomplete row. Eight features (team and opponent eFG%, TOV%, OREB%, FTARate) plus a binary win/loss label.

The raw CSV (`2017-22_complete.csv`) isn't included here; source it from Kaggle if you want to rerun the analysis.

## Method

Three classification models compared: logistic regression, K-nearest neighbors, and random forest.

## Results

Logistic regression won at 94.1% accuracy, followed by KNN at 92.5% and random forest at 91.4%. Shooting efficiency, both a team's own eFG% and its opponent's, was consistently the most influential variable across all three models. That result directly aligns with the Four Factors framework: shooting efficiency and ball control edge out rebounding and free throws as the strongest predictors of NBA outcomes.

## Contents

- `nba-four-factors-statistical-learning.Rmd` — full analysis: data prep, EDA, model fitting, and evaluation.

## Author

Jack Huffard
