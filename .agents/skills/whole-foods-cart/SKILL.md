---
name: whole-foods-cart
description: >-
  Add items from a markdown shopping list (such as meal_plans/*_shopping_list.md)
  or recipe file (recipes/*.md) to the user's open Whole Foods Market delivery
  cart in Chrome without checking out. Use when the user asks to populate, fill,
  or load their Whole Foods delivery cart from a shopping list, meal plan, or
  recipe.
---

# Whole Foods Cart

Use this workflow when adding groceries from a shopping list or recipe to the user's open Whole Foods Market delivery tab in Chrome.

## Workflow

1. **Read and scope the shopping list or recipe:**
   - Read the target file—either a shopping list (typically under `meal_plans/*_shopping_list.md`) or a single recipe (`recipes/*.md`).
   - Extract the core grocery items (e.g., Meat & Seafood, Produce, Dairy & Eggs, Grains/Pasta/Canned Goods, Frozen) along with exact quantities, listed fallbacks, and any recipe-critical specs (such as "skin-on" salmon or "full-fat" coconut milk).
   - Unless the user asks otherwise, **skip** `Pantry (Check You Have)` / common pantry staples (oil, salt, basic dried spices, honey) and `Optional / Kid & Adult Add-Ons` sections, and list them at the end so the user can add what they need during review.

2. **Invoke the `browser` subagent with strict guardrails:**
   - Work in the user's **existing Chrome tab** that already has Whole Foods Market delivery open on Amazon.
   - Verify every item is added to the **Whole Foods Market** cart, never the regular Amazon cart.
   - **Never buy anything, proceed to checkout, or place an order.** Stop on the Whole Foods cart page for user review.
   - **Strict UI-only interactions (no scripts):** **Never** use `evaluate_script` or JavaScript execution for anything—including scrolling, DOM inspection, or form manipulation. Never use direct search URL navigation. Strictly use normal mouse clicks, keyboard typing, and keyboard/wheel scrolling (e.g., `Home` key or mouse scroll).
   - **One step at a time / natural pacing:** Do **not** batch `Add to Cart` + search `fill` + `click Go` into the same tool turn. Separate adding an item, typing into the search box, and submitting the search across turns so the page and cart settle naturally and avoid rapid-fire search bursts.

3. **Shop efficiently to minimize searches & page loads:**
   - **Check Past Purchases ("Buy It Again") first:** Before running individual searches, check Whole Foods' **Buy It Again / Past Purchases** view to click-add repeat staples (e.g., garlic, ginger, produce, dairy, pantry basics) in one place with fewer search submissions.
   - **Add directly from search results when possible:** Only open a `/dp/` product detail page when you need to select a custom weight/count dropdown (e.g., `1.50 lb` salmon) or verify a recipe-critical spec.
   - **Verify weighted/dropdown additions immediately:** After selecting an option from a weight or quantity dropdown, confirm the side-cart or cart badge actually updated (some dropdowns only set the quantity and still require clicking **Add to Cart**) before moving on.

4. **Apply practical product & quantity defaults:**
   - Default to **365 by Whole Foods Market** or standard everyday Whole Foods produce/meat items in sizes closest to the list.
   - **Fixed pack sizes:** When meat or packaged goods come in fixed weights (e.g., 12 oz or 16 oz packs for a 1½ lb recipe), choose the closest quantity that covers the needed amount (e.g., 2 × 16 oz = 2 lb, or 2 × 12 oz = 1.5 lb) and note it.
   - **Small unit needs:** For items like "1 large egg," add a standard 6- or 12-count carton.
   - **Value & availability calls:** Prefer listed alternatives if the primary item is out of stock. Make reasonable value/availability substitutions when needed (e.g., regular cream cheese if light/Neufchâtel is unavailable, or a slightly larger regular pack if cheaper than organic) and flag each one clearly.
   - **Critical specs:** If a listing doesn't explicitly confirm a recipe-critical spec (e.g., skin-on vs. skinless salmon), flag it in the final summary so the user can verify or leave a shopper note.

5. **Handle human-verification pauses cleanly:**
   - Amazon's Whole Foods storefront may periodically display an "I am human" or verification checkpoint during multi-item runs.
   - **Never attempt to solve, click through, wait out, or bypass any CAPTCHA or verification prompt.** Stop immediately, report which items are already in the cart and which item is next, and ask the user to clear the prompt in their Chrome tab.
   - When the user confirms they cleared it, resume by messaging the **existing** `browser` subagent (`send_message`) from the exact next item so nothing is double-added.

6. **Verify the cart and summarize:**
   - After the final item is added, open the **Whole Foods Market Shopping Cart** page (do not click checkout) to confirm all items, unit count, and subtotal.
   - Reply to the user with:
     - Cart subtotal, item/unit count, and any Prime discounts or free-delivery status.
     - Categorized list of items added with quantities and prices.
     - Clear callouts for substitutions, pack-size adjustments, unverified critical specs, or out-of-stock items.
     - A brief reminder of the skipped **Pantry** and **Optional Add-Ons** sections with a clickable link to the source shopping list or recipe file.
