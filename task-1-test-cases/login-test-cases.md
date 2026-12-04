# Task 1: Test Cases for the Inclusive Login Screen

**Application:** Inclusive (r.grid), web application  
**Screen in scope:** Sign In, with the Reset Password flow it links to. Based on the screenshots in the test brief (not copied into this repo).  
**Status of all cases:** Designed, not yet executed. No live environment or credentials were supplied. Items marked *Assumption* depend on product rules to confirm.

Built from [`scenario-outline.md`](scenario-outline.md). The same cases and journeys are also available as a workbook, [`task-1-test-cases.xlsx`](task-1-test-cases.xlsx).

## Legend

| Field | Values |
|---|---|
| Type | **Positive** expected to work, **Negative** expected to be rejected, **Edge** unusual or boundary |
| Priority | **High**, **Medium**, **Low** |
| Suite | **Smoke** quick check of the core, **Regression** full run |

## Happy path

| ID | Scenario | Preconditions | Steps | Test data | Expected result | Type | Priority | Suite | Notes |
|---|---|---|---|---|---|---|---|---|---|
| HP-01 | Login with valid credentials | Registered, active, verified account | 1. Open Sign In. 2. Enter email. 3. Enter password. 4. Click Sign In. | Valid account | User is authenticated and lands on the dashboard for their role. No error shown. | Positive | High | Smoke |  |
| HP-02 | Email is not case-sensitive | Valid account exists | 1. Enter the email in mixed case. 2. Enter the valid password. 3. Click Sign In. | Valid.User@Example.com | Login succeeds. | Positive | Medium | Regression | Assumption: email is case-insensitive. |
| HP-03 | Stray spaces around the email | Valid account exists | 1. Enter the email with leading and trailing spaces. 2. Enter the valid password. 3. Click Sign In. | ' valid.user@example.com ' | Spaces are trimmed and login succeeds, or a clear message is shown. Never a raw server error. | Positive | Medium | Regression |  |
| HP-04 | Session persists after refresh | User is logged in | 1. Press F5 on the dashboard. | - | User stays logged in. | Positive | Medium | Regression |  |
| HP-05 | Logout ends the session | User is logged in | 1. Log out. 2. Press the browser Back button. | - | User returns to Sign In. Protected pages are not reachable. | Positive | High | Smoke |  |
| HP-06 | Browser autofill or password manager | Saved credentials in browser | 1. Open Sign In. 2. Let the browser fill both fields. 3. Click Sign In. | Saved valid account | Fields populate, the autofill highlight does not hide the text, login works. | Positive | Low | Regression | Autofill highlight is visible in the brief screenshot. |
| HP-07 | Redirect to the requested page after login | User is logged out | 1. Open a protected URL. 2. Log in at the Sign In page. | Valid account | User lands on the originally requested page. | Positive | Medium | Regression | Assumption. |

## Links and buttons

| ID | Scenario | Preconditions | Steps | Test data | Expected result | Type | Priority | Suite | Notes |
|---|---|---|---|---|---|---|---|---|---|
| LK-01 | Forgot password link | On Sign In | 1. Click 'Forgot password?'. | - | Reset Password page opens. | Positive | High | Smoke |  |
| LK-02 | Sign up as participant link | On Sign In | 1. Click 'participant'. | - | Participant sign-up page opens. | Positive | High | Smoke |  |
| LK-03 | Sign up as organization link | On Sign In | 1. Click 'organization'. | - | Organization sign-up page opens. | Positive | Medium | Regression | Destination screen is not in the brief. Only the navigation is checked. |
| LK-04 | Eye icon shows and hides the password | Password typed | 1. Click the eye icon. 2. Click it again. | Any password | Password is shown, then masked again. | Positive | Medium | Smoke |  |
| LK-05 | Header Home link and logo | On Sign In | 1. Click Home. 2. Return and click the logo. | - | Each opens the Inclusive home page. | Positive | Medium | Regression |  |
| LK-06 | Go to TrialEngine button | On Sign In | 1. Click 'Go to TrialEngine'. | - | TrialEngine opens, in a consistent way (same or new tab). | Positive | Medium | Regression |  |
| LK-07 | Footer social icons | On Sign In | 1. Click Facebook, LinkedIn, Instagram and Medium icons. | - | Each opens the correct profile in a new tab with rel=noopener. | Positive | Low | Regression |  |

## Validation

