# BUG-003: Product images do not match their listed products for visual_user

**Environment:** Chrome, https://www.saucedemo.com/inventory.html, logged in as `visual_user`
**Severity:** Medium (visual, misleading to shoppers)
**Status:** Open

## Steps to Reproduce
1. Log in as `visual_user` / `secret_sauce`
2. View the inventory page
3. Compare each product image against its title/description

## Expected Result
Each image should correctly correspond to its product name and description.

## Actual Result
One or more products show an image that does not match the listed item (note exact product name(s) affected once re-verified).

## Screenshot
_Pending — to be added_

## Notes
Re-verify and record exactly which product(s) are affected before marking this ready for a developer to action — specific product names make this far more actionable.
