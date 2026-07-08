# RETRACTED-001: Login succeeds with arbitrary email (false positive)

**Environment:** Chrome, login page
**Severity:** N/A
**Status:** Closed — Not a bug (retracted)

## Original Observation
Entering an arbitrary email address (e.g. `xyz@abc.com`) in the username field appeared to log the user in successfully.

## Investigation
Retested in a clean incognito window with cookies cleared. Also discovered the original test had actually been performed on `sauce-demo.myshopify.com` — a real, live Shopify store — rather than the intended QA practice site `saucedemo.com`. The Shopify store has genuine account registration/login logic, which explains both the initial "successful login" and the later "email already exists for another account" message.

## Resolution
Not a bug in the QA practice site. Root cause was testing against the wrong URL. On the correct site, https://www.saucedemo.com/, login correctly rejects any username other than the six predefined test accounts (`standard_user`, `locked_out_user`, `problem_user`, `performance_glitch_user`, `error_user`, `visual_user`) with password `secret_sauce`.

## Lesson Learned
Always verify the URL/environment before reporting a bug. Testing carried out on the wrong target (even accidentally) can produce misleading results and should never be repeated against real production sites without authorization.
