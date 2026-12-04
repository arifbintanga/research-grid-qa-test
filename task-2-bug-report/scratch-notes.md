# Task 2: Scratch Notes (Community Group Conditions search)

## Group 1: Text and spelling

- Count label reads "8 Condtions" (typo)
- Other Names of "mental health" contains what looks like "mental heath" (missing l), to confirm on a zoomed view
- The count does not say what it counts (all conditions, or the matches for "mental")
- All names are lower case, including acronyms (fsgs, dcd, pdd). Intended style?

## Group 2: Search behavior and results

- "mental" also matches inside other words (seg**mental**, develop**mental**). What is the intended match rule? Risk: a kidney condition shows up in a mental health search
- Does search cover the name only, or Other Names as well? The "mental health" row matches through its alias "mental"
- Results look ordered by Created At, oldest first. Should relevance decide the order?
- Header says 8, only 6 rows are visible and the 7th is cut off. Do all 8 load, and is there pagination?
- Enter key submits the search, empty search, and a search with no results

## Group 3: Table data

- Parent Names shows "psychiatric" for mental health and mental trauma, and nothing for perinatal mental health and pervasive developmental disorder
- Pervasive developmental disorder has two Therapeutic Areas (mental health, psychiatry), the related rows have one
- Member counts per group look uneven. FSGS has 8,446,446 members in 60 groups (about 140,000 each), pervasive developmental disorder about 263,000 each, most others about 10,000 each. Question for the data owner: how are members counted, and are they de-duplicated?
- "mental health" lists its own name and the fragment "mental" as Other Names
- FSGS (a kidney condition) is tagged only "rare diseases". Is a kidney-related area (nephrology or renal) expected?
- Most Symptoms, Parent Names and Non-Therapeutic Areas are empty ("--"). Incomplete data, or expected?
- Near-duplicate aliases ("mental disorder" and "mental disorders")

## Group 4: Layout and formatting

- Space before commas in lists ("mental , mental disorder , ...")
- The red delete button drops onto a second line under the other two buttons in every row
- Large numbers without thousands separators (86368470)
- "Created At" breaks mid-value ("8:05:07 / PM")
- No time zone shown in "Created At"
- The first row grows very tall because of its long Other Names list

## Group 5: Controls and actions (user experience)

- Does delete ask for confirmation? It sits directly under edit, close together. Without confirmation this is a data loss risk
- The "Download Excel" icon looks like a copy icon, not a download icon (does not match its function)
- The select-all checkbox in the header looks faded while the row checkboxes look active
- Checkboxes are shown, but no bulk action is visible. What are they for?
- Does "Download Excel" export all matches or only the visible page?
- Action buttons are icon only, with no label or visible tooltip

## Group 6: Search usability

- The search box has no placeholder and no label, so it is not clear what is searched
- No clear (x) or reset to return to the full list
- The search box is narrow and its text is clipped
- No sort arrows on the column headers
- Empty state message when nothing matches

## Group 7: Accessibility

- Contrast of the grey table text on the light grey background, and of the pale red delete button
- Icon-only buttons have accessible names (view, edit, delete)
- Keyboard use: Tab order, search by keyboard, checkboxes have labels
- Actions are told apart by colour and icon only, so a text tooltip would help
