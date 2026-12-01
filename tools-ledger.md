# Tools ledger

What I run in my agent setup (plugins, skills, MCP servers, hooks), why I
picked each one, and whether it earned its place. Rejected tools stay on the
list with the reason, so I don't evaluate the same thing twice.

## How to use this file

- Add a row the day a tool is installed, trialed or rejected. Note the scope
  (user, project, or borrowed ideas only) and the exact version.
- **Why** is the problem it was picked to solve, not its marketing line.
- **Verdict** starts as `trial` with a review date. At review, change it to
  `keep`, `keep (narrowed)`, `drop` or `rejected` and add evidence to the
  log: what it caught, what it cost, and false positives. "It felt useful" is
  not evidence.
- Dropping a tool means uninstalling it the same day and saying so in the log.
- Versions and install commands were checked against the installed tools on
  the date given. Check them again after an upgrade.

## In use

| Tool | Source | Scope | Installed | Why | Verdict | Review by |
| --- | --- | --- | --- | --- | --- | --- |
| superpowers 7.0.2 | claude-plugins-official | user | 2026-09-25 | Process skills: brainstorming, plans, TDD, debugging, verification | keep (reason recorded late) | 2026-12-15 |
| context7 | claude-plugins-official | user | 2026-09-25 | Current library docs instead of model recall | keep, but it needs re-auth (it was unauthenticated on 2026-12-01) | 2026-12-15 |
| security-guidance 2.0.21 | claude-plugins-official | user | 2026-09-25 | Security prompts while editing | keep (reason recorded late) | 2026-12-15 |
| frontend-design 1.1.1 | claude-plugins-official | user | 2026-09-26 | Aesthetic direction for new UI | keep; overlaps with Impeccable and Taste Skill, compare at review | 2026-12-15 |
| warp 2.2.0 | claude-code-warp | user | 2026-10-02 | Terminal integration | not reviewed yet | 2026-12-15 |
| aitools 0.9.6 | claude-mods | user | 2026-10-06 | Progress checklist and local tools | keep (reason recorded late) | 2026-12-15 |
| roborev-* skills | local | user | before 2026-12-01 | Review daemon panels for commits and branches | keep | - |
| Elephant-Goldfish (egm) 0.1.1 | [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model), Apache-2.0 | user | 2026-12-01 | Two things only: `egm-drift-report` (specs against code) and `egm-review` (fresh-context review of a plan before engine, protocol, storage or auth work). Skip its brainstorm; superpowers covers that | trial | 2026-12-15 |
| Taste Skill 2.5.1 | [Leonxlnx/taste-skill](https://github.com/leonxlnx/taste-skill), MIT | user | 2026-12-01 | Marketing sites and landing pages: real photos, one design system, browser-checked. Never inside an app editor | trial | 2026-12-31 |
| Unslop (commit 620163e) | [heydamir/unslop](https://github.com/heydamir/unslop), CC-BY-4.0 (keep credit in copies) | user | 2026-12-01 | Fixing websites that look generated. Use polish mode on accepted designs, never heavy redesign | trial | 2026-12-31 |
| Impeccable | [pbakaus/impeccable](https://github.com/pbakaus/impeccable), Apache-2.0 | project (Rally), not yet installed | - | Design review of existing app screens: `critique`, `audit` (P0 to P3), a 62-rule deterministic detector, and a design hook on edited UI files | trial planned as Rally DESIGN-01 (#788) | after DESIGN-01 |
| claude-code-setup | claude-plugins-official | not installed; skill file run once | 2026-12-01 | One-time, read-only second opinion on what automations a repo is missing | one-off; useful (see log) | rerun per repo as needed |

## Borrowed ideas only (not installed)

| Source | What was taken | Where it went | Why not install |
| --- | --- | --- | --- |
| [Ponytail](https://github.com/DietrichGebert/ponytail) (MIT) | The "never cut" list and the `shortcut: <limit>, <when to upgrade>` comment convention | `implementer` role (repo and `~/.claude/agents`) | It's a session-wide persona. Most of it repeats the implementer's smallest-change rule, and it would also apply to sessions that aren't implementing |

## Rejected

| Tool | Date | Why |
| --- | --- | --- |
| [Agent Reach](https://github.com/Panniantong/agent-reach) | 2026-12-01 | Copies logged-in sessions from the real Chrome profile into its own browser. Sponsored by proxy and anti-bot-evasion vendors. A credential and terms-of-service risk with no product benefit. For public feedback research, use public pages or a small script I control |
| Playwright MCP | 2026-12-01 | Projects already have browser e2e scripts, and the harness has preview tools. Nothing it adds is worth another server |
| Figma MCP | 2026-12-01 | Deferred, not rejected. Current designs are accepted implementations, not Figma files. Revisit if design work moves back to Figma |

## Not evaluated yet

- The Tech in Sixty link page (beacons.ai/techinsixty) returns HTTP 403 to
  automated fetches. Its audio interface design links are still unreviewed;
  paste the list to evaluate them.

## Log

- **2026-12-01** Reviewed a batch of tools. Picked Impeccable for app UI,
  Elephant-Goldfish for spec drift and plan review, Taste Skill and Unslop
  for websites, and borrowed two Ponytail ideas. Rejected Agent Reach and the
  Playwright MCP, and deferred the Figma MCP. Installed egm, taste-skill and
  unslop at user scope with `claude plugin marketplace add` and
  `claude plugin install`. Filed Rally DESIGN-01 (#788) for the Impeccable
  trial. Ran the claude-code-setup recommender and an egm drift report on three
  core Rally specs.
- **2026-12-01, egm drift report (first evidence).** Run headless on Rally
  docs 06, 08 and 12 against `main`, with three fresh reviewers, one per doc.
  It found real drift in all three: missing fields, built features the docs
  still call unbuilt, and features missing from the docs. It also caught that
  my own brief was out of date (follow transport had been built since I last
  looked), and it said so instead of following the brief. Filed as Rally
  DOCS-DRIFT-01 (#789). Cost: one headless session of about 10 minutes. One
  problem was mine: `--allowedTools Write(path)` doesn't grant writes (only
  `Edit(path)` rules cover file writes), so the report file wasn't saved and
  the summary came from the session log. Early verdict: a strong keep for
  drift checks.
- **2026-12-01, claude-code-setup recommender.** Useful on the first run.
  Top items: register Rally's own unregistered MCP server, a run-discipline
  hook (deny `pkill`, bare e2e and bare `wrangler deploy`), Biome on edit, a
  `/rc` release-chain skill to replace about 40 copied run scripts, a `/card`
  worker-start skill, and a UX-baseline reviewer agent. It also warned that
  the user-level taste-skill, unslop and frontend-design can trigger on
  "polish" inside an app with an accepted UX. Guardrail added to Rally #788.
  Those items are not acted on yet.
