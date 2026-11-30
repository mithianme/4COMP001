# Code review

This is everything we found wrong in the code while creating and checking the app, and how each one was fixed. Some problems were found by Ruff, and some were spotted from myself and Archie.

## What we found and fixed

| # | Date | What was wrong | How it was found | Why it mattered | Fix |
|---|---|---|---|---|---|
| CR-1 | 25 Nov | `budget.py` used `hashlib` without importing it | Ruff (F821, undefined name) | Creating an account would have crashed the app | Added `import hashlib` (commit e23735e) |
| CR-2 | 26 Nov | Typing `nan` or `inf` as an amount got past every check, because Python's `float()` turns them into numbers | Reading `read_money` | A `nan` amount would have been saved, and every total after it would show "nan" instead of a real amount | `read_money` now refuses them with `math.isfinite` (commit f04c2a3). The automated test `test_read_money_refuses_nan_and_inf` checks it, and fails if the fix is taken out |
| CR-3 | 27 Nov | The imports at the top of `budget.py` weren't in the right order | Ruff (I001) | Style only, but Ruff didn't pass | Put the imports in order (commit 854a88a) |
| CR-4 | 27 Nov | In `show_this_week`, `status` was worked out but never used | Ruff (F841, unused variable) | It showed the coloured message (blue, green, orange or red) was missing from the This week page | Added the message and the bar chart (commit 9e0d48f) |
| CR-5 | 30 Nov | My spending showed dates as `2026-11-30`, but the Add spending form uses `30/11/2026` | Checking the card 21 page | The two pages didn't match, which is confusing for the user | Dates on My spending now show as day/month/year (commit 6b13f5d) |
| CR-6 | 30 Nov | The README still said My spending was "coming in Sprint 2" | Checking the README after card 21 | The README was out of date | Updated the README (commit 6b13f5d) |
| CR-7 | 30 Nov | Spelling and layout in `budget.py`: "Srambling" (should be "Scrambles"), "use small letters" (should be "uses") and only one empty line before `clean_username` | Reading through `budget.py` | Small grammar issues but needed sorting | All fixed in the commit that added this file |
| CR-8 | 30 Nov | The card 21 screenshot link in `developer-checks.md` had the wrong file name | Checking the links (Archie) | The link didn't open the screenshot | Fixed the name in the commit that added this file |

## After the fixes

- Ruff (`python -m ruff check`): all checks passed.
- pytest (`python -m pytest -v`): all 25 tests passed.
