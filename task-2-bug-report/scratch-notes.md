# Task 2: Scratch Notes (Community Group Conditions search)

## Group 1: Text and spelling

- Count label reads "8 Condtions" (typo)
- Other Names of "mental health" contains "mental heath" (missing l)
- The count does not say what it counts (all conditions, or the matches for "mental")
- All names are lower case, including acronyms (fsgs, dcd, pdd). Intended style?

## Group 2: Search behavior and results

- "mental" also matches inside other words (seg**mental**, develop**mental**). What is the intended match rule? Risk: a kidney condition shows up in a mental health search
- Does search cover the name only, or Other Names as well? Other Names also contain the term, including short entries such as "mental"
- Is sorting expected on this table? Rows look ordered by Created At, oldest first, and no column shows sort controls. Should all columns be sortable, or only some, and what should the default order be?
- Header says 8. Six rows show and the sixth is cut off at the bottom of the screenshot. Do all 8 load, and is there pagination?
- Enter key submits the search, empty search, and a search with no results

## Group 3: Table data

- Are Therapeutic Areas and Parent Names meant to be applied consistently across related conditions? Mental health and mental trauma have the parent "psychiatric", perinatal mental health and pervasive developmental disorder have none, and pervasive developmental disorder has two Therapeutic Areas where related rows have one
- Does "Community Group Members" count unique people or total memberships? The screen does not say
- FSGS (a kidney condition) is tagged only "rare diseases". Is a kidney-related area (nephrology or renal) expected?
- Most Symptoms, Parent Names and Non-Therapeutic Areas are empty ("--"). Incomplete data, or expected?
- Near-duplicate aliases ("mental disorder" and "mental disorders")

## Group 4: Layout and formatting

- Space before commas in lists ("mental , mental disorder , ...")
- Action buttons wrap unevenly: view and edit sit on one line, delete drops alone onto a second line under view, in every row
- Large numbers without thousands separators (86368470)
- "Created At" breaks mid-value ("8:05:07 / PM")
- Is "Created At" meant to be shown in this table, and in which time zone? No zone is shown

## Group 5: Controls and actions (user experience)

- Does delete ask for confirmation? It sits right under the view button and next to edit. Without confirmation this is a data loss risk
- The "Download Excel" icon looks like a copy icon, not a download icon (does not match its function)
- The select-all checkbox in the header looks faded while the row checkboxes look active
- Checkboxes are shown, but no bulk action is visible. What are they for?
- Does "Download Excel" export all matches or only the visible page?
- Action buttons are icon only, with no label or visible tooltip

## Group 6: Search usability

- The search box has no placeholder and no label, so it is not clear what is searched
- No clear (x) or reset to return to the full list
- Empty state message when nothing matches

## Group 7: Accessibility

- Contrast of the grey table text on the light grey background, and of the pale red delete button
- Icon-only buttons have accessible names (view, edit, delete)
- Keyboard use: Tab order, search by keyboard, checkboxes have labels
- Actions are told apart by colour and icon only, so a text tooltip would help
