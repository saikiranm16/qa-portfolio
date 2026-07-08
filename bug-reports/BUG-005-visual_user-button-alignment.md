# BUG-005: Button alignment inconsistent for visual_user

**Environment:** Chrome, https://www.saucedemo.com/inventory.html, logged in as `visual_user`
**Severity:** Low (cosmetic, reflects poor visual polish)
**Status:** Open

## Steps to Reproduce
1. Log in as `visual_user` / `secret_sauce`
2. View the inventory page and/or cart page
3. Observe the alignment of "Add to cart" / "Remove" buttons across product cards

## Expected Result
All buttons should be uniformly aligned across every product card, regardless of description text length.

## Actual Result
Button position/alignment is inconsistent across product cards (buttons appear at different vertical positions rather than a uniform row).

## Screenshot
_Pending — to be added_

## Notes
Confirmed against `standard_user`, where all buttons align uniformly along the bottom of each card.
