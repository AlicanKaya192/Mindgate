# Trigger measurement: expert-quality

Method: each request is read against the `description` text of the skills (`skill-writing` § Test, step 4). This measurement serves to correct the description; it does not prove loading in a real session.

| # | Request | Should trigger | Expected skill | Result |
|---|---|---|---|---|
| 1 | Do a quality check on my portfolio site before release | yes | expert-quality | correct ("do a quality check", "is it ready to release") |
| 2 | Does this CLI tool work properly, look for bugs | yes | expert-quality | correct ("does it work properly", "are there bugs") |
| 3 | Is any content missing from the README | yes | expert-quality | correct ("is content missing") |
| 4 | Is my package ready to release before it goes to PyPI | yes | expert-quality (with the auditor's release mode alongside) | correct ("is it ready to release") |
| 5 | Test my game from start to end, is anything jarring | yes | expert-quality, with expert-game alongside | correct ("is anything jarring", "game") |
| 6 | Does the filter feature I added fit its purpose | yes | expert-quality | correct ("does the feature fit its purpose") |
| 7 | Try the edge cases in the app by exploring | yes | expert-quality | correct ("exploratory testing", "heuristic edge cases") |
| 8 | Review the code of this PR line by line | no | review-method (reviewer) | correct (the description says "not for reviewing a code diff line by line") |
| 9 | Write tests for this function | no | test-writing | correct (the description says "not for writing tests") |
| 10 | Check the spelling of the README | no | expert-language | correct (spell checking is not this pack's job) |
| 11 | Check before I push | unclear | auditor release mode | edge: quality-control can also be called "before release"; the rule and secret check before a push belongs to the auditor |
| 12 | The page design is bad, redesign it | no | expert-design | correct (design production, not an audit) |
| 13 | Find the root cause of this error | no | debugging | correct |
| 14 | Is the license of the font I use suitable | no | expert-legal | correct (legal is a separate pack) |

Date: 2026-12-08

Result: 13/13 correct, 1 edge case (11). No request was put to a scout.