| ID | Scenario | Preconditions | Steps | Test data | Expected result | Type | Priority | Suite | Notes |
|---|---|---|---|---|---|---|---|---|---|
| VAL-01 | Both fields empty | On Sign In | 1. Leave both fields empty. 2. Click Sign In. | - | Submission blocked. Each field shows a required message. | Negative | High | Smoke |  |
| VAL-02 | Only email filled | On Sign In | 1. Enter an email only. 2. Click Sign In. | valid.user@example.com | Password-required message. | Negative | High | Regression |  |
| VAL-03 | Only password filled | On Sign In | 1. Enter a password only. 2. Click Sign In. | ValidPass#2026 | Email-required message. | Negative | High | Regression |  |
| VAL-04 | Password made of spaces | On Sign In | 1. Enter a valid email. 2. Enter 5 spaces as password. 3. Click Sign In. | 5 spaces | Treated as empty or invalid. Not accepted. | Negative | Medium | Regression |  |
| VAL-05 | Wrong password, valid email | Valid account exists | 1. Enter the valid email. 2. Enter a wrong password. 3. Click Sign In. | WrongPass#1 | Generic 'invalid email or password' message. User stays on the page. | Negative | High | Smoke |  |
| VAL-06 | Password in the wrong case | Valid account exists | 1. Enter the valid email. 2. Enter the password in lower case. 3. Click Sign In. | validpass#2026 | Rejected. Password is case-sensitive. | Negative | High | Regression |  |
| VAL-07 | Unregistered email | - | 1. Enter an unregistered email and any password. 2. Click Sign In. | nobody.registered@example.com | Same generic message as VAL-05. It must not reveal which part was wrong. | Negative | High | Regression |  |
| VAL-08 | Account not verified | Registered, email not confirmed | 1. Log in with the unverified account. | unverified.user@example.com | Clear message that the email must be verified, ideally with a resend option. | Negative | Medium | Regression | Assumption. |
| VAL-09 | Account locked or disabled | Locked account exists | 1. Log in with the locked account. | locked.user@example.com | Clear, safe message. Login blocked. | Negative | Medium | Regression |  |
| VAL-10 | Invalid email formats (data-driven) | On Sign In | 1. Enter each email from the Test Data sheet, table 'Invalid emails'. 2. Enter any password. 3. Click Sign In. | See Test Data: invalid emails | Each is rejected with a format error, or a generic invalid-credentials message. No crash. | Negative | Medium | Regression | One case, several inputs. |
| VAL-11 | Valid but unusual emails (data-driven) | Accounts exist for each address | 1. Log in with each email from the Test Data sheet, table 'Unusual valid emails'. | See Test Data: unusual valid emails | Each address is accepted. | Positive | Medium | Regression |  |
| VAL-12 | Error clears after correction | An error is showing | 1. Correct the field value. | - | The error clears or updates. | Positive | Low | Regression |  |
| VAL-13 | Error appears next to its field | - | 1. Trigger an error on each field. | - | The message appears next to the field it belongs to. | Positive | Low | Regression |  |

## Password field

| ID | Scenario | Preconditions | Steps | Test data | Expected result | Type | Priority | Suite | Notes |
|---|---|---|---|---|---|---|---|---|---|
| PWD-01 | Masked by default | On Sign In | 1. Type in the password field. | Any password | Characters appear as dots. | Positive | High | Smoke |  |
| PWD-02 | Toggle keeps value and focus | Password typed | 1. Click the eye icon. 2. Keep typing. | Any password | Value is unchanged and focus stays in the field. | Positive | Medium | Regression |  |
| PWD-03 | State after a failed login | Reveal is on | 1. Show the password. 2. Submit a wrong password. | WrongPass#1 | Field is masked again, or the state is consistent. | Edge | Low | Regression |  |
| PWD-04 | Copy from masked field | Password typed | 1. Select the masked text. 2. Press Ctrl+C. 3. Paste elsewhere. | Any password | Clipboard is empty or the plain password is not exposed. | Negative | Medium | Regression | Assumption. |
| PWD-05 | Field attributes for password managers | - | 1. Inspect the fields. | - | autocomplete is username and current-password. | Positive | Low | Regression |  |

## Forgot / reset password

