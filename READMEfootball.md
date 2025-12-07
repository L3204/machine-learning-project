# Machine Learning Project on a football database
The data comes from Kaggle: https://www.kaggle.com/datasets/technika148/football-database?resource=download .

# Description of the data
It is a football dataset containing statistics and predictions on players and games of the top 5 Leagues in Europe, between 2014 and 2020. These 5 Leagues are the Premier League, La Liga, Ligue 1, Bundesliga and Serie A.
We can find 7 CSV files:
-appearances.csv: the main file, that we will be studying, it contains the statistics of each player that has participated in a game in the period 2014-2020.
-games.csv: all games played in one of the Top5 leagues over the specified time window
-leagues.csv: the Top 5 Leagues with their related ID
-players.csv: every player who has played in one of the Top5 leagues over the specified time window, along with their ID
-shots.csv: all shots taken
-teams.csv: all teams who played in one of the Top5 leagues
-teamstats.csv: game statistics by team in one of the Top5 leagues

# Project's objective
The goal of this project is: "How can we predict the statistics of a player, especially the number of goals they will score for their next game, given all of their previous games?"

# Project Overview
This project predicts Expected Goals (xGoals) for soccer players using machine learning techniques. The goal is to build a model that can accurately estimate how many goals a player should score based on their performance metrics, position, and game context.

# Key features
Target Variable: xGoals (Expected Goals)
Focus: Midfielders and Forwards only (excludes goalkeepers, defenders, substitutes)
Dataset: 6,370 player appearances from various leagues
Approach: Random Forest regression with feature importance analysis

# Dataset
I will focus on the "appearances.csv" file, which has a shape of 356513 features and 19 columns.

# Key columns
-gameID: unique game identifier
-playerID: unique player identifier
-goals: actual goals scored
-xGoals: expected goals (target)
-shots: number of shots taken
-assists: number of assists
-keyPasses: passes leading to shots
-xAssists: expected assists
-position: player position
-time: minutes played
-yellowCard: yellow cards received
-redCard: red cards received