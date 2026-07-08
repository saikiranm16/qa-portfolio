# BUG-002: Sort/filter dropdown does not reorder products for problem_user

**Environment:** Chrome, https://www.saucedemo.com/inventory.html, logged in as `problem_user`
**Severity:** Medium (functional)
**Status:** Open

## Steps to Reproduce
1. Log in as `problem_user` / `secret_sauce`
2. On the inventory page, open the sort dropdown (top right, default "Name (A to Z)")
3. Select "Price (low to high)"

## Expected Result
Products should reorder on the page so the lowest-priced item appears first.

## Actual Result
Product order does not change after selecting a different sort option.

## Screenshot
_Pending — to be added_

## Notes
Confirmed against `standard_user`, where sorting works correctly — isolates this as specific to `problem_user`.
