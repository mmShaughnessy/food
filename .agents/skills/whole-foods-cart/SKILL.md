---
name: whole-foods-cart
description: >-
  Add items from a markdown shopping list (such as meal_plans/*_shopping_list.md)
  to the user's open Whole Foods Market delivery cart in Chrome without checking
  out. Use when the user asks to populate, fill, or load their Whole Foods
  delivery cart from a shopping list or meal plan.
---

# Whole Foods Cart

Use this workflow when adding groceries from a shopping list to the user's open Whole Foods Market delivery tab in Chrome.

## Workflow

1. **Read and scope the shopping list:**
   - Read the target shopping list file (typically under `meal_plans/`).
   - Extract the core grocery sections (e.g., Meat & Seafood, Produce, Dairy & Eggs, Grains/Pasta/Canned Goods, Frozen) along with exact quantities and any listed fallbacks.
   - Unless the user asks otherwise, **skip** `Pantry (Check You Have)` and `Optional / Kid & Adult Add-Ons` sections and list them at the end so the user can add what they need during review.

2. **Invoke the `browser` subagent with clear guardrails:**
   - Work in the user's **existing Chrome tab** that already has Whole Foods Market delivery open on Amazon.
   - Verify every item is added to the **Whole Foods Market** cart, never the regular Amazon cart.
   - **Never buy anything, proceed to checkout, or place an order.** Stop on the Whole Foods cart page for user review.
   - **Prefer normal UI interactions:** Click the on-page Whole Foods search box, type the query, and click **Add to Cart** buttons rather than direct URL navigation or JavaScript form manipulation. Normal mouse/keyboard interaction is far more reliable on Whole Foods search pages.

3. **Apply practical product & quantity defaults:**
   - Default to **365 by Whole Foods Market** or standard everyday Whole Foods produce/meat items in sizes closest to the list.
   - **Fixed pack sizes:** When meat or packaged goods come in fixed weights (e.g., 12 oz or 16 oz packs for a 1½ lb recipe), choose the closest quantity that covers the needed amount (e.g., 2 × 16 oz = 2 lb, or 2 × 12 oz = 1.5 lb) and note it.
   - **Small unit needs:** For items like "1 large egg," add a standard 6- or 12-count carton.
   - **Value & availability calls:** Prefer listed alternatives if the primary item is out of stock. Make reasonable value/availability substitutions when needed (e.g., regular cream cheese if light/Neufchâtel is unavailable, or a slightly larger regular pack if cheaper than organic) and flag each one clearly.

4. **Handle human-verification pauses cleanly:**
   - Amazon's Whole Foods storefront may periodically display an "I am human" or verification checkpoint during multi-item runs.
   - **Never attempt to solve, click through, wait out, or bypass any CAPTCHA or verification prompt.** Stop immediately, report which items are already in the cart and which item is next, and ask the user to clear the prompt in their Chrome tab.
   - When the user confirms they cleared it, resume by messaging the **existing** `browser` subagent (`send_message`) from the exact next item so nothing is double-added.

5. **Verify the cart and summarize:**
   - After the final item is added, open the **Whole Foods Market Shopping Cart** page (do not click checkout) to confirm all items, unit count, and subtotal.
   - Reply to the user with:
     - Cart subtotal, item/unit count, and any Prime discounts or free-delivery status.
     - Categorized list of items added with quantities and prices.
     - Clear callouts for substitutions, pack-size adjustments, or out-of-stock items.
     - A brief reminder of the skipped **Pantry** and **Optional Add-Ons** sections with a clickable link to the shopping list file.
