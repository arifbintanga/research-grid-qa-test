# Task 1: Scenario Outline (Inclusive Login)

**Screen:** Sign In (email, password with eye icon, Forgot password, Sign In button, sign-up links, header and footer links)
**Source:** screenshots in the test brief, plus the user story ("users should be able to login with the correct credentials")
**Status:** work in progress, nothing executed

---

## Group 1: Happy path (works as intended)

- Valid email + valid password, click Sign In: lands on the dashboard
- Same, but submit with the Enter key
- Email typed in different case: still works (to confirm)
- Email with stray spaces around it: trimmed, or a clear message
- Refresh after login: still logged in
- Log out: back at Sign In, protected pages not reachable
- Browser autofill or password manager fills both fields and login works

## Group 2: Links and buttons visible on the screen

- Forgot password: opens Reset Password
- Sign up as participant: opens participant sign-up
- Sign up as organization: opens organization sign-up
- Eye icon: shows and hides the password
- Home (header), logo, Go to TrialEngine: each goes to the right place
- Footer social icons: open the right profiles

## Group 3: Wrong, empty and badly formatted input

Empty fields
- Both fields empty, click Sign In: blocked, each field says it is required
- Only email filled: password required message
- Only password filled: email required message
- Password made of spaces only: treated as empty

Wrong credentials
- Valid email, wrong password: generic "invalid email or password", stays on the page
- Password in the wrong case: rejected (password is case-sensitive)
- Email that is not registered: same generic message as above (must not reveal which part was wrong)
- Account not verified yet: clear message, maybe a resend option (to confirm)
- Account locked or disabled: clear, safe message

Email format
- No @ sign (`userexample.com`)
- Nothing after the @ (`user@`)
- Space inside (`us er@example.com`)
- Double @ (`user@@example.com`)
- No domain ending (`user@example`): either format error or accepted, as long as it is consistent
- Valid but unusual: plus sign (`user+tag@example.com`) and apostrophe (`o'brien@example.com`) must be accepted

After an error
- Fix the field: the error clears or updates
- Error shows next to the field it belongs to
