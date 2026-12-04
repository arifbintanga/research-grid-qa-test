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
