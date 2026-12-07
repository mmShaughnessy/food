---
name: write-recipe
description: >-
  Write up or add a new recipe to the repository in the standard markdown format
  with validated YAML frontmatter, estimated nutrition, tips, personal notes, and
  index regeneration. Use when the user asks to write up, transcribe, adapt, or
  add a recipe from a cookbook photo, image file, URL, pasted text, or rough notes.
---

# Write Recipe

Use this workflow whenever adding a new recipe (or adapting one from a photo, URL, or notes) to `recipes/`.

## Workflow

1. **Gather the source recipe:**
   - Read the provided image/photo (`.heic`, `.jpg`, `.png`), URL, pasted text, or notes carefully.
   - If the user didn't provide the recipe yet and there is no obvious draft in the workspace, ask them for it before writing.
   - Note the cookbook/author/URL source if known so it can be credited in the intro blurb.

2. **Check the schema:**
   - Read `docs/FRONTMATTER_GUIDE.md` for all allowable enum values (`status`, `meal_type`, `cuisine`, `protein`, `method`), tagging rules, and nutrition conventions.
   - Do not duplicate `method` values in `tags`. Keep all tags lowercase `kebab-case`.
   - Default `status` to `untested` (unless the user asks for `maybe` or is logging a dish they already cooked), with `rating: null` and `last_cooked: null`.
   - Set `kid_friendly: true` if the dish is mild/approachable for a 2- and 4-year-old as written or with heat/toppings kept on the side.

3. **Estimate nutrition per adult serving:**
   - Calculate per standardized adult serving (`servings` divisor), rounding macros to whole numbers and `calories` to the nearest 5.
   - Cross-check calories against `4 * protein_g + 4 * carbs_g + 9 * fat_g`.
   - Exclude optional table toppings/sauces and state the serving basis and exclusions in `nutrition.notes`.
   - Add the `high-protein` tag when `protein_g >= 35`.

4. **Create `recipes/<kebab-case-name>.md`:**
   - Save directly in `recipes/` (flat, no subdirectories) using lowercase `kebab-case`.
   - Follow this exact section structure:

   ```markdown
   ---
   # YAML frontmatter per docs/FRONTMATTER_GUIDE.md
   ---

   # Recipe Title

   Short 2–3 sentence overview (crediting source if adapted), ending with `Serves X. About Y minutes.`

   ## Ingredients

   **<Component 1>**
   - Ingredient with imperial (and metric in `(~X g)` where helpful)

   **<Component 2>**
   - ...

   **Equipment**
   - Key pan/appliance/tools

   ## Steps

   1. **Bold lead-in:** Concise instruction with **bolded key timings/temps** (e.g., **7–9 min**, 400 °F).
   2. ...

   ## Nuances & Tips

   - **Key technique:** Why a step matters and common pitfalls.
   - **Serving kids:** Practical notes on serving deconstructed or keeping heat/choking hazards on the side when relevant.
   - **Lighter macro tweak:** (Include for rich dishes) Easy levers to lighten calories/fat on a weeknight.
   - **Leftovers:** Storage and reheating guidance.

   ## Personal Notes for Next Time

   - **First run (date):** _Not cooked yet._
   - **What I used:** _Key ingredient/brand/cut choices._
   - **Timing that worked:** _Actual cook times on this stove/oven/air fryer._
   - **Try next time:** _…_

   ## Next Steps

   Brief one-line intro for variations/tweaks.

   ### 1. Variation Name
   - **What:** Concrete change.
   - **Why:** Flavor, texture, nutrition, or convenience payoff.
   ```

5. **Regenerate the index and verify:**
   - Run `python3 scripts/build_index.py` from the repository root.
   - Confirm it exits cleanly and updates `README.md` and `TAGS.md` with the new recipe count and metadata.
   - Summarize the new file path, key metadata, and per-serving nutrition for the user.
