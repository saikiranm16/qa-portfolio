# BUG-006: Added items do not appear on cart page

**Environment:** Chrome, https://www.saucedemo.com/cart.html, logged in as `visual_user` (to be reconfirmed against `standard_user`)
**Severity:** High (functional — blocks the core purchase flow if items can't be reviewed in cart)
**Status:** Open — needs reproduction confirmation

## Steps to Reproduce
1. Log in with test account
2. On the inventory page, click "Add to cart" on one or more products
3. Navigate to the cart page (cart icon, top right)

## Expected Result
Cart page should list each added item under the "QTY / Description" table, with a working "Remove" button and the item's quantity, name, and price.

## Actual Result
Cart page loads with the "QTY / Description" header visible, but no item rows are displayed — the cart appears empty even though items were added.

## Screenshot
![Cart page showing no items despite items being added](../screenshots/BUG-006/cart_empty_after_add.png)

## Notes
- Needs re-verification: confirm whether this reproduces consistently, and whether it happens on `standard_user` too (which would mean it's a site-wide issue) or is isolated to one test account.
- Check whether the cart icon badge count updated when items were added — if the badge shows a count but the cart page is empty, that's strong evidence of a rendering bug rather than an "add to cart" failure.
- This is currently the most severe bug in this set if confirmed, since it could block checkout entirely.