| ID | Scenario | Preconditions | Steps | Test data | Expected result | Type | Priority | Suite | Notes |
|---|---|---|---|---|---|---|---|---|---|
| RST-01 | Reset button disabled while email is empty | On Reset Password | 1. Leave the email empty. | - | 'Reset password' button is disabled. | Positive | High | Smoke |  |
| RST-02 | Button enables with a valid email | On Reset Password | 1. Enter a valid email. | valid.user@example.com | Button becomes enabled. | Positive | High | Regression |  |
| RST-03 | Reset for a registered email | Valid account exists | 1. Enter the email. 2. Click 'Reset password'. | valid.user@example.com | Confirmation shown. Email arrives with a working link. | Positive | High | Smoke |  |
| RST-04 | Reset for an unregistered email | - | 1. Enter an unregistered email. 2. Click 'Reset password'. | nobody.registered@example.com | Same confirmation as RST-03, no hint whether the account exists. | Negative | High | Regression |  |
| RST-05 | Invalid email format on reset | On Reset Password | 1. Enter 'abc'. | abc | Inline error. Button stays disabled. | Negative | Medium | Regression |  |
| RST-06 | Back to Sign In | On Reset Password | 1. Click 'Sign in' in 'Remembered it?'. | - | Sign In page opens. | Positive | Medium | Regression |  |
| RST-07 | Link expiry | Reset link older than its limit | 1. Open the expired link. | - | Link rejected with a clear message and a way to request a new one. | Negative | Medium | Regression |  |
| RST-08 | Link is single-use | Link already used | 1. Open the same link again. | - | Second use is rejected. | Negative | Medium | Regression |  |
| RST-09 | Old password stops working | Password was reset | 1. Log in with the old password. 2. Log in with the new password. | Old and new password | Old is rejected, new works. | Negative | High | Regression |  |
| RST-10 | Many reset requests | - | 1. Request a reset 10 times quickly. | valid.user@example.com | Requests are rate limited. No flood of emails. | Edge | Medium | Regression | Assumption. |

## Edge cases

| ID | Scenario | Preconditions | Steps | Test data | Expected result | Type | Priority | Suite | Notes |
|---|---|---|---|---|---|---|---|---|---|
| EDG-01 | Very long email | On Sign In | 1. Paste a 256-character email. 2. Click Sign In. | 256-character email | Validation error or field limit. No layout break, no server error. | Edge | High | Regression |  |
| EDG-02 | Very long password | On Sign In | 1. Paste a 1,000-character password. 2. Click Sign In. | 1,000-character password | Rejected cleanly. No timeout or server error. | Edge | High | Regression |  |
| EDG-03 | Unicode and emoji | On Sign In | 1. Enter unicode text in email and password. | 用户@example.com, pass🙂 | Handled safely and consistently. | Edge | Medium | Regression |  |
| EDG-04 | Paste with trailing newline or tab | On Sign In | 1. Paste credentials that end with a newline or tab. | Valid account + newline | Whitespace is stripped and login works, or a clear message shows. | Edge | Medium | Regression |  |
| EDG-05 | Double-click Sign In | Valid data entered | 1. Double-click Sign In quickly. | Valid account | Only one request goes through. No duplicate session or error. | Edge | High | Regression | Required edge case. |
| EDG-06 | Network lost while submitting | Valid data entered | 1. Go offline. 2. Click Sign In. | Valid account | Friendly connection error. Data kept. Button usable again. | Edge | Medium | Regression |  |
| EDG-07 | Very slow network | Throttled to slow 3G | 1. Click Sign In. | Valid account | Loading state shown. No double submit. | Edge | Medium | Regression |  |
| EDG-08 | Server error | Server returns 500 or 503 | 1. Click Sign In. | Valid account | Friendly message. No stack trace. | Edge | Medium | Regression |  |
| EDG-09 | Logged out in another tab | Logged in in two tabs | 1. Log out in tab B. 2. Use tab A. | - | Tab A is sent to Sign In. | Edge | Medium | Regression | Required edge case. |
| EDG-10 | Cookies disabled | Cookies blocked | 1. Try to log in. | Valid account | Clear message or graceful failure. | Edge | Low | Regression |  |
| EDG-11 | Same account on two browsers | - | 1. Log in on browser A. 2. Log in on browser B. | Valid account | Follows the product rule (both allowed or older one ended). Nothing breaks. | Edge | Low | Regression |  |

## Security

