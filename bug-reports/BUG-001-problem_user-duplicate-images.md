# BUG-001: All product images identical for problem_user

**Environment:** Chrome, https://www.saucedemo.com/inventory.html, logged in as `problem_user`
**Severity:** Medium (visual, does not block purchase flow)
**Status:** Open

## Steps to Reproduce
1. Go to https://www.saucedemo.com/
2. Log in with username `problem_user`, password `secret_sauce`
3. View the inventory page

## Expected Result
Each product should display its own unique product image (backpack, bike light, t-shirt, jacket, onesie, red t-shirt).

## Actual Result
Every product on the inventory page displays the same image (a dog holding a tennis ball), regardless of the product name or description. Prices shown match the standard baseline values ($29.99, $9.99, $15.99, $49.99, $7.99, $15.99), confirming only the images are affected, not the data.

## Screenshot
![Duplicate images for problem_user](../screenshots/BUG-001/problem_user_duplicate_images.png)

## Notes
Confirmed against `standard_user` baseline, which displays correct unique images for each product — isolates this as specific to the `problem_user` account.
