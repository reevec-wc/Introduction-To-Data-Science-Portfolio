---
title: Introduction To Data Science Portfolio
---

# Final Project Overview

For my final project, I analyzed card data from my favorite game, Magic: The Gathering. Specifically, I looked at monocolored and colorless legendary creatures. I obtained the data for this project from the [Scryfall API](https://scryfall.com/docs/api).

For some context about the game, cards in MTG can be any number of the game's 5 colors — White, Blue, Black, Red, and Green. These colors have abbreviations W, U, B, R, G, respectively. All creatures have a power and toughness value, where power is how much damage the unaltered creature deals, and toughness is how much damage it must be dealt in one turn to be destroyed. Keyword abilities are common abilities creatures have that are often referred to on cards by a nickname — the ability's keyword. For instance, Haste refers to a certain ability, but cards with that ability often just say haste. Finally, without getting into too much detail, converted mana cost is how much of the game's "currency" is required to play that card.

The questions my analysis explored were:

**Question 1:** How are power and toughness of monocolored and colorless legendary creatures related to each other?

**Question 2:** Which common keywords show up most often in each color of monocolored and colorless legendary creatures?

**Question 3:** What is the relationship between converted mana cost and total stats, and does it differ by number of keywords?

Before analyzing the data, I applied some transformations, created new columns, and cleaned and organized my data. 

The default values for colors was a list of that card's colors, which I converted to a string to make it more analysis friendly. If a card had color list ["Color"] I replaced that value with the string "Color", and if the list was empty, I replaced it with "C" for colorless. Additionally, for each column with values I planned to analyze mathematically, I converted its entries to numeric values. I then removed all rows with values that couldn't be converted to numerics. I also converted the keywords column into a list, then made a new column, num_keywords, to store the length of that list. Using the power and toughness columns, I created a new column, total_stats, which contained the sum of the two columns. 

In terms of organization, I thought it would be helpful to have a dataframe for each unique color value. So I created a dictionary that stored each sub-frame. For instance, the value associated with key "W" is a dataframe composed of all rows of the main dataframe where color is white.

# Data Analysis

## Question 1: How are power and toughness of monocolored and colorless legendary creatures related to each other?

## Question 2: Which common keywords show up most often in each colors of legendary creatures?

![Keyword counts](keyword_counts.svg)

## Question 3: What is the relationship between converted mana cost and total stats, and does the shape of the relationship differ by number of keywords?


