# Notice

Mindgate is released under the MIT License (see [`LICENSE`](LICENSE)).

Several skills and agents took ideas from the sources below. No code was copied from them, and the ideas were adapted and written in our own words, under the vault's rules; the exception is noted under License notices. Licenses are given as the skill files record them; "per the repository page" means the license was read from the repository page, not from its LICENSE file. Where no license is given, the skill file does not record one. Where a skill's method text follows a source closely, or a source's license asks for attribution, that source's license notice is given under [License notices](#license-notices) at the end.

Each skill and agent keeps its own list in an "Idea sources" section (`Fikir kaynakları` in the Turkish files).

## Design patterns

| Source | Where |
|---|---|
| Karpathy's "LLM Wiki" pattern, PARA, atomic notes | vault schema (`vault/CLAUDE.md`, `schema-details.md`) |
| Memento-Skills: the idea of rewriting a skill that keeps failing, with human approval | skills registry (`skills-registry.md`) |

## Repositories and skills

| Source | License | Used in |
|---|---|---|
| anthropics/skills: `skill-creator` and its grader, comparator and analyzer agents | Apache-2.0 | `evaluator` agent, `evaluation-method`, `skill-writing` |
| anthropics/skills: `webapp-testing` | Apache-2.0 | `test-writing`, `expert-frontend`, `expert-quality` |
| anthropics/skills: `doc-coauthoring` | Apache-2.0 (repository) | `expert-writing` |
| anthropics/skills: `frontend-design` | not recorded | `expert-design` |
| anthropics/knowledge-work-plugins: `design/skills/ux-copy` | Apache-2.0 (repository) | `expert-writing` |
| anthropics/claude-code plugins: `code-review`, `pr-review-toolkit`, `feature-dev` | not recorded | `review-method`, `scouting-method`, `expert-backend` |
| anthropics/claude-code-security-review | not recorded | `review-method`, `expert-security` |
| obra/superpowers (Jesse Vincent): `systematic-debugging`, `test-driven-development`, `verification-before-completion`, `writing-skills`, `writing-plans`, `dispatching-parallel-agents`, `receiving-code-review`, `requesting-code-review`, `brainstorming` | MIT | `debugging`, `test-writing`, `verification`, `skill-writing`, `task-writing`, `review-method`, `obsidian-writing`, `expert-architecture`, `expert-backend`, `expert-quality` |
| muratcankoylan/Agent-Skills-for-Context-Engineering: `context-compression`, `context-degradation`, `filesystem-context`, `advanced-evaluation`, `evaluation`, `long-horizon-prompting` | MIT | `context-management`, `evaluation-method`, `review-method`, `task-writing` |
| ruvnet/claude-flow (ruflo) 3.58.1: `verification-quality`, `sparc/specification.md`, `sparc/refinement.md`, `core/planner.md`, `nested-queen.md`, `testing/production-validator.md` | MIT | `review-method`, `task-writing`, `expert-backend`, `verification` |
| mattpocock/skills: `grilling`, `research`, `grill-me`, `grill-with-docs`, `codebase-design`, `domain-modeling`, `to-tickets`, `prototype`, `tdd`, `diagnosing-bugs`, `writing-for-agents`, `handoff` | MIT (for `grilling`) | `counter-view-method`, `scouting-method`, `expert-architecture`, `expert-backend`, `interview`, `test-writing`, `debugging`, `skill-writing`, `context-management` |
| The "grill-me" pattern | not recorded | `interview` |
| VoltAgent/awesome-claude-code-subagents: `surgeon-reviewer`, `ponder-auditor`, `multi-agent-coordinator`, `research-analyst`, `search-specialist`, `docker-expert`, `kubernetes-specialist`, `ui-ux-tester` | MIT | `advisor-method`, `orchestration`, `scouting-method`, `expert-docker`, `expert-quality` |
| vishalsachdev/claude-skills: `premortem` | MIT (repository) | `counter-view-method` |
| AmrAnwar/objection | MIT | `counter-view-method` |
| boshu2/agentops: `council` | not recorded | `counter-view-method`, `orchestration` |
| tsenart/council-skill: `council` | not recorded | `orchestration` |
| trailofbits/skills: `differential-review`, `fp-check`, `insecure-defaults`, `sharp-edges`, `supply-chain-risk-auditor`, `variant-analysis`, `agentic-actions-auditor` | not recorded | `review-method`, `expert-security`, `expert-server` |
| semgrep/skills: `code-security`, `llm-security` | not recorded | `expert-security`, `expert-docker`, `expert-server` |
| kepano/obsidian-skills (Steph Ango): `obsidian-markdown`, `obsidian-bases`, `json-canvas` | MIT | `obsidian-writing` |
| coreyhaines31/marketingskills (Corey Haines): `copywriting`, `copy-editing`, `content-strategy`, `social`, `seo-audit`, `schema`, `site-architecture`, `ai-seo` | MIT | `expert-content`, `expert-seo` |
| agricidaniel/claude-seo: `seo-content`, `seo-audit`, `seo-technical`, `seo-schema`, `seo-geo` | MIT | `expert-content`, `expert-seo` |
| blader/humanizer | MIT (per the repository page) | `expert-language` (`references/ai-traces.md`) |
| conorbronsdon/avoid-ai-writing, jooray/humanizer | MIT (per the repository pages) | `expert-language` (`references/ai-traces.md`) |
| ghanemzadeh/claude-skills: `line-and-copy-editor` | MIT (per the repository page) | `expert-language` (`references/ai-traces.md`) |
| alexconner-79/ill-communication | MIT (per the repository page) | `expert-writing` |
| jamditis/claude-skills-journalism | MIT (per the repository page); its skill files could not be opened, no content was taken | `news-method` |
| graphify | Apache-2.0 | `graph` |
| morluto/rea: `reverse-engineer-anything` (downloaded copy of 6.5.0) | MIT | `reverse-engineering` |
| takechanman1228/claude-persona | MIT | `synthetic-customer-test` |
| phuryn/pm-skills | MIT | `synthetic-customer-test` |
| massgen/MassGen: `skill-organizer` | not recorded | `skill-writing` |
| everything-claude-code: `api-design`, `database-migrations`, `eval-harness`, `mle-workflow` | not recorded | `expert-backend`, `expert-ml` |
| huggingface/skills: `huggingface-trackio`, `huggingface-community-evals`, `hf-mem`, `trl-training` | not recorded | `expert-ml` |
| alirezarezvani/claude-skills: `rag-architect` | not recorded | `expert-ml` |
| K-Dense-AI/scientific-agent-skills: `scikit-learn`, `statsmodels` | not recorded | `expert-ml` |
| vercel-labs/agent-skills: `web-design-guidelines`, `react-best-practices`, `composition-patterns` | not recorded | `expert-frontend`, `expert-design` |
| wshobson/agents: `ui-design`, `observability-monitoring`, `incident-response` | not recorded | `expert-design`, `expert-server` |
| hashicorp/agent-skills (Terraform) | not recorded | `expert-server` |
| ui-ux-pro-max (taken as an idea; not installed) | not recorded | `expert-design` |
| Hallmark skill: the idea of a measuring audit and a preservation counter, from its output records (the skill itself was not read) | not recorded | `expert-design` |
| Damir Sokolovsky, unslop (https://github.com/heydamir/unslop; read from a downloaded copy; match with the official repository not verified). Its license asks for attribution, so a notice is given below | CC BY 4.0 | `expert-design` (`references/ai-traces.md`, `references/visual-craft.md`) |
| bilawalsidhu/gods-eye-view | code MIT; data and 3D models licensed separately | `expert-geodata` |
| Jake Schincariol, `youtube-agent-skill` 1.0.0 (read from a downloaded copy; match with the official repository not verified). Its method texts are adapted closely, so its license notice is reproduced below | MIT | `expert-youtube` |
| gamedev-skills/awesome-gamedev-agent-skills (read from github.com on 18 November 2026; not installed). Ideas and thresholds adapted in our own words; no text or code copied. Version information is the owner's declaration and was not independently verified | Apache-2.0 | `expert-game` |
| mahdavipanah/exploratory-testing-skill (read from the web on 8 December 2026). Charter, tour, heuristic list and judgment criterion structure; bug / decision / question buckets | MIT | `expert-quality` (`references/exploratory-testing.md`) |
| cakehurstryan/QE-Skills (read from the web on 8 December 2026). Choosing charters by risk score; "n/a" for a tool that did not run | MIT | `expert-quality` |
| petrkindlmann/qa-skills (read from the web on 8 December 2026). Its own measurement that skills brought uniformity rather than more bugs found (not verified) | MIT | `expert-quality` |
| A public `/stil` skill text (address given with the text: `smokich.gosem.dev/stil`; the site was not opened, owner and license not verified) | not verified | `style` |
| zarazhangrui/frontend-slides (read from the raw text of `SKILL.md` on 10 December 2026; not installed, no code or templates taken). Its method is adapted closely, so its license notice is given below | MIT | `slides` |
| cathrynlavery/diagram-design (read from the raw text of `skills/diagram-design/SKILL.md` on 10 December 2026; not installed, no scripts, templates or code taken). Its method is adapted closely, so its license notice is given below | MIT | `diagram` |
| tt-a1i/archify (from the scout's report): the idea of an evidence-based architecture diagram | Apache-2.0 and MIT | `diagram` |
| pbakaus/impeccable (read from the raw text on 10 December 2026): surface modes | Apache-2.0 | `expert-design` |
| Leonxlnx/taste-skill (read from the raw text on 10 December 2026): `data-assumed` | MIT | `expert-design` |
| nextlevelbuilder/ui-ux-pro-max-skill (read from the raw text on 10 December 2026): DTCG tokens and right-to-left levels | MIT | `expert-design` (`references/platform.md`) |
| emilkowalski/skills (read from the raw text on 10 December 2026): interruption, drag and gestures, choreography, motion performance and mobile web, in our own words | MIT | `expert-design` (`references/motion-interaction.md`) |
| MengTo/Skills (Meng To; read with `gh api` on 22 December 2026; not installed, no code taken): scroll scene, live graphics and SVG illustration methods, audit priority and scope, AI-trace additions, target score, web asset check, in our own words | MIT | `expert-design` (`references/scroll-scene.md`, `references/live-graphics.md`, `references/illustration.md`, `references/ai-traces.md`, `references/visual-craft.md`), `release` |

Several skill files note that a source was read from a downloaded copy and that its match with the official repository was not verified.

## Methods, research and references

| Source | Used in |
|---|---|
| SIFT (Mike Caulfield) | `news-method` |
| Rob Fitzpatrick, "The Mom Test" | `synthetic-customer-test` |
| Guimerà and Amaral (2005), "Functional cartography of complex metabolic networks", Nature 433 (participation coefficient) | `graph` |
| NN/g (Wang, Brown), Laws of UX (Yablonski), Smashing Magazine | `expert-design` |
| Designers: Anthony Hobday, Rauno Freiberg, Emil Kowalski, Adam Wathan and Steve Schoger (Refactoring UI), Josh Comeau, Ahmad Shadeed, Nikita Prokopov, Matthew Butterick, Luke Wroblewski | `expert-design` |
| Companies: Vercel, Linear, Stripe, Evil Martians, Microsoft Fluent | `expert-design` |
| WCAG 2.2 (https://www.w3.org/TR/WCAG22/) | `expert-design` |
| OWASP GenAI LLM Top 10 (https://genai.owasp.org/llm-top-10/) | `expert-security` |
| Checklists: MDN (form validation, testing), W3C WAI "Easy Checks", OWASP WSTG (CC BY-SA 4.0), cli-guidelines, pypa packaging documentation, standard-readme, keep-a-changelog (MIT), web.dev Core Web Vitals, Nielsen Norman Group (10 usability heuristics, severity ratings), WCAG 2.2 Understanding pages | `expert-quality` |
| Official sites, read on 8 December 2026 and summarized in our own words: opensource.org (MIT, Apache-2.0, GPL-3.0, AGPL-3.0, OFL-1.1), spdx.org, choosealicense.com, packaging.python.org, creativecommons.org, gdpr.eu, mevzuat.gov.tr (KVKK, Law No. 6698), digital-strategy.ec.europa.eu (EU AI Act Article 50 FAQ and guidelines), edpb.europa.eu, MDN | `expert-legal` |
| Turkish Language Association (TDK) spelling rule pages; the addresses are in `references/tdk.md` | `expert-language` |
| A social media image, "20 things to tell Claude" (source unknown) | `expert-security` |
| Beyazıt Osman, "Markalar için 5 Claude sistemi" ("Five Claude systems for brands"), an application guide (PDF dated 6 November 2026; no license notice found). Some checks overlap with it; its prompt texts, figures, tables and folder layout were not taken | `expert-brand-content` |

## Our own design

The skill files mark these as our own design, with no outside source: the two-ended structure of `advisor-method` (judging at the start and at the end), the off-by-default bridge of `external-agent`, the council of `orchestration` run through the central agent with a blind first round and at most two rounds, the claim ledger, the data-flow order and the input contract of the calculation tool in `expert-brand-content`, and the impersonation and claims check in `expert-legal`.

## License notices

### unslop (used in `expert-design`)
Parts of `expert-design` are adapted from unslop by Damir Sokolovsky (https://github.com/heydamir/unslop), licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Adapted: writing a fix next to each trace and the **D** lines in `references/ai-traces.md`, the "how much to change" decision, the character and signature lines in the direction step, the last five interface-text rules, and the chart and stat card section in `references/visual-craft.md`. Changes: the text was rewritten; its code, numeric values and absolute bans were not taken, nor were its image generation and video sections.

### frontend-slides (used in `slides`)
The method of `slides` is adapted closely from this project: the fixed 16:9 stage, density modes, three style previews, the preview being a real slide, the splitting rules when improving, the overflow and overlap check by image. The text was written in our own words; no code or templates were taken, and the stage skeleton is our own.

```
MIT License

Copyright (c) 2025 Zara Zhang

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### diagram-design (used in `diagram`)
The method of `diagram` is adapted closely from this project: the deletion philosophy, pattern first then type, the plan before drawing, the six connection rules, the complexity budget, the 4 px grid, accessible SVG, redrawing and the fidelity list. The text was written in our own words; no scripts, templates or code were taken.

```
MIT License

Copyright (c) 2025 Cathryn Lavery

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### youtube-agent-skill (used in `expert-youtube`)
The workflow ideas and method texts of `expert-youtube` are adapted from this project. The code, word lists and hook patterns were written anew; the numeric hook score was dropped.

```
MIT License

Copyright (c) 2026 Jake Schincariol

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
