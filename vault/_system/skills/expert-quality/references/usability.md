# Usability: Nielsen's principles and WCAG 2.2 manual checks

The measurable accessibility and visual rules are in `expert-design` → `references/audit.md` (the T rules); here only what is not there.

## Nielsen's 10 usability heuristics
Source: nngroup.com "10 Usability Heuristics" (first 1994, last revised 30 January 2024).
| # | Principle | Audit question |
|---|---|---|
| 1 | Visibility of system status | Does feedback follow every action; is progress shown in a long operation? |
| 2 | Match with the real world | Are labels in the user's language, is the order natural? |
| 3 | User control and freedom | Does every flow have exit, cancel and undo? |
| 4 | Consistency and standards | Does the same action have the same name everywhere? |
| 5 | Error prevention | Is there a confirmation on a destructive action, a block on invalid input? |
| 6 | Recognition rather than recall | Does the user have to remember the previous screen? |
| 7 | Flexibility and efficiency | Shortcuts for frequent users, a simple path for beginners? |
| 8 | Aesthetic and minimalist design | Does every element compete with the main information? |
| 9 | Recognizing and recovering from errors | Does the error message state the problem and the solution in plain words? |
| 10 | Help and documentation | Is help searchable and focused on the task? |

**Severity:** the NN/g scale 0–4, from cosmetic to must be fixed before release; three factors: frequency, impact, persistence (nngroup.com "How to Rate the Severity of Usability Problems"). The names of the middle steps were not read in this research. In the report they are mapped to our severity names: 4 → critical, 3 → high, 2 → medium, 1 → low.

## WCAG 2.2 manual checks (those that cannot be measured automatically)
Source: w3.org WCAG 2.2 "What's new" and the Understanding pages.
- [ ] **2.4.11 Focus not obscured (AA):** Tab to the bottom; does a sticky header, a cookie bar or a chat bubble fully cover the focused element?
- [ ] **2.5.7 Dragging movements (AA):** Does every action done by dragging have a single-click alternative?
- [ ] **3.2.6 Consistent help (A):** Is the help/contact link in the same place across pages?
- [ ] **3.3.7 Redundant entry (A):** Is the same information asked for a second time in the same process?
- [ ] **3.3.8 Accessible authentication (AA):** Does sign-in have a puzzle, a memory test or blocked pasting?
- [ ] **1.4.12 Text spacing (AA):** With line height 1.5×, spacing after paragraphs 2×, letters 0.12×, words 0.16×, is content lost?
- [ ] **1.4.10 Reflow (AA) exceptions:** Tables, maps, video, games and toolbars may need scrolling in two directions; do not count them as findings.
- [ ] **2.5.8 Target size (AA) exceptions:** It passes if a 24 px circle does not intersect another target, if there is an equivalent control, if it is inline in a sentence, if it is a browser control or if the presentation is essential.
- [ ] **2.1.1 and 2.4.3 Keyboard and focus order (A):** Can everything be reached without a mouse, and is the order logical?
