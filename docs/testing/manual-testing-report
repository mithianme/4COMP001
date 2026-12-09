# Manual Software Testing Report

## Student Budget Tracker

- **Application URL:** https://student-budget-tracker2026.streamlit.app/
- **Testing Type:** Manual Testing
- **Testing Approach:** Functional Testing, UI Testing, Positive Testing, Negative Testing and Boundary Testing
- **Test Plan:** Archie's test plan, `docs/testing/test plan.docx` (tests 001 to 012)
- **Tested by:** Vlad Diaconescu (Manual Tester)
- **Date Tested:** 1 December 2026
- **Test Environment:** Web browser on a laptop
- **Evidence:** Screenshots are stored in `docs/testing/screenshots` (`manual-001.png` to `manual-012.png`, and `def-06-empty-login.png` for the bug). The screenshots were taken on 4 December by running each test again on the live app, the same way as recorded in the table.
- **Test Status:** Complete – all 12 planned tests run

## 1. Introduction

The purpose of this manual testing process was to evaluate the functionality of the Student Budget Tracker web application and identify any potential defects or usability issues.

The testing focused on the main features of the application, including user registration, login, expense management, weekly budget configuration and logout functionality.

Both valid and invalid input data were used to verify that the application behaves as expected. Some tests also used boundary values, right at a limit (for example, a password of 7 characters, one less than the minimum).

The tests follow Archie's test plan: TC-001 to TC-012 are the plan's tests 001 to 012, with the same test data. A few extra checks that are not in the plan are listed after the table.

## 2. Test Cases and Results

| Test ID | Test Scenario / Test Data | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| **TC-001** | **User Registration**<br>FR1, positive<br>Data: username `tester1`, password `password1` (typed twice) | The passwords should be checked and, if they match, the account should be saved and the user logged in. | The account was created successfully, and the user was taken to the This week page. | **PASS** |
| **TC-002** | **Login and Logout**<br>FR2, positive and negative<br>Data: `tester1` / `password1`; log out; then the wrong password `wrongpass1` | The user should be logged in. After logging out, the wrong password should show "The username or password is not right." | Wrong password: "The username or password is not right." was displayed. Logout: the user was taken back to the login page. Login with the right password: the user was logged in and taken to the This week page. | **PASS** |
| **TC-003** | **Register with a Short Password**<br>FR1, boundary<br>Data: username `tester2`, password `pass123` (7 characters) | The message "Your password must be at least 8 characters long." should be displayed. | The message "Your password must be at least 8 characters long." was displayed and the account was not created. | **PASS** |
| **TC-004** | **Add New Expense**<br>FR4, positive<br>Data: £4.50, Food, today, note "Meal deal" | The expense should be saved and the message "Added £4.50 for Food." displayed. | An expense of £10 (instead of the planned £4.50) was successfully added under the Food category. | **PASS** |
| **TC-005** | **View Expenses**<br>FR7, positive<br>Data: none (after TC-004, open My spending) | The expense should appear correctly in the list, with the option to delete it. | The expense appeared correctly with the Food category, £10 amount, current date and "test 1" note. | **PASS** |
| **TC-006** | **Delete Expense**<br>FR8, positive<br>Data: choose the entry, tick "Yes, I want to delete it", press Delete | The expense should be removed from the list. | The £10 expense was successfully deleted. | **PASS** |
| **TC-007** | **Set Weekly Budget**<br>FR3, positive<br>Data: 50 | The weekly budget of £50.00 should be saved and displayed. | After setting the budget to £30 (instead of the planned £50), the weekly budget and remaining balance both displayed £30, while spending remained £0. | **PASS** |
| **TC-008** | **Add Zero and Invalid Amount**<br>FR4, NFR3, negative<br>Data: 0 (category Food), then `nan` | For 0: "The amount must be more than £0." For `nan`: "Please type the amount as a number, for example 4.50." | For 0: "The amount must be more than £0." was displayed. For `nan`: "Please type the amount as a number, for example 4.50." was displayed. | **PASS** |
| **TC-009** | **Add Expense with a Future Date**<br>FR4, negative<br>Data: £5, Food, tomorrow's date | The message "The date cannot be in the future." should be displayed. | The message "The date cannot be in the future." was displayed and the expense was not added. | **PASS** |
| **TC-010** | **Add Expense with Empty Category**<br>FR4, negative<br>Data: £5, no category | The message "Please choose a category." should be displayed. | With the category empty (and an amount of 0), two validation messages appeared: "The amount must be more than £0." and "Please choose a category." | **PASS** |
| **TC-011** | **Note Length Limit**<br>FR4, boundary<br>Data: try to type 60 letters in the note | The note box should stop at 50 characters. | The note box stopped at 50 characters, so the extra letters could not be typed. | **PASS** |
| **TC-012** | **Full User Journey**<br>FR1 to FR4, FR7, FR8, positive<br>Data: `tester3` / `password3`; add £3 Transport; log out and back in; view, delete; budget 50; log out | Every step should work one after the other, and the £3 should still be there after logging back in. | Every step worked: the account was created, the £3 Transport entry was still in My spending after logging out and back in, it was deleted, the budget was saved as £50.00 and the user was logged out. | **PASS** |

