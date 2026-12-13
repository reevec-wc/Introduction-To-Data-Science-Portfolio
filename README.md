# Introduction to Data Science Portfolio

For my final project, I analyzed card data from my favorite game, Magic: The Gathering. Specifically, I looked at monocolored and colorless legendary creatures. I obtained the data for this project from the [Scryfall API](https://scryfall.com/docs/api).

For some context about the game, cards in MTG can be any number of the game's 5 colors — White, Blue, Black, Red, and Green. These colors have abbreviations W, U, B, R, G, respectively. All creatures have a power and toughness value, where power is how much damage the unaltered creature deals, and toughness is how much damage it must be dealt in one turn to be destroyed. Keyword abilities are common abilities creatures have that are often referred to on cards by a nickname — the abilities keyword. For instance, Haste refers to a certain ability, but cards with that ability often just say haste. Finally, without getting into too much detail, converted mana cost is how much of the game's "currency" is required to play that card.

The questions my analysis explored were:

Question 1: How are power and toughness of monocolored and colorless legendary creatures related to each other?

Question 2: Which common keywords show up most often in each color of monocolored and colorless legendary creatures?

Question 3: What is the relationship between converted mana cost and total stats, and does it differ by number of keywords?

![Keyword counts](keyword_counts.svg)
