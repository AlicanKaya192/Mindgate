# Exploratory testing: tours, edge cases, judgment criteria

Source idea: mahdavipanah/exploratory-testing-skill (MIT; the method rests on Hendrickson and Whittaker, the books were not read). Read on 8 December 2026, in our own words.

## Charter
"Explore <feature> against <risk> with <tour>." 2–5 charters, in order of likelihood × impact. At the end of each charter: what worked, what is unknown.

## Tours (one per charter)
| Tour | What is done | Can an agent without a browser do it |
|---|---|---|
| Guidebook | Try every claim in the documentation (README, help, interface text) in order | Yes (CLI, documents); for the web, the center |
| Most valuable flow | Walk the main flow, the reason the user uses the product, from start to end | CLI yes; web the center |
| Follow the data | Track one piece of data from input to output (save → open → export → undo) | Mostly yes |
| Bad input | Give invalid, empty, very long, wrongly formatted input | Yes |
| Obsessive | Do the same action again and again, back to back | CLI yes; web the center |
| Saboteur | Remove a dependency, a file, the network, a permission | Partly (missing file, read-only folder) |
| Back alley | Go through the least used features | Yes |
| Garbage collector | Open every screen/command once, in order | Yes |

## Heuristic edge cases
- **Count:** 0, 1, many; the page limit and +1; an empty list.
- **Size and format:** the length limit and +1; silent truncation; different formats of the same data (date, upper/lower case, leading/trailing spaces, encoding); a broken format.
- **Characters:** non-ASCII letters, emoji, an apostrophe, a long name, the Turkish `İ ı` (case conversion and sorting), right-to-left text.
- **Time:** interrupting an operation halfway (Ctrl-C, a dropped network), a half-written record, time zones, day/month boundaries.
- **Browser (done by the center):** back/forward/reload (also while saving), the same record in two tabs, double submit by double click and Enter, opening a deep link directly, a dropped session, pasting, a narrow window and 200% zoom, keyboard only.
- **State:** a state × event table; fire an event in the wrong state or twice.
- **Environment:** a clean install, a missing configuration file, a read-only folder, a path with spaces and non-ASCII characters.

## Judgment criteria (wrong according to what?)
| Criterion | Question |
|---|---|
| Claim | Does the README, the help text or the interface say this? |
| Purpose | What does the user use this product for; does this behavior serve that purpose? |
| Consistency within the product | Does the same thing behave differently elsewhere in the same product? |
| User expectation | What would a reasonable user expect? |
| Standard | Does it go against a platform, language or industry habit (e.g. exit codes, shortcuts)? |
| Comparable products | What do common tools that do the same job do? |
| History | What did the previous version do; was the change deliberate? |
| Explainability | Can you explain the behavior? If you cannot, it is an open question. |
