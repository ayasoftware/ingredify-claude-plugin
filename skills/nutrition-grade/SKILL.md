---
name: nutrition-grade
description: Grade a product's nutrition facts from A to E with Ingredify. Use when the person shares a nutrition facts panel or asks how a product scores nutritionally, for its Nutri-Score, or which nutrients raise or lower its grade.
argument-hint: [nutrition facts, or attach a photo of the panel]
version: 1.0.0
---

# Grade a nutrition facts panel

Nutrition facts to grade, if given with the command: $ARGUMENTS

Use the Ingredify connector's tools. If they are not available, tell the person to connect Ingredify
(Customize, then Connectors) and sign in to their Ingredify account, then stop.

## Steps

1. If there is no nutrition facts panel yet, ask for a photo of it or its figures. Do not estimate
   figures from the product's name.
2. Read the figures yourself, with the serving size or the "per 100 g / 100 ml" basis they are printed for.
3. Call `get_nutrition_score` with the figures exactly as printed. Do not convert them yourself; Ingredify
   works out the values per 100 g or 100 ml and the grade.
4. Write the answer by the rules the tool returns.

## Rules that always hold

- If a figure the grade needs is missing or unreadable, say which one instead of filling it in.
- Say that Ingredify calculated the grade from the label with the Nutri-Score method. It is not an
  official grade from the manufacturer, and it is not dietary advice.
