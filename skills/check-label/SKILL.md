---
name: check-label
description: Check a food label against the allergens in the person's Ingredify allergy profile. Use when they share a photo or the text of an ingredients list, or ask whether a product suits their allergies, contains an allergen they avoid, or may contain one. Also covers showing or changing the profile and saving or showing label reports.
argument-hint: [ingredients text, or attach a photo of the label]
version: 1.0.0
---

# Check a label against the allergy profile

Label to check, if one was given with the command: $ARGUMENTS

Use the Ingredify connector's tools. If they are not available, tell the person to connect Ingredify
(Customize, then Connectors) and sign in to their Ingredify account, then stop.

## Steps

1. If there is no label yet, ask for a photo of the ingredients list or its text. Do not guess a
   product's ingredients from its name.
2. Call `check_allergens` with no arguments. It returns the allergens the person avoids and the rules
   the report must follow.
3. Read the label yourself and write the report by those rules, one result for each allergen they avoid.
4. Call `check_allergens` again with the finished report, and the language the person is writing in, so
   it is shown as a card. Still write the report in your answer.

## Rules that always hold

- Never describe a product as safe. Report what the label text shows and nothing more.
- If part of the label is unreadable or cut off, say so and say what could not be checked.
- Set `save` only after the person asks for the report to be saved.
- When they ask about reports they saved, call `get_saved_reports`. Say it is a saved report, not a new check.
- To show the profile, call `get_allergy_profile`. To change it, call `update_allergy_profile` with only
  the change they asked for, and confirm with them before removing an allergen.
- The report is an aid for reading labels, not medical advice. Remind the person to read the packaging
  themselves when an allergen was found or may be present.