| ID | Scenario | Preconditions | Steps | Test data | Expected result | Type | Priority | Suite | Notes |
|---|---|---|---|---|---|---|---|---|---|
| SEC-01 | SQL injection text | On Sign In | 1. Enter each value from the Test Data sheet, table 'Injection strings', in email and in password. | See Test Data: injection strings | Login rejected. No database error shown. No bypass. | Negative | High | Regression |  |
| SEC-02 | Script text in the email field | On Sign In | 1. Enter the script string. 2. Click Sign In. | <script>alert(1)</script> | Script never runs. Output is encoded if echoed back. | Negative | High | Regression |  |
| SEC-03 | Credentials not in the URL | - | 1. Submit the form. 2. Check URL, history and the network call. | Valid account | No credentials in the URL. Request is a POST over HTTPS. | Negative | High | Smoke |  |
| SEC-04 | HTTP redirects to HTTPS | - | 1. Open the page over http://. | - | Redirected to https. | Negative | High | Regression |  |
| SEC-05 | Brute force protection | Valid account exists | 1. Submit 10 to 20 wrong passwords in a row. | WrongPass#n | Lockout, throttle or CAPTCHA applies, with a clear message. | Negative | High | Regression | Assumption. |
| SEC-06 | No account enumeration | - | 1. Compare the message and response time for a known email with a wrong password and for an unknown email. | Known and unknown email | Messages and timing are indistinguishable. | Negative | High | Regression | The sign-up screen shows 'Email already taken', which does reveal registered emails. |
| SEC-07 | Session cookie flags | Logged in | 1. Inspect the cookies. | - | HttpOnly, Secure and SameSite are set. | Negative | Medium | Regression |  |
| SEC-08 | Idle session expires | Logged in | 1. Stay idle past the timeout. 2. Click something. | - | Session expired. User sent to Sign In. | Negative | Medium | Regression |  |
| SEC-09 | Logout ends the server session | Logged in | 1. Log out. 2. Replay an old authenticated request. | - | Request is rejected (401). | Negative | Medium | Regression |  |
| SEC-10 | Clickjacking protection | - | 1. Try to embed the page in an iframe. | - | Blocked by X-Frame-Options or CSP frame-ancestors. | Negative | Low | Regression |  |

## Accessibility

| ID | Scenario | Preconditions | Steps | Test data | Expected result | Type | Priority | Suite | Notes |
|---|---|---|---|---|---|---|---|---|---|
| ACC-01 | Keyboard-only login | On Sign In | 1. Use only Tab, Shift+Tab, Enter and Space to log in. | Valid account | Tab order: email, password, eye icon, Forgot password, Sign In, sign-up links. Enter submits the form. | Positive | High | Smoke | Includes submit with the Enter key. |
| ACC-02 | Visible focus | - | 1. Tab through every control. | - | A clear focus ring shows on each control. | Positive | High | Regression |  |
| ACC-03 | Eye icon by keyboard | Password typed | 1. Tab to the eye icon. 2. Press Enter or Space. | - | Toggle works. The icon has an accessible name such as 'Show password'. | Positive | Medium | Regression |  |
| ACC-04 | Screen reader labels and errors | Screen reader on | 1. Move through the form. 2. Trigger an error. | - | Fields have labels. Errors are announced and linked to their field. | Positive | High | Regression |  |
| ACC-05 | Colour contrast | - | 1. Measure the pink links, the Sign In label and the small floating labels. | - | Text contrast is at least 4.5:1 (WCAG 2.1 AA). | Positive | Medium | Regression | Small labels and disabled buttons are the likely failures. |
| ACC-06 | Zoom 200% and 400% | - | 1. Zoom the browser. | - | Nothing is clipped. No sideways scroll. | Positive | Medium | Regression |  |
| ACC-07 | Page title | - | 1. Read the tab title. | - | The title says what the page is, for example 'Sign in \| Inclusive'. | Positive | Low | Regression |  |
| ACC-08 | Caps Lock warning | - | 1. Focus the password field with Caps Lock on. | - | A warning is shown. | Positive | Low | Regression | Nice to have. |

## Devices and browsers

| ID | Scenario | Preconditions | Steps | Test data | Expected result | Type | Priority | Suite | Notes |
|---|---|---|---|---|---|---|---|---|---|
| DEV-01 | Desktop and laptop | 1920x1080 and 1366x768 | 1. Open Sign In. | - | Layout as in the screenshot: hero left, form right. Nothing overlaps. | Positive | High | Smoke |  |
| DEV-02 | Tablet | 768x1024 and 1024x768 | 1. Open Sign In in portrait and landscape. | - | Form is usable and centred. Hero scales or collapses. | Positive | High | Regression |  |
| DEV-03 | Mobile | 375x812 and 360x640 | 1. Open Sign In. | - | Single column. No sideways scroll. Tap targets are at least 44px. | Positive | High | Smoke |  |
| DEV-04 | Rotate with data typed | Mobile, fields filled | 1. Rotate the device. | - | Values are kept and the layout adapts. | Edge | Medium | Regression |  |
| DEV-05 | On-screen keyboard | Mobile | 1. Focus each field. | - | Keyboard does not cover Sign In. The email field shows the email keyboard. | Positive | Medium | Regression |  |
| DEV-06 | Desktop browsers | - | 1. Repeat HP-01 in Chrome, Firefox, Safari and Edge (latest and previous). | Valid account | Same behavior in all. | Positive | High | Smoke |  |
| DEV-07 | Mobile browsers | - | 1. Repeat HP-01 in Chrome on Android and Safari on iOS. | Valid account | Same behavior. Autofill and password manager work. | Positive | Medium | Regression |  |
| DEV-08 | Page load time | Broadband and 4G | 1. Load Sign In and time it. | - | Form is usable in about 3 seconds. The background image does not block it. | Positive | Medium | Regression | Assumption. |

