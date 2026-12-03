# Recipe Frontmatter Guide

Every recipe `.md` file lives directly in `recipes/` (flat, no subdirectories) using lowercase `kebab-case` filenames (e.g., `turkey-enchilada-skillet.md`), and starts with a YAML frontmatter block above the `# Title` heading. This keeps recipes searchable, groupable by tags, and filterable by cook time, protein, kid-friendliness, and macros.

---

## Copy-Paste Template

```yaml
---
title: Recipe Name Here
status: untested
rating: null
last_cooked: null
meal_type: dinner
cuisine: american
protein: [chicken]
method: [skillet]
time_mins: 35
servings: 4
kid_friendly: true
tags:
  - chicken
  - one-pan
  - healthy-weeknight
nutrition:
  calories: 500
  protein_g: 40
  carbs_g: 45
  fat_g: 15
  fiber_g: 5
  notes: "Based on 4 adult servings; excludes optional toppings."
---
```

---

## Field Reference & Allowable Values

### Lifecycle & Tracking

| Field | Type | Required | Allowable Values | Notes |
| :--- | :--- | :---: | :--- | :--- |
| `title` | string | Yes | Plain text matching the `# Heading` | Wrap in `"..."` if it starts with quotes or contains `: `. |
| `status` | enum | Yes | `maybe`, `untested`, `keeper`, `tweak`, `retired` | `maybe` = idea/draft to consider; `untested` = queued/not cooked yet; `keeper` = would make again as-is; `tweak` = cooked, needs adjustments; `retired` = skip in future. |
| `rating` | integer \| `null` | No | `1`–`5` or `null` | Leave `null` until cooked. |
| `last_cooked` | date \| `null` | No | `YYYY-MM-DD` or `null` | Unquoted ISO date (e.g., `2026-11-21`). |

### Core Classification

| Field | Type | Required | Allowable Values | Notes |
| :--- | :--- | :---: | :--- | :--- |
| `meal_type` | enum | Yes | `dinner`, `lunch`, `meal-prep`, `appetizer`, `dessert`, `breakfast`, `side` | Primary way you serve it. |
| `cuisine` | enum | Yes | `american`, `italian`, `tex-mex`, `asian`, `mediterranean`, `indian`, `french`, `other` | Keep lowercase `kebab-case`. |
| `protein` | list of enums | Yes | `chicken`, `turkey`, `beef`, `pork`, `sausage`, `fish`, `seafood`, `eggs`, `tofu`, `none` | Always a list (e.g., `[beef, pork]` or `[none]`). |
| `method` | list of enums | Yes | `skillet`, `air-fryer`, `oven`, `stovetop`, `grill`, `slow-cooker`, `instant-pot`, `no-cook` | List all primary appliances / heat sources used (e.g., `[oven, skillet]`). |
| `time_mins` | integer | Yes | Whole number (minutes) | Total active + cook time, rounded to the nearest 5 min (exclude overnight brines/marinades). |
| `servings` | integer | Yes | Whole number | Standardized **adult portions** (or individual units for sliders/cookies) used as the divisor for `nutrition`. |
| `kid_friendly` | boolean | Yes | `true`, `false` | `true` if mild/approachable for a 2- and 4-year-old as written (or with heat kept on the side). |

---

## Tagging Rules (`tags`)

- **Format:** Always lowercase `kebab-case` (e.g., `one-pan`, `sweet-potatoes`, `healthy-weeknight`), never spaces or underscores.
- **Avoid duplicating `method`:** Put `skillet`, `air-fryer`, `oven` in `method`, not `tags`. (Repeating the main `protein` in `tags` is fine and handy for quick tag browsing.)
- **Recommended tag buckets:**
  - **Key ingredients:** `chicken`, `beef`, `turkey`, `pork`, `sausage`, `fish`, `mahi-mahi`, `cod`, `salmon`, `rice`, `pasta`, `orzo`, `gnocchi`, `broccoli`, `zucchini`, `spinach`, `black-beans`, `sweet-potatoes`, `mushrooms`
  - **Style / format:** `one-pan`, `sheet-pan`, `bowls`, `soup`, `salad`, `sandwich`, `sliders`, `wings`, `meatballs`, `cookies`, `risotto`
  - **Diet / planning:** `healthy-weeknight`, `high-protein` (≥35 g protein/serving), `low-carb`, `vegetarian`, `meal-prep`, `comfort`, `spicy`, `creamy`, `crowd-pleaser`, `slow-simmer`, `bar-food`, `dessert`

---

## Nutrition Guidelines (`nutrition`)

All values are **estimated per 1 serving** (divided by `servings`), rounded to whole numbers (calories rounded to the nearest 5).

| Field | Type | Unit |
| :--- | :--- | :--- |
| `calories` | integer | kcal |
| `protein_g` | integer | grams |
| `carbs_g` | integer | grams |
| `fat_g` | integer | grams |
| `fiber_g` | integer | grams |
| `notes` | string | States serving basis and any excluded optional toppings/sauces. |

### Conventions for Consistency
- **Standardize on adult servings:** For family skillets/bowls ("serves 4–6"), divide by `4` or `5` realistic adult portions rather than toddler portions so macro tracking stays accurate.
- **Exclude optional add-ons:** Don't include optional table toppings (extra cheese, chips, sriracha, blue cheese dressing, burrata) in the math — call them out in `notes`.
- **Single-unit items:** For sliders, cookies, or appetizers, set `servings` to the total unit count (e.g., `12` sliders, `11` cookie sandwiches) so each serving equals 1 piece.
- **Alcohol:** When wine or vodka is cooked down/simmered off, count only the small residual calories/carbs rather than raw spirit calories.
