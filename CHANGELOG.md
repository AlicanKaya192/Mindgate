<div align="right">
  <a href="./CHANGELOG.tr.md">Türkçe</a> · <b>English</b>
</div>

# Changelog

## v1.4.0 — Shorter instructions, working preferences, local preview without asking

Mindgate v1.4.0 shortens the global instructions and the vault schema and merges related rules by topic. A new
working preferences file holds the lasting requests the user gives in any chat, and the start hook prints it into
every chat, including subagents and project chats. The site guard lets local preview addresses through without
asking, and `expert-design` gets new references for scroll-driven scenes, live graphics and SVG illustration. The
changes follow the release of Claude Opus 5.6 and Sonnet 5.6 and draw on Anthropic's prompting guide for Opus 5.6 and
the Claude Code documentation; the last two items explain why. An independent counter-review found 6 issues and a red
team found 3, and all of them are closed. Updating is recommended; this release changes the rule and preference
template files, so if you have local changes to them in your installed vault, back them up first.

- **Shorter instructions and fewer rule titles.** The global instructions went from 87 to 56 lines and the vault
  schema from 115 to 78 lines, in both languages, in plain words without capitals for emphasis; the details stay in
  `schema-details.md`. Related rules are merged by topic (for example #19 and #20 into #22, #27, #33, #35 and #42 into
  #32, #14 and #49 into #46), so the session-start list has 27 active rules instead of 48. A merged row is not
  deleted: it is marked `[merged into #X]` and keeps its text. #16 and #29 are enforced by hooks and left out of the
  list. The red lines stay in the core.
- **Working preferences** (`rules/working-preferences.md`, Turkish `kurallar/calisma-tercihleri.md`): lasting
  preferences the user gives in any chat are written here, and the start hook prints the file in full into every chat,
  subagent and project chats included. It starts with three general items: don't wait for me, local preview without
  asking, short approval questions. The write guard asks before every write to it.
- **Site guard: local preview without asking.** `http://` or `https://` with `localhost`, `127.x`, `*.localhost` or
  `::1` is allowed. `*.test`, `0.0.0.0` and a preview started by name (its `launch.json` command runs) are still
  asked; a batch call with an action that has no address gets no allow; `javascript:`, `data:`, `blob:` and
  `vbscript:` are always treated as non-web addresses.
- **Design skill additions.** `expert-design` gains three reference files: scroll-driven scenes, the canvas and WebGL
  lifecycle, and hand-written SVG illustration; plus a target score in the critique loop, root-cause and priority
  rules for auditing someone else's interface, three AI-trace items and a corner language note. `release` now checks
  that the assets of a web deployment also load. Ideas from MengTo/Skills (MIT), in our own words; no code taken.
- **Why the instructions and rules changed:** Claude Opus 5.6 and Sonnet 5.6 came out on 21 December 2026, and
  Anthropic's guide "Prompting Claude Opus 5.6" says that in agentic work the model can be more cautious than it
  needs to be: it may stop over a small side effect, or treat another agent's warning as a rule and leave the task
  half done (https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6). The
  guide is written for API applications; Claude Code builds its own prompt. Mindgate's rules, however, load in every
  session through `CLAUDE.md` and the hooks and tell the model to ask for approval; it followed them to the letter
  and kept the user waiting. The Claude Code docs (https://code.claude.com/docs/en/memory,
  https://code.claude.com/docs/en/best-practices) recommend keeping each `CLAUDE.md` file under 200 lines. They say
  that a long file lowers adherence, that one of two conflicting instructions may be picked arbitrarily, and that
  piling up emphasis pushes the model to over-apply a rule; they leave rules with no exceptions to hooks. So the
  global instructions went from 87 to 56 lines, the vault schema from 115 to 78 and the list of active rules shown at
  startup from 48 to 27, and capitals for emphasis were dropped.
- **Why there is a working preferences file:** a lasting request given in the main chat ("don't wait for me") did not
  reach subagents or project chats, because Claude's own memory is kept per folder. The file is printed into every
  chat, so the request is given once.

## v1.3.0 — Quality control, slides and diagrams, a redesigned dashboard

Mindgate v1.3.0 adds a quality-control agent and new skills, among them `slides`, `diagram` and `release`. The dashboard
has a new look and fewer, smaller data sets, because the artifact's upload store holds at most 5,000 files. Two fixes
stand out: the command guard now asks before a chat that answered "no" to recording can turn it back on, and
on Windows the installer finds the optional rules in a repository cloned with CRLF line endings, which also repairs the
Turkish install. Updating is recommended, mainly for those two fixes.

- **New skill: presentations** (`slides`, Turkish `sunum`): builds a single HTML presentation with no dependencies. The
  16:9 stage has a fixed size and is scaled to the window as a whole. You pick the density (speaker-supported or
  reading deck), and instead of abstract options you get three style previews, each a real first slide. A PPTX file can
  be converted. Every slide is checked as an image for overflow and overlap. Publishing to a site, deleting files and
  installing packages happen only with the user's approval. The method is adapted closely from
  zarazhangrui/frontend-slides (MIT); the stage skeleton is our own writing.
- **New skill: diagrams** (`diagram`, Turkish `diyagram`): draws a single HTML/SVG file. It names the meaning pattern
  first and picks the type second, and it states a plan before drawing. Six arrow rules and a complexity budget keep
  the drawing plain. For the architecture of a code repository, every box and arrow rests on evidence from the code;
  what cannot be verified is listed separately. Mermaid, draw.io and similar diagrams are redrawn, with a list of what
  was merged or left out. Nothing is sent outside without asking. Sources: cathrynlavery/diagram-design (MIT); the
  idea of an evidence-based architecture diagram comes from tt-a1i/archify.
- **`expert-design` additions:** the brief now names a surface mode (persuade, operate, read, experience); design
  tokens live in a single source, in the W3C DTCG format when they go to another tool; facts that had to be invented
  are marked with `data-assumed` and listed in the delivery report; right-to-left (RTL) levels were added. The motion
  reference has new sections on interruption, drag and gestures, choreography, motion performance and mobile web
  (emilkowalski/skills, MIT). `NOTICE.md` lists all the sources.
- **`dashboard` has a new look, with fewer and smaller data sets.** The dashboard lives on claude.ai as an artifact,
  and every update uploads the data as a new file. The artifact's upload store holds at most 5,000 files or 1 GB. When
  it is full, uploads stop and the dashboard stops updating. Anyone who uses the dashboard regularly will reach the
  limit eventually. The token cost (`cost`) and discoveries (`discoveries`, trending projects and proposals) data sets
  and the flow statistics are removed, and the log shows the last 30 days. The flow tab stays. New: a "Project status"
  table that shows each project's unpushed commits and whether the latest version in the notes has a tag. It is read
  from local git only, so nothing goes over the network.
- **Fewer uploads, and a way out when the store is full.** The end-of-chat reminder now comes at most once every 3
  hours for the same chat. Each update adds files to the store; an update that is skipped is picked up by the next
  reminder or the nightly task. If the store fills anyway, the `dashboard` skill describes how to open a new, clean
  dashboard and write its address with `dashboard_check.py set-url`. The old dashboard is deleted by the user.
- **New agent: quality control** (`quality-control`, Turkish `kalite-kontrol`) with two new skills. Before something
  user-facing is delivered or released, the agent audits the project as a whole through the eyes of the person who
  will use it and gives an evidence-based report ranked by severity; it fixes nothing and has no web tools.
  `expert-quality` holds the audit method: exploratory testing, web and CLI/package checklists, content gaps and
  usability. `expert-legal` looks at licence and copyright, personal data and AI-Act transparency risk; it is a risk
  audit, not legal advice. `orchestration` and the skills registry list them.
- **`expert-design` has a 3D product site reference:** a live three.js scene with a scroll-driven camera
  (`references/3d-product-site.md`), with the two most common coding traps; `expert-frontend` points to it.
- **`dashboard`:** an update can also run with the `claude-artifacts` tools when `ArtifactData` is missing (the first
  publish and the page write have not been tried that way). Deleting replaced copies is done by the main session, not
  a subagent, and the user may instead skip deletes during updates and clean up once a week with approval; a subagent
  or scheduled task never deletes.
- **Rule #48 also covers course and project reports.**
- **New rule #49:** helper tools that generate reports or documents (Markdown to Word or PDF builds, converters,
  cover and number stampers) and their tests stay out of the project's git repository: they go into `.gitignore`,
  and the README and posts do not mention them.

- **The command guard asks before a chat that answered "no" turns recording back on.** When the user answers "no" to
  the record question (#43), the chat stays unrecorded and only commands that read may touch the vault. Until now the
  command `session_mode.py set <chat> recorded` was let through, so such a chat could switch recording on by itself.
  The guard now asks the user, and the prompt says to approve only if the user asked in the chat to turn recording on.
  A chat that has not answered yet, and a scheduled task, still turn recording on with the answer.
- **Rule #22 has one exception, and says where temporary files go.** A test may remove, without asking, the
  `_system/output/test_*` scratch folder it created in the same run (outside git, only files the test just wrote);
  otherwise stale data leaks into the next run and the test can pass by mistake. The exception covers no other folder
  and no code other than tests. A temporary file is written to the scratchpad, not to the project or the vault; one
  that Claude created itself is not deleted without permission either; and when a folder with the same name exists, it
  is not deleted "to start clean"; a new name is chosen. `task-writing` carries this in its constraints line.
- **Rule #13:** a PowerShell script is not run with the `-ExecutionPolicy Bypass` flag.
- **Installer: optional rules on Windows.** In `setup/installer_lib.py`, the heading of the optional rules did not
  match when the line ended in a carriage return (`\r`). In a repository cloned on Windows with `core.autocrlf=true`,
  the optional rules (9 and 17) were not found and counted as invalid, and the Turkish install broke as well. The
  heading is now found with CRLF line endings too; a test checks both the English and the Turkish rules file.
- **The `news` agent checks every domain against the allowed list.** Before every WebFetch or other web tool call, the
  agent compares the target URL's domain exactly with the allowed list in the task text. A subdomain (for example
  `www.edpb.europa.eu`) is not allowed unless the list names it separately. When there is no match, the agent makes no
  call and writes the domain in the report as a suggested extra domain.
- **Skill additions** (`debugging`, `test-writing`, `skill-writing`, `context-management`, `expert-architecture`):
  - `debugging` starts with a red command gate: one fast command that gives the symptom the user sees, the same every
    time; no code is read and no theory is built until it is red, and the fix is done when it turns green. It also asks
    for 3 to 5 falsifiable hypotheses ranked by likelihood, tested one at a time, instead of a single one.
  - `test-writing` names three patterns to avoid: the tautological test (the expected value is computed the same way
    as in the code), the horizontal slice (all tests first, then all code) and the implementation-bound test.
  - `skill-writing` has a no-op test: for each sentence, would the model behave differently without it? If not, it goes.
  - `context-management` adds a "Skills to load" section to the handoff note.
  - `expert-architecture` adds a deletion test for modules: if the complexity disappears with the module, it only
    passes calls on; if it spreads to the callers, the module stays.

  `NOTICE.md` now credits the mattpocock/skills ideas used here (`writing-for-agents`, `handoff`).
- **`style` on Windows, with other formats and without Whisper.** When the headless browser closes with no output
  under Bash ("Failed to launch the browser process", code 0), the render command is run from PowerShell. The style
  sections ask for a separate layout for each format (landscape, portrait, square): in a first test, a prompt written
  only for the reference's format left the bottom 40% of a portrait video empty. If Whisper is not installed, the skill
  still stops and asks; when the user agrees, it takes sentence-level times from the pauses in the recording
  (`silencedetect` in ffmpeg) and gives the measured boundaries as a table in the report.
- **New skill: release** (`release`, Turkish `yayin`): the steps of publishing a new version of a software project. The
  version number lives in one place, release notes have no placeholders, and the tag name, the version file and the
  notes must name the same version. Before the tag, the latest CI run must be green (CI covers more than a local run),
  and the validation and package smoke test run in a clean clone. Push, tag and release happen only on the user's
  explicit word (rule #46), and an approval does not carry over to the next version. After the release the skill checks
  the workflow run, the draft state and assets of the GitHub release, and the version on the package index. The steps
  come from our own releases, not from an outside source.
- **Search measurement names a missed question by its number.** `search_eval.py` printed the question text next to
  each miss. A report that quoted the question was copied into the weekly summary, and in the next measurement that
  copy ranked above the right note. The line now reads `Q07 → expected …`; the text is not printed.
- **`dashboard`:** in the English interface, the headline that says how many items are waiting showed the raw plural
  pattern `{n|item is|items are}` instead of "1 item is"; it now resolves. Also, when a changed data set could not be
  uploaded, `dashboard_check.py save` is not run at all, so the end-of-chat reminder stays until that data set is
  uploaded.

## v1.2.2 — Security update: hooks in skill files

**Updating is recommended.** A skill (`SKILL.md`) or agent definition can carry a `hooks:` field in its frontmatter.
Such a hook runs a command on every tool call while the skill or agent is active, without passing `settings.json`, so
the guards and the health report did not see it.

- **The write guard asks** when a write puts `hooks:` into the frontmatter of a skill or agent definition: any
  `SKILL.md`, and any `.md` under the vault's `_system/skills/` or `_system/agents/`, under `skills/` or `agents/` in
  every assistant's home (`~/.claude`, `~/.codex`, `~/.gemini`, `~/.agents`), or under a project's `.claude/skills/` or
  `.claude/agents/`. For an edit, a non-indented `hooks:` line in the new text is enough. A `hooks:` inside the body,
  such as an indented example in a code block, is not asked.
- **Modes 4 and 5, latest version everywhere:** two new modes, opened only when the user says "Mode 4" or "Mode 5". The council is the Mode 3 council; the difference is the main chat's model, the latest Fable (4) or Mythos (5), switched with the user's approval (without access it stays on Opus and says so; Mythos cannot be a subagent). Models are now given as versionless aliases (`opus`, `sonnet`, `haiku`, `fable`) so a new release is used by itself, unless the user pinned one. Rule #28, `orchestration`, `task-writing`, the global instructions and the schema tables are updated.
- **`health.py` shows existing ones:** the new check *Hooks in skill and agent definitions* scans the skill and agent
  definitions of the vault and of every assistant's home. A definition with `hooks:` is an error with the file name in
  the details; a file that cannot be read is a warning.

**How to update:** follow the v1.2.0 steps below, then run `health.py` once and look at the new check. If it names a
file, open it before you use that skill or agent again; hooks belong in `settings.json`.

**Also in this release**

- **The design audit measures more** (`expert-design`, `page_audit.py`): placeholder text and empty-looking headings
  or buttons, headings that overflow when 3 times longer, full-screen section height (`--section-threshold`), unequal
  left and right margins, images that did not load or have no size, WebGL contexts over a limit (`--webgl-limit`,
  default 4), and, in one extra measurement under `prefers-reduced-motion: reduce`, animations and rAF loops that keep
  running. Page weight comes from Resource Timing; what cannot be measured is printed as `UNMEASURABLE`.
- **The AI-trace list says what to do instead** (`expert-design`): every trace in `references/ai-traces.md` now
  carries its fix, and new **D** traces cover surface, icons, text, charts, the hero, motion and the template a
  cleaned-up screen falls back to. The flow decides first how much an existing screen should change; the direction
  names a character and one signature detail and keeps a real brand; five more interface-text rules; a chart and stat
  card section in `references/visual-craft.md`. Adapted from unslop (Damir Sokolovsky, CC BY 4.0); the text was
  rewritten, and its code, numeric values and absolute bans were not taken. Attribution is in `NOTICE.md`.
- **Searching a skill directory without installing** (`external-source-review`, new step 0): look at your own
  skills first, search only through the browser with permission, never run the directory's install tool, and treat
  install counts and stars as reading order, not as safety. The candidate's `SKILL.md` is read before any decision.
- **New skill: brand content and ads** (`expert-brand-content`): posts and carousels, product shoot briefs, UGC
  scripts, ad angles and test plans, and reading an ad report. An input inventory and a claim ledger come first;
  nothing invented, nothing published. `scripts/ad_metrics.py` computes spend, conversions, revenue, CPA and ROAS from
  a CSV without guessing the format: currency and attribution columns are named or declared absent, mixed currencies
  and broken cells are refused, and so are identical lines unless `--count-duplicates` is given. `expert-content`
  now points to it for brand copy.
- **New skill: game development** (`expert-game`): finds the engine from the project files (Godot, Unity, Unreal,
  Phaser, PixiJS, three.js, Bevy, pygame, LÖVE, Defold, Ebitengine, Roblox), then reads only the needed discipline
  (game feel, camera, level design, AI, procedural generation, saves, dialogue, input, UI, audio, shaders, physics,
  performance), genre and workflow (game jam, prototype, Steam, itch.io, game document) files. A verification ladder
  separates what ran from what was only checked or not verified; fun, feel and sound stay the user's call. Ideas and
  thresholds adapted in our own words; no text or code copied. Attribution is in `NOTICE.md`.
- **Rule #48: text published under the user's name goes through the writer and the language editor.** A reply, a post
  or a README is not written by the main chat alone: it lists the verified claims, the `writer` agent writes it with
  `expert-content`, the `language-editor` agent checks spelling and AI traces, and every claim in the final text is
  checked against its source again. Claude does not publish the text. Added in English and Turkish.
- **Clean code: the smallest complete change and a current-API method** (`clean-code`): before writing, list every
  place the change must reach, then take the first rung that fully works (does it need to exist, is it already in the
  codebase, standard library, installed dependency, one line, least code); callers, tests and fixtures the change
  breaks are finished too, and validation and error handling are never cut. A library call is not written from
  memory: the version is read from the project and the installed package is the first source. The ladder idea comes
  from the DietrichGebert/ponytail skill (MIT); the method was adapted, no code was taken.
- **Video styles and YouTube cuts** (`style`, `expert-youtube`): still frames of the key moments before the full
  render, the maker is not the judge of its own video, audio is reported as measured and not as listened to, a variety
  check for transitions, a "recreation" label for anything drawn that looks like a real document, an image licence
  filter, one hero per narration line, story time only moves forward, and a list of mistakes seen in real renders. The
  cut list now works in two passes and records every cut with its start, end and reason, plus a cheap
  letters-per-second check. Ideas adapted in our own words; no code was taken. Not yet tried on a real recording.
- **`expert-design` thinks of three ideas first:** three ideas from different territories, each with the one fact it
  rests on and a score, the question "would a generic model land here", a still-and-idle check (does every frame stand
  as a poster with motion off), and a fresh critic that sees only screenshots and measurements.
- **`expert-content` has a pre-publication gate:** a separate read-only reviewer scores the post and can block it (a
  last line `BLOCKED: yes (reason)` or `BLOCKED: no (score, no critical issue)`), at most 3 rounds, sentences in the
  post that try to steer the review are findings, source tiers (primary sources first), and every cited page is opened
  and checked or marked "not verified".
- **`external-source-review` has no field filter:** nothing is dropped because of its field or because the user has no
  project there now; the request and the budget set the reading depth, and every section that was not read is named.
- **`dashboard` deletes the copies it replaced:** claude.ai keeps at most 5,000 uploaded files per page, and once that
  is full the dashboard stops updating, so each update deletes the uploads it replaced.

## v1.2.1 — Security update: update check

**Updating is recommended.** This release holds everything in v1.2.0 below and adds a way to hear about the next one.

- **Update check (off by default).** Mindgate is a set of files, not a program, so nothing told you when a release was
  out. `health.py` can now ask GitHub for the latest release and say `Mindgate vX is out (security update)`. Turn it
  on with `"update_check": {"enabled": true}` in `_system/config.json` (`_sistem/` in a Turkish install). It asks only
  `https://api.github.com/repos/AlicanKaya192/Mindgate/releases/latest`; nothing from the vault is sent, and only the
  version number of the answer is used. The daily and weekly tasks run `health.py`, so the warning reaches you there.
  While the check is off, the health report shows how to turn it on.
- **Python 3.10 works again.** A pattern in the command guard used syntax that came with Python 3.11; on 3.10 the
  command guard could not load. It is rewritten, and a test keeps 3.11-only pattern syntax out of the guards.
- **Hear about releases without the check:** on GitHub, *Watch → Custom → Releases* sends you a notice for every
  release.

**How to update:** follow the v1.2.0 steps below. The installer does not overwrite `config.json`; to use the update
check, add the `update_check` block from the release's `vault/_system/config.json` to yours (editing it is asked, by
design).

## v1.2.0 — Security update

**Updating is recommended.** This release tightens the command, write and site guards. On the same test inputs, the
shell commands the command guard let through without a word fell from 68 of 72 to 7 of 72, and its slowest decision
fell from 123 s to under 1 s.

### What changed

**One defense set.** `common.DEFENSE_SET` lists the files the guards stand on: the hook and permission settings of
Claude Code, Codex CLI, Gemini CLI and Antigravity, the vault's `.claude/settings*.json`, any `.claude/launch.json`,
the global and installed instructions, the other assistants' instruction files, scheduled tasks, the vault scripts in
`_system/` and its `config.json`, agent definitions (vault and every assistant), git hooks, the blocklist, the rules,
the master copy of the instructions and the vault schema. The write guard and the command guard both read it.

**Command guard**
- Writing to a defense file with the shell is asked (redirects, `sed -i`, `tee`, `Set-Content`, copy and move targets,
  Python code that opens the file for writing, a defense path given as an argument to a Python script that is not
  one of the vault's own `_system/` scripts). Reading, running a vault script, `git add` and `git commit` stay silent.
- A network call from the shell is asked, with the address in the reason: `curl`, `wget`, `Invoke-WebRequest`,
  `Invoke-RestMethod`, `Start-BitsTransfer`, `certutil -urlcache`; `nc`, `telnet`, `ssh`, `sftp`, `ftp`; `scp` and
  `rsync` with a remote path; .NET network classes; network code given to node, deno or bun; Python network modules,
  and `os.system`/`subprocess` calls that name a download tool; opening an address in the browser; `git clone`,
  `git remote add/set-url`, `git pull/push/fetch` with an address; `gh api`.
- Piping a download into an interpreter is refused, also with other commands in the pipe, an interpreter reading
  stdin (`| py -`), process substitution (`bash <(curl …)`) and decoded base64.
- Hidden command names are opened: quotes or backslashes inside the name (`"r""m"`, `c''url`, `r\m`), leading
  assignments and prefixes (`HUSKY=0`, `command`, `env`, `sudo -E`, `nohup`). A name computed with `$(…)` or a
  backtick is asked. Commands inside `eval "…"` and `Start-Process … -ArgumentList '…'` are checked like the others.
- A command over 20,000 characters is asked before any pattern runs, and refused in an unrecorded chat. The patterns
  that backtracked for minutes were rewritten.
- Skipping the commit hook (`--no-verify`, `-n`, `core.hooksPath`) is asked.
- More deletions are asked: `Clear-Content`, `: > file`, `truncate`, `$_.Delete()`, `git checkout -- <path>`,
  `git restore <path>`, `git worktree remove`, `robocopy /purge`, `rsync --delete`, `tar --remove-files`, `eval`,
  `Remove-Item <target> -Recurse` with the target first, Python `os.replace`/`shutil.move`.
- More ways to kill a process are refused: `kill $(pgrep …)`, `… | xargs kill`, `spps -Name`, `.Kill()`, WMI and CIM.
- Commands that show a secret are asked: `gh auth token`, `git credential`, `cmdkey`, printing the whole environment,
  printing a variable whose name looks like a secret, a secret file matched by a wildcard.
- Persistence and execution policy are asked: `reg add`, the Run key, `Set-ExecutionPolicy`, `-ExecutionPolicy Bypass`,
  `setx`, `git push +ref`.
- Installing a package is asked (`pip`, `pipx`, `uv`, `npm`, `pnpm`, `yarn`, `bun`, `winget`, `choco`, `scoop`).
- Applying a patch (`git apply`, `git am`) and moving a vault file to a temporary folder are asked.
- The terminal tool (`mcp__terminal__run_in_terminal`) is checked like Bash and PowerShell.
- If the guard cannot load its helper modules it asks (other assistants: refuses) instead of crashing.

**Write guard**
- Changing a defense file is asked (refused where the assistant cannot ask); the reason names the defense.
- A file named after a standard library module (`json.py`, `re.pyc`, a `json/` folder) under `_system/` is refused.
- If the guard cannot load its helper modules it asks (other assistants: refuses).

**Site guard**
- `WebSearch` is asked like a page, with the query in the reason.
- A certain sign of attack no longer writes a well-known site or multi-user hosting (`github.io`, `pages.dev`,
  `medium.com` …) to the blocklist on its own: one page must not block the whole site for good; the user decides.
- If a helper module cannot be loaded, every decision except a blocklist deny becomes ask and nothing is written to
  the blocklist.

**All guards** put their own folder at the end of the import path, so a file in `_system/` cannot shadow the
standard library. `hook_io.py` needs only the standard library, so it can still answer when another helper is broken.

**Health check** (`health.py`): security hooks and their matchers (the terminal tool for the command guard,
`WebSearch` for the site guard), broad permission patterns in the settings files, a script named after the standard
library, uncommitted changes in the guard scripts, the commit hook's integrity (`core.hooksPath`, the secret scan).

**Installer**: the Claude Code hook template adds `mcp__terminal__run_in_terminal` to the command guard's matcher and
`WebSearch` to the site guard's.

**Rules**: rule #28 says how an agent is named to the user: by role, model and effort, for example
"Developer Agent (Opus 5.5, High) did X".

### What you will notice

`pip install`, `npm install`, `curl` and `git clone` are now asked. Editing `_system/config.json`, a guard script, an
agent definition or the rules file is asked. A web search is asked.

### How to update

The installer does not overwrite files that already exist, so an existing install is updated by hand:

1. Get the latest release (`git pull` in your Mindgate folder, or download the release).
2. Close Claude Code. Copy every `vault/_system/*.py` file of the release into the `_system/` folder of your vault
   (`_sistem/` in a Turkish install; the script names are the same in both languages). Inside a session the write
   guard would ask for every file, by design.
3. In `~/.claude/settings.json`, add the two tool names to the existing Mindgate hooks: the command guard's matcher
   becomes `Bash|PowerShell|mcp__terminal__run_in_terminal`, and the site guard's PreToolUse matcher starts with
   `WebFetch|WebSearch|`. Uninstalling and installing again does the same.
4. Optional: take the new text of rule #28 from `vault/rules/general-rules.md` (Turkish:
   `locales/tr/vault/rules/general-rules.md`).
5. In the vault, run `py -3 -I _system/health.py` (Turkish install: `_sistem/health.py`): "Security hooks and their
   matchers" should say ok.

### Known limits

- A script that writes a file indirectly (`py tool.py` with the path inside the script) passes the command guard;
  `health.py` shows an uncommitted change in the guard scripts afterwards.
- A path or command name kept in a variable or joined from strings is not resolved.
- The read tools pass no guard. Web searches are guarded only in Claude Code.

## v1.1.0

See the `v1.1.0` tag.
