---
title: Introduction To Data Science Portfolio
---

# Final Project Overview

For my final project, I analyzed card data from my favorite game, Magic: The Gathering. Specifically, I looked at monocolored and colorless legendary creatures. I obtained the data for this project from the [Scryfall API](https://scryfall.com/docs/api).

For some context about the game, cards in MTG can be any number of the game's 5 colors — White, Blue, Black, Red, and Green. These colors have abbreviations W, U, B, R, G, respectively. All creatures have a power and toughness value, where power is how much damage the unaltered creature deals, and toughness is how much damage it must be dealt in one turn to be destroyed. Keyword abilities are common abilities creatures have that are often referred to on cards by a nickname — the ability's keyword. For instance, Haste refers to a more detailed ability, but cards with that ability often just say Haste. Finally, without getting into too much detail, converted mana cost is how much of the game's "currency" is required to play that card.

The questions my analysis explored were:

[**Question 1:**](#q1) How are power and toughness of monocolored and colorless legendary creatures related to each other?

[**Question 2:**](#q2) Which common keywords show up most often in each color of monocolored and colorless legendary creatures?

[**Question 3:**](#q3) What is the relationship between converted mana cost and total stats, and does it differ by number of keywords?

Before analyzing the data, I applied some transformations, created new columns, and cleaned and organized my data. 

The default values for colors was a list of that card's colors, which I converted to a string to make it more analysis friendly. If a card had color list ["Color"] I replaced that value with the string "Color", and if the list was empty, I replaced it with "C" for colorless. Additionally, for each column with values I planned to analyze mathematically, I converted its entries to numeric values. I then removed all rows with values that couldn't be converted to numerics. I also converted the keywords column into a list, then made a new column, num_keywords, to store the length of that list. Using the power and toughness columns, I created a new column, total_stats, which contained the sum of the two columns. 

In terms of organization, I thought it would be helpful to have a dataframe for each unique color value. So I created a dictionary that stored each sub-frame. For instance, the value associated with key "W" is a dataframe composed of all rows of the main dataframe where color is white.

# Data Analysis

## Question 1: How are power and toughness of monocolored and colorless legendary creatures related to each other?
{: #q1 }

![Power versus Toughness](PvT_scatterplot.svg)

My initial approach to answering this question was to examine the above scatterplot of power versus toughness. However,  I quickly realized that due to the nature of my dataset, a simple scatterplot did a poor job of capturing the complexity of the data. Specifically, since power and toughness are both discrete variables over relatively small ranges, it is likely that multiple cards will have the exact same power and toughness values. This meant that what appears to be a single point in the scatterplot could be any number of points. 

In order to address this problem, I learned my first new technique for this project. I learned how to create a visualization called a bubble plot from the [Seaborn documentation](https://seaborn.pydata.org/generated/seaborn.scatterplot.html). A bubble plot is exactly like a scatterplot, but it scales the size and color of each visible point by how many total points have the same values. I also used seaborn to add a regresion line to the scatterplot.

![Bubble Plot](bubble_plot.svg).

Examining the bubble plot and regression line, I observed what appeared to be a fairly strong, linear, increasing association between power and toughness. To test this more rigorously, I learned and implemented my second new technique &mdash; simple linear regression using linregress from scipy.stats, which I learned from the [SciPy documentation](https://docs.SciPy.org/doc/scipy/reference/generated/scipy.stats.linregress.html).

```
Regression Equation: Toughness = 0.697*Power + 1.258
Slope p-value = 0.0
R^2 = 0.432
```

The linregress method fit a model of: Toughness = 0.697*Power + 1.258. In context, the slope coefficient means that for each one unit increase in power, we predict a 0.697 unit increase in toughness. Furthermore, in statistical terms, the very small p value for the slope provides significant evidence of a linear association between power and toughness of colorless and monocolored legendary creatures.

## Question 2: Which common keywords show up most often in each colors of legendary creatures?
{: #q2 }

Since there were far too many keyword abilities to examine all of them, I examined a subset of the most common, found [here](https://magic.wizards.com/en/keyword-glossary).

![Keyword counts](keyword_counts.svg)

## Question 3: What is the relationship between converted mana cost and total stats, and does the shape of the relationship differ by number of keywords?
{: #q3 }

![Lineplot1](cmc_vs_stats_by_kw_1plot.svg)

I initially decided to create a single figure with a lineplot of Converted Mana Cost vs Total Stats for each value of Number of Keywords. However, the plot is quite crowded, making it difficult to examine the individual trends. Before I continued, I wanted make sure that &mdash; momentarily treating number of keywords as categorical  &mdash; each level had enough instances to be properly analyzed.

![Histogram](kw_hist.svg)

Examing a histogram of Number of Keywords, I noticed very few cards had more than 3 keywords. This led to me to group all cards with 3 or more keywords into a 3+ keyword category when looking at the individual trends.

![Lineplot4](cmc_vs_stats_by_kw_4plots.svg)

Each individual line plot displays a generally increasing relationship between converted mana cost and total stats. However, the relationships for some keyword counts are strictly increasing, like for cards with 1 and 3+ keywords, while some relationships contain occasional decreases, like for cards with 0 and 2 keywords.


