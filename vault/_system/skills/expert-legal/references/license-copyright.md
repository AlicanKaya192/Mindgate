# Licenses, copyright and third-party assets

This is not legal advice. Status column: R = read at its source on 8 December 2026; NV = not verified; I = our own inference.

## Project license and SPDX
| Check | How | Severity | Status | Source |
|---|---|---|---|---|
| LICENSE at the root | A `LICENSE*` file | High | I (the common view on the rights in unlicensed code was not read at its source) | choosealicense.com |
| License field matches LICENSE | The `pyproject.toml` `license` field is an SPDX expression (e.g. `MIT`, `GPL-3.0-or-later`, `MIT AND (Apache-2.0 OR BSD-2-Clause)`, `LicenseRef-…` for a custom one); the old table form (`file`/`text`) is deprecated | Medium | R | packaging.python.org writing-pyproject-toml |
| `license-files` | Globs relative to the root; each pattern must match at least one file; they go into the distribution archive | Medium | R | same |
| Old SPDX names | `GPL-3.0`, `AGPL-3.0` and the `+` operator are deprecated; `-only` / `-or-later` are used | Medium | R | spdx.org/licenses |

## Dependencies
| Check | How | Severity | Status | Source |
|---|---|---|---|---|
| License list | Python: `pip show <package>`, or `pip-licenses` if installed in the environment; Node: `package.json` + `npm ls` (a tool that needs installing only with permission) | High | I | — |
| MIT | The copyright and permission notice are kept in the distribution | High | R | opensource.org/license/mit |
| Apache-2.0 | A copy of the license; a change note in modified files; if the dependency has a NOTICE file, its content is carried over | High | R | opensource.org/license/apache-2-0 |
| GPL-3.0 | The whole work combined and distributed becomes GPL-3.0 (5c); if object code is distributed, the source is offered (6). Risk of a GPL dependency in an MIT project | Critical | R | opensource.org/licenses/gpl-3.0 |
| AGPL-3.0 | If a modified version is offered over a network, a source offer to its users (13) | Critical | R | opensource.org/license/agpl-v3 |
| Compatibility matrix | The compatibility of license pairs was not read as a table at the source; a doubtful pair is a question for an expert | Medium | NV | — |

## Copied code
- Are the source URL and its license in a comment (`Grep` for "Source:", "Copied from", "stackoverflow").
- Is the source's license compatible with the project license (GPL code does not go into an MIT project). I; the GPL side R.

## Assets
| Check | How | Severity | Status | Source |
|---|---|---|---|---|
| Fonts (OFL-1.1) | The license and copyright notice come with the distribution; not sold on their own; a modified version does not use a reserved font name | High | R | opensource.org/license/ofl-1-1 |
| Images, icons, sounds | `CREDITS.md`/`ASSETS.md`: the source and license of every file | High | I | — |
| CC BY 4.0 | Appropriate credit: creator name, copyright notice, license notice, disclaimer notice, link to the material; link to the license; changes indicated if any were made. The title is not required in 4.0 | High | R | creativecommons.org/licenses/by/4.0 |
| NC | Use not primarily intended for commercial advantage or monetary compensation; the question is "what is the primary purpose", not "does it earn money". Edge cases go to an expert | High | R | creativecommons.org (by-nc deed) |
| ND | Exact copies are shared; modified or adapted versions are not distributed; a mere format change does not count as a modification | Medium | R | creativecommons.org (by-nc-nd deed) |
| Datasets | The license is on the dataset's own page; CC 4.0 also covers database rights | High | partly | creativecommons.org/faq |
| Trademarks, logos, screenshots | Check the owner's trademark guidelines; a "not affiliated" note | Medium | NV | — |

Most common mistakes: no LICENSE; a GPL/AGPL dependency taken in without noticing; no third-party notices in the distribution; no record for an asset taken from the internet.
