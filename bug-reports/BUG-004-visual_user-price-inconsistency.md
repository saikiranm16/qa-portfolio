# BUG-004: Product prices are inconsistent between page loads for visual_user

**Environment:** Chrome, https://www.saucedemo.com/inventory.html, logged in as `visual_user`
**Severity:** High (pricing bugs directly affect customer trust and revenue)
**Status:** Open

## Steps to Reproduce
1. Log in as `visual_user` / `secret_sauce`
2. View the inventory page and note the prices shown
3. Refresh the page (or navigate away and back)
4. Compare the prices shown against step 2

## Expected Result
Prices should be fixed values and remain identical across page loads/refreshes.

## Actual Result
Prices change between page loads for the same products. Example observed:

| Product | Page load 1 | Page load 2 |
|---|---|---|
| Sauce Labs Backpack | $23.28 | $23.35 |
| Sauce Labs Bike Light | $87.70 | $90.90 |
| Sauce Labs Bolt T-Shirt | $8.99 | $17.37 |
| Sauce Labs Fleece Jacket | $73.51 | $99.95 |

For reference, `standard_user` and `problem_user` both consistently show the fixed baseline prices ($29.99, $9.99, $15.99, $49.99, $7.99, $15.99) on every load.

## Screenshots
Page load 1:
![Prices on first load](../screenshots/BUG-004/visual_user_prices_pageload1.png)

Page load 2 (same products, same session, page refreshed):
![Prices on second load](../screenshots/BUG-004/visual_user_prices_pageload2.png)

## Notes
This is a high-severity bug because inconsistent pricing directly affects what a customer is charged and displayed — should be prioritized above cosmetic issues like BUG-001/BUG-003/BUG-005.
