# SportsCardsPriceAnalysis

## Introduction
We wanted to discover if player stats are indicative of card prices and if that would help us predict future price changes. In order to test this I gathered historical card price data and player performance data. We also calculated a few economic metrics and tested predictive models using different combinations of data to test the predictive power of player stats to different baselines. We also looked at major events to see if specific events would also have high predcitive power for card prices.

## Imports

## Data Collection
- Sports Cards Pro: Historical Card Prices
- nba_api: Player Stats
- Google: Major Events

## Analyzing Historical Card Price Trends
We compared selected cards in a set to the median prices of PSA 10 graded cards in the same set to see if we could find any patterns in price fluctuations. We noticed that card prices seem to have peaked around 2020, and sharply declined in the folowing years as they came back down to a steady price. Because of this, we set our viewing window for analysis to be from October 2022-current day.

## Grabbing Player Performance Metrics
To grab player statistics, we used the nba_api and grabbed certain metrics from chosen players between our timeframe. The stats we collected and stored in a dataframe included game date, matchup, rebounds, asists, points, position, the season, and player name. We then grouped the player stats by months and took the averages of their counting stats from each game in a month and stored them.

## Comparing Card Prices to Player Performance
To compare card prices and player performance, we merged the player metrics by month with the change in card price by month. We then used this to find the change of the stats and the price of cards between months to see if they are indicative of eachother. We found that changes in minutes and rebounds tended to have the highest positive correlation in regards to card prices for our chosen players while blocks and steals tended to have the largest negative correlation. Then we looked to see if player position has an influence on price change based on statistics and found that guard's, forward's, and center's change in minutes all have positive correlation changes in price. We noted that forwards tended to have positive correlations with a majority of the stats and their prices.

## Economic Momentum and Mean Reversion
To test if these stats had real predictive power, we compared their ability to predict future card prices with common economic metrics such as momentum and mean reversion to use as baselines.

## Creating Models

## Evaluating Models

## Conclusions and Discussion