# Research Grid: Software QA, Phase 1 Test

Work plan for the Software Quality Assurance Phase 1 test (Inclusive web application). This README describes how the work is approached, and the repository is built in the same order.

## Following the journey

The repository is meant to be read as a story, not only as a final result. Each step of the approach below is committed on its own, so the full journey can be followed in the commit history:

1. The first commit contains this plan, before any deliverable exists.
2. Each later commit adds one deliverable (Task 1, then Task 2), with a message that names the step.
3. The commit list (the "Commits" link on the repository's main page) shows the steps in order. Opening any commit shows exactly what was added at that point.

The final state of the files is the result, and the history shows how it was reached.

**Estimated effort:** 3 to 6 hours

## Scope

| Task | Goal |
|---|---|
| Task 1 | Test cases for the Inclusive login screen, covering all user flows and at least 2 edge cases |
| Task 2 | Bugs and inconsistencies in the health condition search screen, categorized by type and rated minor or major |

## Approach

### Step 1: Understand the material
1. The test brief and the supplied screenshots are read in full.
2. Every visible element, state and message on each screen is listed (fields, buttons, links, validation text, disabled states, navigation).
3. Unclear points are written down as assumptions or questions, so expected results are never guessed silently.

### Step 2: Task 1, test case design
1. User flows are identified from the screens: sign in, forgot and reset password, and the entry points to sign up.
2. Test areas are defined for each flow, for example functional, field validation, password visibility, security, navigation, accessibility, responsive behavior, browser compatibility and performance.
3. Each area is covered with positive, negative and edge scenarios.
4. Every test case is written with an ID, type, priority, steps and expected result.
5. Edge cases are marked clearly, with at least 2 included as required.
6. Test data is prepared with placeholder accounts only. No real credentials are used.

### Step 3: Task 2, bug hunt
1. The search screen is inspected systematically, one area at a time: search behavior and results, data content, layout, usability, spelling and accessibility.
2. Data is cross-checked for consistency between rows and columns.
3. Each finding is recorded with an ID, a description of what is observed and the expected behavior.
4. Findings are grouped by bug type.
5. Severity is assigned using a stated definition of major and minor.
6. Each finding is marked as confirmed (visible in the evidence) or suspected (needs verification in the live system).

### Step 4: Review
1. Every test case and bug is re-read for clarity, duplicates and wrong expectations.
2. Spelling, formatting and numbering are checked.
3. Coverage is compared against the screens to find anything missed.

### Step 5: Submission
1. Work is committed in small, separate steps: Task 1, Task 2 and README.
2. The repository is made public.
3. The repository link is sent to Research Grid before the deadline.

## Assumptions and limitations

- No live environment or credentials were supplied, so test cases are designed from the screenshots and the user story, and are not executed.
- Expected results that depend on product rules are labeled as assumptions.
- The screenshots from the brief are not copied into this repository because they are Research Grid's material.
