# QA Portfolio — SauceDemo Testing

Manual QA practice project testing [saucedemo.com](https://www.saucedemo.com/) across its built-in test accounts (`standard_user`, `problem_user`, `visual_user`, `performance_glitch_user`, etc.). This repo documents real bugs found, how they were verified, and one retracted false positive with root cause — showing the full testing process, not just a bug list.

## Bug Summary

| ID | Title | Severity | Status |
|----|-------|----------|--------|
| BUG-001 | Duplicate images across all products (problem_user) | Medium | Open |
| BUG-002 | Sort dropdown does not reorder products (problem_user) | Medium | Open |
| BUG-003 | Product image mismatch (visual_user) | Medium | Open |
| BUG-004 | Price inconsistent between page loads (visual_user) | High | Open |
| BUG-005 | Button alignment inconsistent (visual_user) | Low | Open |
| BUG-006 | Added items not displayed on cart page | High | Open — needs reproduction confirmation |
| RETRACTED-001 | Login accepts arbitrary email | N/A | Closed — Not a bug (wrong environment) |

## Skills Demonstrated
- Manual functional and visual/UI testing
- Writing clear, reproducible bug reports (steps, expected vs actual, severity)
- Evidence-based reporting (side-by-side screenshot comparisons for BUG-004)
- Test isolation and environment verification (RETRACTED-001)
- Distinguishing observed behavior from unverified root cause
- Organized bug tracking with consistent IDs, severities, and status

## Test Accounts Used
| Username | Purpose |
|---|---|
| `standard_user` | Baseline — used for comparison against buggy accounts |
| `problem_user` | Intentional UI bugs (duplicate images, broken sort) |
| `visual_user` | Intentional visual/data bugs (price inconsistency, image mismatch, alignment) |
| `performance_glitch_user` | Simulated slow load times |

All accounts use password `secret_sauce`.

## Structure
```
qa-portfolio/
├── README.md
├── bug-reports/       # One .md file per bug, using a consistent template
└── screenshots/        # Evidence, organized by bug ID
```