### Extra checks (not in Archie's plan)

Logging in with both boxes empty found **DEF-06** (see Section 3).

The other three extra checks passed:

- A negative amount of `-5` was rejected with "The amount must be more than £0."
- Registering `tester1` again was rejected with "That username is already taken, please choose another one."
- The This week page for a new account showed £0 for everything.

## 3. Identified Bugs and Issues

Bug numbers carry on from the team's bug list (DEF-01 to DEF-05 were found while the app was being built).

### DEF-06 – Login Validation Message

- **Found during:** Extra check during the login test, TC-002
- **Severity:** Low
- **Priority:** Medium
- **Status:** Open – waiting for the fix, then the empty-box check will be run again

**Description**

When attempting to log in with both username and password fields empty, the application displays the same error message used for incorrect login credentials.

**Steps to Reproduce**

1. Open the live app.
2. Leave the username and password boxes empty.
3. Press **Log in**.

**Actual Result**

"The username or password is not right."

**Expected Result**

The application should display a more specific validation message, such as:

"Please enter your username and password."

**Recommendation**

Implement separate validation messages for empty fields and incorrect login credentials to improve user experience. The message for a wrong username and a wrong password should stay the same, so the app never shows which usernames exist.

**Retest**

Pending – rerun the empty-login check after the fix.

## 4. Positive Testing

Positive testing was performed using valid input data to verify that the main application functionalities work correctly.

The following functionalities were successfully tested:

- Creating a new user account (TC-001).
- Adding a new expense (TC-004).
- Viewing saved expenses (TC-005).
- Deleting an existing expense (TC-006).
- Setting a weekly budget (TC-007).
- Updating the remaining budget (TC-007).
- Logging out successfully (TC-002).
- Logging in with the right password (TC-002).
- The full user journey, from making an account to logging out (TC-012).

## 5. Negative Testing

Negative testing was performed to evaluate how the application handles invalid or incomplete input data.

The following scenarios were tested:

- Attempting to log in with incorrect credentials (TC-002).
- Attempting to log in with empty fields (extra check).
- Entering a negative expense amount (extra check).
- Entering a zero-expense amount (TC-008).
- Leaving the expense category empty (TC-010).
- Attempting to register with an existing username (extra check).
- Registering with a password one character too short (TC-003, boundary).
- Entering `nan` as the amount (TC-008).
- Choosing a date in the future (TC-009).
- Typing a 60-letter note (TC-011, boundary).

The application correctly rejected the short password, invalid expense amounts, future date, missing category and duplicate username, and the note box stopped at 50 characters.

One issue was identified regarding the login validation messages (DEF-06).

## 6. Overall Test Results

| Result | Number of Tests |
|---|---:|
| PASS | 12 |
| FAIL | 0 |
| **TOTAL** | **12** |

**Pass Rate: 100%** – all 12 planned tests passed. The extra checks found one bug (DEF-06).

## 7. Conclusion

Based on the manual testing performed, the Student Budget Tracker application appears to function correctly across its main tested features.

User registration, expense management, expense deletion, weekly budget configuration and logout functionality all behaved as expected during testing.

The application also demonstrated appropriate input validation when handling negative amounts, zero amounts, missing expense categories and duplicate usernames.

However, one issue was identified in the login functionality (DEF-06). The application displays the same error message for empty login fields and incorrect credentials. This could be improved by implementing more specific validation messages.

Overall, the application performed well during the tests conducted. Further testing would be recommended on phones and different screen sizes (the usability check) and in other browsers. The live app's data is also wiped whenever the app restarts or is updated, which is a known limitation of the free hosting.

**Final Assessment:** The application passed all 12 planned tests, and the extra checks found one minor issue (DEF-06).

---

## Review notes before publishing

The source report records TC-004 and TC-007 as PASS, although the actual values entered (£10 and £30) differ from the planned values (£4.50 and £50). Confirm with the test-plan owner whether those test cases should be rerun using the planned values or whether the test data should be updated.

TC-010 also records an empty category test, but the actual run used an amount of 0 as well. For an isolated category-validation test, rerun it with a valid positive amount and leave only the category empty.

The report's summary counts the 12 planned test cases. DEF-06 was found in an additional check and is therefore recorded separately, rather than counted as one of the 12 planned test cases.
