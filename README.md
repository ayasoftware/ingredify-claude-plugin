# Ingredify plugin for Claude

Check food labels against your Ingredify allergy profile, break down their ingredients and grade their
nutrition facts, in a conversation with Claude.

The plugin bundles the Ingredify connector (`https://ingredify.one/mcp/claude`) with three skills:

| Skill | Use it to |
| --- | --- |
| `/ingredify:check-label` | Check a label against the allergens you avoid, and save or show label reports |
| `/ingredify:ingredient-breakdown` | List and explain every ingredient, and see whether the product is vegan, organic or free of palm oil |
| `/ingredify:nutrition-grade` | Get a nutrition grade from A to E from a nutrition facts panel |

Claude also uses the skills on its own when you share a label or ask about one.

## Setup

1. Install the plugin.
2. The first time a skill runs, Claude asks you to connect Ingredify. A sign-in page on ingredify.one opens.
3. Sign in to your Ingredify account, or create one on that page, then choose Allow. You do not need the
   mobile app.

Label checks are free up to 3 a day. An Ingredify subscription removes the limit and lets you save reports.

## Important

A report never calls a product safe, and it is not medical advice. Claude can misread a photo, and recipes
change. Always read the packaging yourself, and follow your doctor or allergist for severe allergies.

- How it works: https://ingredify.one/allergens-checker#ai-assistants
- Privacy policy: https://ingredify.one/privacy-policy
- Terms: https://ingredify.one/terms-conditions
- Support: https://ingredify.one/contact
