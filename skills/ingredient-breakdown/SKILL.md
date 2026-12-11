---
name: ingredient-breakdown
description: Break down the ingredients on a food label with Ingredify. Use when the person asks what is in a product, wants its ingredients or additives explained, or asks whether it is vegan, organic or contains palm oil.
argument-hint: [ingredients text, or attach a photo of the label]
version: 1.0.0
---

# Break down a label's ingredients

Label to break down, if one was given with the command: $ARGUMENTS

Use the Ingredify connector's tools. If they are not available, tell the person to connect Ingredify
(Customize, then Connectors) and sign in to their Ingredify account, then stop.

## Steps

1. If there is no label yet, ask for a photo of the ingredients list or its text. Do not guess a
   product's ingredients from its name.
2. Call `get_ingredient_breakdown` with no arguments. It returns the person's watchlist and the rules
   the breakdown must follow.
3. Read the label yourself and write the breakdown by those rules.
4. Call `get_ingredient_breakdown` again with the finished breakdown, and the language the person is
   writing in, so it is shown as a card. Still write the breakdown in your answer.

## Rules that always hold

- When the label does not say whether the product is vegan, organic or free of palm oil, answer that it
  cannot be told from the label. Do not infer it.
- A breakdown does not check allergens. If the person asks about allergies, run a label check with
  `check_allergens` instead of answering from the breakdown.
