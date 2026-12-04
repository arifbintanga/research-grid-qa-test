# Task 1: Scenario Outline (Inclusive Login)

**Screen:** Sign In (email, password with eye icon, Forgot password, Sign In button, sign-up links, header and footer links)
**Source:** screenshots in the test brief, plus the user story ("users should be able to login with the correct credentials")
**Status:** work in progress, nothing executed

---

## Group 1: Happy path (works as intended)

- Valid email + valid password, click Sign In: lands on the dashboard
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

## Group 4: Password field

- Typed characters are masked by default
- Eye icon: value stays the same, cursor stays in the field
- After a failed login: field is masked again, or the state is at least consistent
- Copying the masked password does not expose it (to confirm)
- Pasting into the field works, so password managers are not blocked
- Field attributes allow browsers to remember credentials (`username`, `current-password`)

## Group 5: Forgot / reset password journey

Seen in the Reset Password screenshot: email field, instruction text, disabled "Reset password" button, "Remembered it? Sign in" link.

- Opens from Forgot password; button is disabled while the email is empty
- Button enables once a valid email is entered
- Registered email: confirmation shown, email arrives with a working link
- Unregistered email: same confirmation as above, no hint whether the account exists
- Invalid email format: inline error, button stays disabled
- "Remembered it? Sign in": back to Sign In
- Link expires after its time limit, clear message and a way to ask for a new one
- Link works only once
- After the reset: old password stops working, new one works
- New password that breaks the password rules: rejected with a clear message
- Many requests in a row: rate limited, no flood of emails

## Group 6: Edge cases

- Very long email (256+ characters): validation error or field limit, layout holds
- Very long password (1,000+ characters): rejected cleanly, no timeout or server error
- Unicode and emoji in email and password
- Paste with a trailing newline or tab
- Double-click on Sign In: only one request goes through
- Network lost while submitting: friendly error, data kept, button usable again
- Very slow network: loading state shown, no double submit
- Server error (500 or 503): friendly message, no stack trace
- Logged out in one tab, other tab keeps working: it must be sent to Sign In
- Cookies disabled: clear message or graceful failure
- Same account logged in on two browsers: follows the product rule, nothing breaks
- Device clock changed: login still works

## Group 7: Security

- SQL injection text in email and in password: login rejected, no database error shown
- Script text in the email field: never runs, encoded if echoed back
- Credentials never appear in the URL, sent by POST over HTTPS
- Opening the page over http: redirected to https
- Many wrong passwords on one account: lockout, throttle or CAPTCHA
- Login messages and response time look the same for known and unknown emails
- Sign-up screen shows "Email already taken": reveals which emails are registered (worth reporting as a risk)
- Session cookie flags: HttpOnly, Secure, SameSite
- Idle session expires
- Logout ends the session on the server too
- Page cannot be framed (clickjacking)

## Group 8: Accessibility

The product is about inclusive participation, so this group matters more than usual.

- Keyboard only: logical Tab order (email, password, eye icon, Forgot password, Sign In, sign-up links), Enter submits
- Focus ring visible on every control
- Eye icon reachable by keyboard and has an accessible name
- Screen reader: fields have labels, errors are announced and tied to their field
- Colour contrast on the pink links, the Sign In button label and the small floating labels
- Zoom 200% and 400%: nothing clipped, no sideways scroll
- Page title says what the page is
- Caps Lock warning in the password field (nice to have)

## Group 9: Devices and browsers

- Desktop (1920x1080) and laptop (1366x768): layout as in the screenshot, hero left and form right
- Tablet, portrait and landscape: form stays usable, hero scales or collapses
- Mobile (375 and 360 wide): single column, no sideways scroll, tap targets large enough
- Rotate the phone with data typed: values kept
- On-screen keyboard does not cover Sign In, email field shows the email keyboard
- Chrome, Firefox, Safari, Edge: same behavior
- Chrome on Android, Safari on iOS: autofill and password manager work
- Page load time on broadband and on 4G

## Group 10: End-to-end journeys (several steps in one flow)

Flows where one step depends on the one before. Each step carries its own check, so a failure points to a step.

- Daily use: log in, refresh, log out, press Back, log in again
- Forgot password: request link, open email, set new password, old password rejected, new one works
- Locked out and recovered: wrong passwords until lockout, reset password, log in
- Mistakes then success: empty submit, wrong password, corrected input (errors clear each time)
- Phone journey: log in in portrait, rotate, log out
- Two tabs: log in, log out in the second tab, act in the first
- Offline then back: submit offline (error), reconnect, retry works