## End-to-end journeys

Several steps in one flow, with a check after every step so a failure points to the step that broke.

### E2E-01: Daily use (High, Smoke)

| Step | Action | Checkpoint |
|---|---|---|
| 1 | Log in with a valid account | Dashboard opens |
| 2 | Refresh the page | Still logged in |
| 3 | Log out | Sign In page opens |
| 4 | Press the browser Back button | Protected page is not shown |
| 5 | Log in again | Dashboard opens |

### E2E-02: Forgot password and recover (High, Smoke)

| Step | Action | Checkpoint |
|---|---|---|
| 1 | Click 'Forgot password?' | Reset Password page opens, button disabled |
| 2 | Enter the registered email, click 'Reset password' | Confirmation shown |
| 3 | Open the email and follow the link | Set-new-password page opens |
| 4 | Set a new valid password | Success message |
| 5 | Log in with the old password | Rejected |
| 6 | Log in with the new password | Dashboard opens |

### E2E-03: Locked out and recovered (High, Regression)

| Step | Action | Checkpoint |
|---|---|---|
| 1 | Enter wrong passwords until the limit is reached | Lockout, throttle or CAPTCHA message |
| 2 | Log in with the correct password while locked | Still blocked, safe message |
| 3 | Reset the password | Reset succeeds |
| 4 | Log in with the new password | Dashboard opens (or lockout rule is explained) |

### E2E-04: Mistakes, then success (Medium, Regression)

| Step | Action | Checkpoint |
|---|---|---|
| 1 | Click Sign In with empty fields | Required messages on both fields |
| 2 | Enter email only | Password-required message, email message gone |
| 3 | Enter a wrong password | Generic invalid-credentials message |
| 4 | Enter the correct password | Errors clear, dashboard opens |

### E2E-05: Phone journey (Medium, Regression)

| Step | Action | Checkpoint |
|---|---|---|
| 1 | Open Sign In on a phone in portrait | Single-column layout |
| 2 | Type the email, rotate the phone | Value kept |
| 3 | Type the password, tap Sign In | Dashboard opens, no keyboard overlap |
| 4 | Log out | Sign In page opens |

### E2E-06: Two tabs (Medium, Regression)

| Step | Action | Checkpoint |
|---|---|---|
| 1 | Log in in tab A | Dashboard opens |
| 2 | Open the site in tab B | Logged in as well |
| 3 | Log out in tab B | Sign In page opens in B |
| 4 | Click something in tab A | Tab A is sent to Sign In |

### E2E-07: Offline, then back (Medium, Regression)

| Step | Action | Checkpoint |
|---|---|---|
| 1 | Go offline, enter valid credentials, click Sign In | Friendly connection error, data kept |
| 2 | Reconnect | Button usable again |
| 3 | Click Sign In again | Dashboard opens, one session only |

## Test data

### Accounts

| Name | Email | Password | State |
|---|---|---|---|
| Valid account | valid.user@example.com | ValidPass#2026 | Registered, active, verified |
| Unverified account | unverified.user@example.com | (any) | Registered, email not confirmed |
| Locked account | locked.user@example.com | (any) | Locked or disabled |
| Unregistered email | nobody.registered@example.com | (any) | Does not exist |

### Invalid emails

| Value | Note |
|---|---|
| `userexample.com` | No @ sign |
| `user@` | Nothing after @ |
| `us er@example.com` | Space inside |
| `user@@example.com` | Double @ |
| `user@example` | No domain ending (accepted or rejected, but consistently) |

### Unusual valid emails

| Value | Note |
|---|---|
| `user+tag@example.com` | Plus addressing |
| `o'brien@example.com` | Apostrophe |
| `first.last@sub.example.co.uk` | Subdomain and dots |

### Injection strings

| Value | Note |
|---|---|
| `' OR '1'='1' --` | SQL injection |
| `' OR 1=1 --` | SQL injection |
| `<script>alert(1)</script>` | Script injection |
