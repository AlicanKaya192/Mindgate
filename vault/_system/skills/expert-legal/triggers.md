# Trigger measurement: expert-legal

Method: each request is read against the `description` text of the skills (`skill-writing` § Test, step 4). It does not prove loading in a real session.

| # | Request | Should trigger | Expected skill | Result |
|---|---|---|---|---|
| 1 | My project has a GPL dependency, is that a problem for my MIT license | yes | expert-legal | correct ("license compliance", "GPL") |
| 2 | Can I embed this font in my game | yes | expert-legal | correct ("fonts", "third-party assets") |
| 3 | Do I need a cookie banner on my portfolio site | yes | expert-legal | correct ("do I need a cookie banner") |
| 4 | I added a contact form, do I need a privacy policy | yes | expert-legal | correct ("do I need a privacy policy") |
| 5 | Can I use a CC BY-NC dataset from Kaggle in my project | yes | expert-legal | correct ("datasets", "Creative Commons") |
| 6 | Do I have to tell users that my chatbot is an AI | yes | expert-legal | correct ("AI transparency") |
| 7 | How should I write the license field in pyproject.toml | yes | expert-legal | correct ("SPDX") |
| 8 | Is there a security hole on my site | no | expert-security | correct |
| 9 | Edit the README | no | expert-content | correct |
| 10 | Look for bugs in my app | no | expert-quality | correct |
| 11 | Do a quality check on my site before release | unclear | expert-quality (expert-legal if the legal category is chosen) | edge: the legal category depends on the center's choice |
| 12 | Do not save my personal information to the vault | no | rules #3, #18 | correct (a rule, not a skill) |

Date: 2026-12-08

Result: 11/11 correct, 1 edge case (11). No request was put to a scout.
