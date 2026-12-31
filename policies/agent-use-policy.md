# Agent use policy

Standing policy for **all agents** pointed at this repo.

Use imperative language. Follow this unless the **current chat** explicitly overrides for that one-off. Chat overrides win for one-off asks. Do not treat a one-off override as a new default.

Primary sources:

- [Cursor workshop — Model Selection & Token Efficiency](../sources/cursor-model-selection-token-efficiency.md)
- [Research digest 2026-09-12](../sources/research-digest-2026-09-12.md)
- [Friday digest 2026-09-18](../sources/friday-digest-2026-09-18.md)

Heuristics and savings numbers are **as of the cited source**, not eternal.

---

## 1. Coding host routing

For heavy coding / engineering agent work:

- **Coding hosts**: the [Orca hosts](#12-orca-hosts-and-resource-limits), `agent-m1` by default and the M4 as overflow, running **Claude Code** (the default coder), the **Grok CLI** (`grok`, Grok 4.7 xHigh, the [Claude Code usage > 70%](#claude-code-usage--70) fallback), and **Codex** (code review only, plus the [raster image exception](#codex-raster-image-exception)).
- **Grok Bot** is the chat and control plane (intake, dispatch, babysit, proof orchestration). It does not write code.
- **Which harness** is decided by the model lanes below plus the [Claude Code usage > 70%](#claude-code-usage--70) rule. Claude Code (Opus 5.6, Fable 5.2, Haiku 5.5) codes by default. The Grok CLI runs Grok 4.7 xHigh when Claude Code usage is above 70%. Codex never codes outside the [raster image exception](#codex-raster-image-exception). It runs code review on GPT 6.2 Sol.

Every session on these harnesses starts through Orca, per [start every coding session through Orca](#start-every-coding-session-through-orca). No Cursor path is allowed. Do **not** use Cursor cloud agents, Cursor Projects, Cursor My Machines workers (`register-worker-dir`), Composer, or Grok 4.6.

**Model role labels → harness (as of 2026-11-20):**

Policy keeps the role names (Haiku / Opus / Grok / Sol / Fable) as **labels** and pins each to a verified CLI model id on `agent-m1` (Claude Code 2.1.358, Codex CLI 0.180.0, Grok CLI 2.0.25 `d45bc0d81417`, verified 2026-12-28). On 2026-11-20, Orca launches on `agent-m1` ran `gpt-6.2-sol` at high and xhigh on Codex CLI 0.171.0, and `claude-opus-5-5` at xhigh and `claude-fable-5-2` at medium, high, and xhigh on Claude Code 2.1.329. Each **Orca launch** cell gives the `orca agent launch` flags for that lane (Orca 1.4.237, verified 2026-11-02). `orca worktree create --agent grok --surface terminal` and `orca agent launch --agent grok --surface terminal` are verified on `agent-m1` and the M4 (2026-11-02), with the status bar showing `Grok 4.7 (xhigh) · always-approve`. The M4 tests ran Orca locally on the M4 (Orca 1.4.246 for `orca agent launch`), not through `--environment m4`. From `agent-m1`, `orca agent launch --environment m4 --agent grok` failed with `agent_launch_replay_unsupported`. Version skew is likely but unconfirmed. The M4 also runs Grok CLI 1.0.70, logged in with grok.com, with the default model `grok-4.7`. On 2026-11-02, the M4 Grok account hit its free usage limit. The full recipe is in [launch a coding session through Orca](../playbooks/agent-dispatch-lifecycle.md#launch-a-coding-session-through-orca). If a lane cannot run on its harness, use the nearest equivalent or skip that lane.

| Policy label | Intent | Run on | Orca launch |
| --- | --- | --- | --- |
| **Haiku** — Claude Haiku 5.5 (Max) | Very direct / super defined; mechanical | **Claude Code** | `--agent claude --model claude-haiku-5-5 --effort max` |
| **Opus** — Opus 5.6 (High) | General code / some reasoning **and** UI work (default) | **Claude Code** | `--agent claude --model claude-opus-5-6 --effort high` |
| **Grok** — Grok 4.7 xHigh | Fallback for general code, UI, and docs when [Claude Code usage > 70%](#claude-code-usage--70) | **Grok CLI** (`grok-4.7`) | `--agent grok` with no `--model` or `--effort`. Orca rejects `--model` for `grok`, and `--effort` requires `--model`, so xHigh comes from `default_reasoning_effort = "xhigh"` under `[models]` in `~/.grok/config.toml`, set on both Orca hosts. Outside Orca, the flag is `--reasoning-effort xhigh` (alias `--effort xhigh`). `worker-start --agent grok` is verified on `agent-m1` through `worker_done`. On the M4 it is verified up to the worker's file write, because the M4 Grok account hit its free usage limit before `worker_done`. |
| **Sol** — GPT 6.2 Sol (High) | Code review only. Sol never codes outside the [raster image exception](#codex-raster-image-exception). | **Codex** | See the **Review** row. |
| **Opus 5.6 xhigh** | Large-work **Orca coordinator** default, and large reasoning / gnarly debugging until [Fable escalation](#fable-escalation) moves it (standalone or worker slice, not the coordinator) | **Claude Code** (driving Orca CLI as coordinator) | `--agent claude --model claude-opus-5-6 --effort xhigh`; coordinator only plans/dispatches/waits (does not integrate/validate) |
| **Fable** — Fable 5.2 (Medium → High/xhigh) | Large reasoning / gnarly debugging after two failed Opus 5.6 xhigh runs on the same slice, per [Fable escalation](#fable-escalation) (standalone or worker slice, not the coordinator) | **Claude Code** | `--agent claude --model claude-fable-5-2 --effort medium`, then escalate to **High** then **xhigh** one step at a time. Replan/split if still thrashing. **Not** the Orca coordinator default (**Opus 5.6 xhigh**) |
| **Review** (other model family) | A cross-model review is required for code changes, for script logic (including a script inside a skill), and for changes under this repo's `policies/`. Docs-only changes (playbooks, READMEs, prose, skill text with no scripts or code, and added, removed, or edited entries in an install list or manifest, such as a skill name in `scripts/install.sh`'s list or an entry in `manifest.json`), small pin bumps that pass [§11](#11-dependency-versions), and pure version-stamp refreshes under `policies/`, including eligible model bumps, as [fleet norms rule 9](fleet-norms.md) defines them, need none. For those, the repo's own checks passing (CI, or the no-CI checks in [fleet norms rule 9](fleet-norms.md)) is enough. When a review runs, Codex GPT 6.2 Sol High reviews Claude Code and Grok work, read-only, and Opus 5.6 High reviews Codex work. Same-family review and self-review don't count. The reviewer uses amillez-mode's [code-review brief](https://github.com/amillez/akit/blob/main/skills/amillez-mode/references/code-review.md), which defines a blocking finding. Code review means PR review, cross-model review of a diff, and the review step in babysit or proof. Codex writes only under the [raster image exception](#codex-raster-image-exception). | **Codex** (Claude Code when Opus reviews Codex work) | `--agent codex --model gpt-6.2-sol --effort high`, or `--agent claude --model claude-opus-5-6 --effort high` for Codex work. The reviewer runs as a second agent tab in the author's Orca worktree, with the code-review brief as `--prompt`. |

Bot orchestrators (Grok Bots) pick the harness from the lanes above. Claude Code (Opus 5.6) is the default for general code and UI. The Grok CLI (Grok 4.7 xHigh) takes over when Claude Code usage is above 70%. Claude Code (Haiku 5.5) takes super-defined work. When the **Review** row requires a code review, it goes to Codex (GPT 6.2 Sol, High, read-only).

**Proof before done** (see [agent proof feedback loop](../playbooks/agent-proof-feedback-loop.md)):

- **Thorough launch prompt.** Every Claude Code, Grok CLI, or Codex launch states goal, scope, skills to invoke by name, and the proof expected. See [thorough launch prompt](../playbooks/agent-proof-feedback-loop.md#thorough-launch-prompt).
- **amillez-mode is required for coding agents.** Every invoked coding agent, a single agent or an Orca worker, loads and follows the `amillez-mode` skill ([`amillez/akit`](https://github.com/amillez/akit/tree/main/skills/amillez-mode)). The launch prompt or worker brief names it explicitly. A prompt that does not name amillez-mode is not ready to launch. Grok Bots do not load amillez-mode themselves; knowing which skills to attach to prompts is one of their most important jobs, and `amillez-mode` is always first. This policy stays the source of truth for model lanes; the skill mirrors them.
- **Require proof.** Not done at green CI or changed files — done when the agent has produced and inspected task-relevant proof.
- **Flexible evidence.** Screenshots or videos for UI; logs, test output, exit codes, or traces for non-visual work. No screenshots for show.
- **The review guide is the PR description.** akit's [`review-guide`](https://github.com/amillez/akit/blob/main/skills/review-guide/SKILL.md) skill writes the PR body as the guide, with Mermaid diagrams and inline screenshots or video uploaded with `gh pr create --attach` or `gh pr edit --attach`. No Orca artifact, HTML file, or link-out. Never commit proof to git. See [review guide in the PR description](../playbooks/agent-proof-feedback-loop.md#review-guide-in-the-pr-description).
- **Prove on the real surface.** Launch the app, run a read-only doctor check, drive the real user path, and capture evidence, following the project's `verify-<app>` skill when the repo has one. See [prove and inspect](../playbooks/agent-proof-feedback-loop.md#prove-and-inspect).
- **Inspect proof against the success criteria.** The agent that drove the app reads every asset and reports pass or fail with specifics. A second judge is not required when the implementer already proved the change on device. A separate verification session is optional. If you start one, it only inspects proof and never implements, and you pick its model per task from the [agent chooser](#agent-chooser-examples).
- **Argent for RN/UI.** Use Argent CLI + MCP with provisioned simulators/AVDs on the session's host; skills alone are not enough. Stay within the host's simulator cap in the [host table](#host-table).
- **Mismatch → iterate or report the blocker with evidence.** Never claim "verified" without reading the proof.
- **Tear down after proof.** Shut down sims/emulators, dev servers, and matching Expo CLI processes (`expo/bin/cli`, `expo start`, `expo run`), then verify no used Metro port is listening. For Android jobs, also stop the Gradle and Kotlin daemons per [§12](#12-orca-hosts-and-resource-limits). See [teardown after proof](../playbooks/agent-proof-feedback-loop.md#teardown-after-proof).

**Amillez plugin before coding** (see [`amillez/akit`](https://github.com/amillez/akit) `scripts/ensure-install.sh`):

- **Host install.** Before coding on `agent-m1`, run `./scripts/ensure-install.sh` from the akit checkout (or `AMILLEZ_SKILLS_ROOT`). It installs the **core+mobile** groups at **`~/.claude`** and **`~/.agents`** (skills, user rules `amillez-models.md`, stamp) when they are missing and continues when they are present. Codex reads `~/.agents`; nothing goes under `~/.codex`. Refresh with `./scripts/update-install.sh` when policy or skills change or a human asks.
- **Project trees.** The plugin never installs into a project or worktree. A project may commit selected stack skills (e.g. `uniwind`) as a teammate mirror, not the whole mobile set. Project `verify-*` skills live in the repo.
- **Dispatch prompts.** Every Grok Bot dispatch prompt to a coding agent on `agent-m1` starts with the host ensure step, or the bot runs it before launch.
- **No install on the M4.** Bots never run the install or update scripts on the M4, and never change its logins. Sessions there use Agustín's own install and logins.

**Dispatch and worktrees** (see [agent dispatch lifecycle](../playbooks/agent-dispatch-lifecycle.md)):

- **Worktree per agent.** Dispatch each workstream into its own Orca worktree, created with `orca worktree create --repo name:<repo> --name <slug>` from an up-to-date base, and rename its branch to `agent/<bot>/<slug>` before the launch. Agents never work in the `main` checkout.
- **One coding agent per tree.** Parallel work uses separate worktrees with disjoint paths. A read-only reviewer tab in the same worktree is allowed.
- **Executors can run `agent-m1` Shell.** A Grok Bot parent or its **executor** Task subagent runs agent-m1 Shell/Read with `machineId` (`cbfdfd05-8447-4018-ad6b-26eb8a0e83b1`), so either can create the worktree and launch the coding session through Orca. They reach the M4 through Orca from `agent-m1` with `--environment m4`. Executors can't message other agents or read agent transcripts, so the parent bot does those. Recipe: [launch a coding session through Orca](../playbooks/agent-dispatch-lifecycle.md#launch-a-coding-session-through-orca).
- **Size gate before launch.** **Small** (single surface or package, one PR, clear blast radius, one focused session) → launch the matching agent from this chooser as one Orca session. No Orca Run, no orchestrator. **Large** (multi-surface, multi-package, parallelizable, multi-PR, multi-session, or unclear blast radius) → an **Orca** Run on the host picked per [pick a host](#pick-a-host), with an **Opus 5.6 xHigh** coordinator (`orca agent launch --agent claude --model claude-opus-5-6 --effort xhigh`). The coordinator only plans, dispatches, and waits. Workers implement, integrate, and prove, each with model and effort per slice from this chooser. Grok Bot ensures the amillez plugin and babysits the PRs. Do not collapse large work into one mega agent. **Needs parallel workers → Orca; one agent can own the whole loop but the work is long, cross-cutting, or reviewed after stepping away → the akit [`figure-it-out`](https://github.com/amillez/akit/blob/main/skills/figure-it-out/SKILL.md) skill.** Prerequisites and the Orca loop are in [big-work orchestration](../playbooks/big-work-orchestration.md).
- **Babysit until merged.** Bots own the workstream until `merged` or `discarded`; agent idle is not done. Bots babysit an open PR with PR-scoped GitHub event listeners, and every babysit routine deletes itself on the `pr-merged` or `pr-closed` wake. A babysitter starts one coding session per submitted review with every unresolved thread batched in, never one per inline comment. Launch prompts carry no Grok Bot webhook keys, and coding agents send no finish pings to a webhook. See [babysit until merged](../playbooks/agent-dispatch-lifecycle.md#babysit-until-merged).
- **Delete the session when the task is done.** When the PR merges or closes, or the task is abandoned, close the session's terminals, `orca worktree rm` its worktree, and delete its branch. Runtime teardown and Metro-port verification still apply. Leave nothing behind. See [delete the session when the task is done](../playbooks/agent-dispatch-lifecycle.md#delete-the-session-when-the-task-is-done).

**Permissions bypass on `agent-m1`, and on the M4 for Orca-launched bot sessions only**: Run Claude Code, the Grok CLI, and Codex with permission prompts disabled for unattended agent work. Use the CLI's skip-permissions flag (Claude Code), `--always-approve` or `--permission-mode bypassPermissions` (Grok CLI), or the equivalent sandbox bypass option (Codex) so agents are not blocked waiting for interactive approval. On both hosts, Orca adds `--permission-mode bypassPermissions` when `orca agent launch` or `worker-start` starts `grok`. The first launch per repo can show a one-time trust prompt, covered in the [launch recipe](../playbooks/agent-dispatch-lifecycle.md#launch-a-coding-session-through-orca). On the M4, pass the flag on each Orca launch of Claude Code or Codex, and on a manual `orca terminal create --command grok`. Never change global settings or `settings.json` there, and never disable prompts for Agustín's own sessions outside Orca. The one exception to the M4 rule is Grok's `default_reasoning_effort`, which Agustín approved on 2026-11-02. No other host gets the bypass.

**Coding agent launches** (eng-bot Mark's launch discipline, adapted):

- **Never omit model or effort.** Harness defaults are not the Agent chooser. Grok is the one exception, because Orca rejects both flags for `--agent grok`. Grok still runs at xHigh, set in `~/.grok/config.toml`.
- **Fast:** leave off unless the human explicitly asks.
- **Private-ref docs / knowledge PRs:** if the agent needs private reference repos, set up clone/ref access up front on the session's host. Do not expect the agent to invent trees without access.

### Start every coding session through Orca

- **Every coding session starts through Orca**, even a single session with no orchestration. Agustín and every bot can then reach it. This covers Claude Code (`--agent claude`), Codex (`--agent codex`), and the Grok CLI at xHigh (`--agent grok`) on every [Orca host](#12-orca-hosts-and-resource-limits). Commands for the M4 add `--environment m4`.
- **One Orca project per repo, many worktree sessions.** Register each repo in Orca once, from its main clone `~/agent-work/<repo>`. Never `orca repo add` a worktree path. Each session is an Orca worktree in that project, created with `orca worktree create --repo name:<repo> --name <slug>`. When the task is done (PR merged or closed), close the session's terminals, `orca worktree rm` it, and delete its branch.
- **Pre-Orca PR branches.** Some open PR branches have worktrees that predate this rule. Plain `git` is fine for merges and docs edits on such a branch. An AI session on it (Claude Code, Codex, or the Grok CLI) gets a fresh `orca worktree create` on the same branch instead of reusing the old worktree. The commands are in [launch a coding session through Orca](../playbooks/agent-dispatch-lifecycle.md#launch-a-coding-session-through-orca).
- **Reviews run in the same Orca worktree session as the main agent.** Start the reviewer as a second agent tab with `orca agent launch --worktree path:<main worktree>`. Never start a review in a new child worktree, so no `orca worktree create` and no `worker-start --worktree new-child` for reviews. Do not start a review with a direct `claude -p` or `codex exec` call.
- **Use the recipe.** It is in [launch a coding session through Orca](../playbooks/agent-dispatch-lifecycle.md#launch-a-coding-session-through-orca). Main clones stay under `~/agent-work`, session worktrees live where `orca worktree create` puts them, every prompt names amillez-mode first, and every launch passes `--model` and `--effort` from the lanes above (Grok takes neither and runs at xHigh from `~/.grok/config.toml`).

### Codex raster image exception

Codex writes only for a raster image edit, such as an icon or a screenshot, that needs Codex's image tooling. A scripted edit with ImageMagick or Python stays in the normal Opus 5.6 lane.

---

## 2. Default model posture

- Do not lock the session (or the org) to a single provider or a single frontier model.
- Escalate model, effort, or context **deliberately**, with a reason you can state in one sentence.
- Do not start on Opus xhigh, max effort, or max context "just in case." Fable runs only per [Fable escalation](#fable-escalation).

### Default picks

| Situation | Model (effort) | Harness | Notes |
| --- | --- | --- | --- |
| Very direct / super defined | **Claude Haiku 5.5** (**Max**) | Claude Code (`claude-haiku-5-5`) | Mechanical, files + success criteria clear |
| General code / some reasoning | **Opus 5.6** (**High**) | Claude Code (`claude-opus-5-6`) | Default for most implementation + light reasoning. **Claude Code usage > 70% → Grok 4.7 xHigh** on the Grok CLI (`grok-4.7`) |
| UI work | **Opus 5.6** (**High**) | Claude Code (`claude-opus-5-6`) | Product UI / visual taste. **Claude Code usage > 70% → Grok 4.7 xHigh** on the Grok CLI (`grok-4.7`) |
| Docs, knowledge, playbook, or policy PRs | **Opus 5.6** (**High**) | Claude Code (`claude-opus-5-6`) | Writing a human reads and acts on. **Claude Code usage > 70% → Grok 4.7 xHigh** on the Grok CLI (`grok-4.7`). Haiku is not for docs. |
| Large-work orchestration (needs orch) | **Opus 5.6** (**xHigh**) coordinator inside **Orca** | Claude Code + Orca CLI | Size gate → Orca Run. Workers: `worker-start --agent claude` + chooser model/effort, or `--agent grok` at xHigh for a general code, UI, or docs slice when Claude Code usage > 70%. Never `--agent codex`. Coordinator does not integrate/validate. |
| Large reasoning (standalone or worker slice, not the coordinator) | **Opus 5.6** (**xHigh**), then **Fable 5.2** (**Medium** → High/xhigh) | Claude Code (`claude-opus-5-6`, then `claude-fable-5-2`) | Hard single-agent reasoning. Fable only per [Fable escalation](#fable-escalation). Escalate Fable effort one step at a time. |

#### Fable escalation

Large reasoning and gnarly single-agent debugging start on Opus 5.6 xhigh. They move to Fable 5.2 only after two failed Opus 5.6 xhigh runs on the same slice. A run fails when it ends without a verified result on that slice. That means the fix or answer does not pass its repro or proof on the matching surface, or the run stalls, thrashes, or stops without one. A run stopped for an outside cause, such as a usage limit, a blocked host, or a tool outage, does not count. Difficulty alone never sends work to Fable. The rule holds for a standalone session and for a large-reasoning worker slice in an Orca Run. A [chat override](#13-overrides) that names Fable still wins for that ask.

#### Claude Code usage > 70%

Before launching a Claude Code lane (general code, UI, or docs), check plan usage on the host that will run it: run `/usage` (or `/status`) in a Claude Code session — it shows plan usage for the current window. If the current window is **above 70%**, route that task to **Grok 4.7 xHigh** on the Grok CLI instead (`orca agent launch --agent grok`). Inside an Orca Run, start that worker with `worker-start --agent grok`. Orca rejects `--model` and `--effort` for `grok`, so xHigh comes from `default_reasoning_effort = "xhigh"` under `[models]` in `~/.grok/config.toml`, set on both Orca hosts. Without the setting, the Grok CLI default is high. At or below 70%, stay on **Opus 5.6 High**. The Orca coordinator (Opus 5.6 xHigh) and the whole large-reasoning lane (Opus 5.6 xhigh, then Fable 5.2 per [Fable escalation](#fable-escalation), standalone or worker slice) are unaffected. If usage is exhausted on a general code, UI, or docs lane, say so and use the Grok lane rather than stalling. Codex is never the fallback, since Codex does not code outside the [raster image exception](#codex-raster-image-exception).

### Agent chooser examples

Use this when you need a pick, not a philosophy. Leave Fast off by default. Escalate **one knob at a time**. De-escalate when the hard part is done.

| Situation | Model | Effort | Harness | Notes |
| --- | --- | --- | --- | --- |
| Straightforward / super defined | **Claude Haiku 5.5** | **Max** | Claude Code | Files and success criteria are already clear. |
| General reasoning + implementation | **Opus 5.6** (usage > 70% → **Grok 4.7**) | **High** (Grok: **xHigh**, set per the [usage rule](#claude-code-usage--70)) | Claude Code (Grok: Grok CLI) | Default for most implementation + light reasoning. |
| UI work | **Opus 5.6** (usage > 70% → **Grok 4.7**) | **High** (Grok: **xHigh**, set per the [usage rule](#claude-code-usage--70)) | Claude Code (Grok: Grok CLI) | Product UI / visual taste. |
| Docs, knowledge, playbook, or policy PRs | **Opus 5.6** (usage > 70% → **Grok 4.7**) | **High** (Grok: **xHigh**, set per the [usage rule](#claude-code-usage--70)) | Claude Code (Grok: Grok CLI) | Includes gardens. Haiku is only for trivial mechanical chores, not docs. |
| Large-work orchestration (needs orch) | **Opus 5.6** (Orca coordinator) | **xHigh** | Claude Code + Orca | Prefer **Opus 5.6 xhigh** label. Workers via Orca `--agent claude` + chooser — not all Opus xhigh. Grok workers use `--agent grok` at xHigh for a general code, UI, or docs slice when Claude Code usage > 70%. Never `--agent codex`. Coordinator does not integrate/validate. |
| Large reasoning / gnarly escalate (standalone or worker slice, not the coordinator) | **Opus 5.6**, then **Fable 5.2** | **xHigh** (Fable: **Medium** → High → xhigh) | Claude Code | Fable only after two failed Opus 5.6 xhigh runs on the same slice, per [Fable escalation](#fable-escalation). Fable is not the Orca coordinator default. |
| Writing / agreeing on a plan | **Opus 5.6** | **High** (→ **xhigh** if architecture tradeoffs matter) | Claude Code | Use Opus when a human will read the plan. Do not implement in the same turn until the plan is agreed. |
| Mechanical chore (format, rename in known files, boilerplate with tests already green) | **Claude Haiku 5.5** | **Max** | Claude Code | Few edge cases, little verification needed. |
| Reflect on a finished session (explicit only) | Reviewers: **Opus 5.6** (general-code lane, usage > 70% → **Grok 4.7 xHigh** on the Grok CLI, read-only) ×2 + **GPT 6.2 Sol**; synthesizer **Opus 5.6**, falling back to **Grok 4.7 xHigh** when Claude Code is exhausted | Reviewers **High** (Sol and Grok: **xHigh**); synthesizer **xHigh** | Claude Code + Codex, plus the Grok CLI for the fallbacks | The akit [`reflect`](https://github.com/amillez/akit/blob/main/skills/reflect/SKILL.md) skill. Reviewer and synthesizer sessions start through Orca like any other session. Output is one PR for review or a garden hand-off. |

Concrete picks:

1. Rename a prop in `UserCard.tsx` and fix call sites in that folder → **Claude Haiku 5.5** (Claude Code), **Max effort**.
2. Auth broken for `@edu` emails; 12-line stack + `@` the auth folder → **Opus 5.6** (Claude Code), **High** (Claude Code usage > 70% → **Grok 4.7** xHigh on the Grok CLI). If two wrong fixes: new chat + plan, then implement again.
3. New to the monorepo — where should a billing webhook live / what breaks → read-only recon on **Opus 5.6** (Claude Code), **High** (> 70% usage → Grok 4.7 xHigh). Then a short plan before the build.
4. Draft a migration plan for splitting payments into a new service (a human will review / push back) → **Opus 5.6** (Claude Code), **High** (→ **xhigh** if architecture tradeoffs). Implement later against the agreed plan.
5. Huge flaky race across web + RN + API; intermittent → **Opus 5.6** (Claude Code), **xHigh**, debug/repro-first. After two failed Opus 5.6 xHigh runs on the same slice, escalate to **Fable 5.2**, **Medium** (→ **High** / **xhigh** if needed). After the root cause is pinned, drop to Claude Haiku 5.5 Max or Opus 5.6 High for the surgical fix.
6. Weekly garden PR that fixes stale version stamps and roster wording across `policies/` and `playbooks/` → **Opus 5.6** (Claude Code), **High** (> 70% usage → Grok 4.7 xHigh). Not Haiku, even when the edits look mechanical.

---

## 3. When to escalate

Escalate **one knob at a time**. Say why.

**Escalate the model** when:

- The task is wide, poorly bounded, or needs general reasoning across systems.
- The current model is spinning: wrong guesses, missed files, or a plan that does not survive contact with the repo.
- The human asked for a plan they will actually read, or for a hard architectural call.

**Escalate effort** when:

- The task is correctly scoped and the model is the right class, but it needs more tool loops to finish.
- Do not raise effort to compensate for a vague prompt. Clarify first.

**Lower effort** when (cost lever — as of Sep 2026 signals from Thariq / jxnlco):

- The task is mechanical, well-specified, and needs **less verification** or fewer edge cases (rename, format, straightforward refactor with tests).
- The agent is over-verifying routine work — extra file reads, redundant tool loops, "speedrun cheating" at low effort is often what you want.
- Do not raise effort to paper over ambiguity. Fix the prompt or plan first.

**Escalate context** when:

- The work is an extremely complex refactor with ongoing decisions in one thread.
- You still `@`-mention the files and folders that matter. A bigger window is not a substitute for anchors.

**Do not escalate** when:

- The ask is a small, local change.
- You have not scoped the files, success criteria, or repro.
- You only want faster output (that is Fast, not intelligence).

De-escalate as soon as the hard part is done. After a strong-model plan, implement with a lighter model (Claude Haiku 5.5 at Max for mechanical work, Opus 5.6 High for general implementation, or Grok 4.7 xHigh when Claude Code usage > 70%) unless the remaining work still needs complex reasoning.

---

## 4. Context hygiene

- **New chat per task.** Do not keep an eternal thread across unrelated jobs.
- `@`-mention the files, folders, logs, and past chats that matter. Do not dump a whole repo or a 30k-line file into the prompt.
- Paste only the relevant error lines, not the giant log.
- One task per turn. State success criteria ("done when…").
- If the thread has been compacted repeatedly or the agent is acting on blurry memory, **start a fresh chat**. Optionally `@` the old chat as a pointer, or carry a short written summary of decisions — not the whole transcript.
- Always-on rules ride every turn — keep them **short**; put long procedure in **skills** (lazy-loaded). Prefer Claude Code / Codex project skills over always-on rules.
- Do not enable MCPs you are not using. Audit unused ones.

---

## 5. Plan before build (non-trivial work)

For anything that is not a small, direct, already-scoped change:

1. **Recon** read-only when the area is unfamiliar.
2. **Plan** with a strong general-reasoning model. Get the shot clear: files, approach, risks, success criteria.
3. **Build** with an appropriate model against that plan.
4. Split a feature into subtasks. Do not ask one turn to "do the whole epic."

If the human's ask is vague ("fix auth"), **stop and clarify** or enter Plan mode. Do not explore the repo by guessing.

---

## 6. Cost visibility

You are billed for **tokens in and out of the model**, not for most harness/tool actions (search, grep, and similar were called out as free in the workshop). Output tokens cost more than input. Cache reads are cheaper than fresh input.

Do **not** freestyle this combo without a stated need:

- frontier / most expensive model
- plus max effort
- plus a fat always-on prompt
- plus an eternal chat

If spend looks wrong, inspect prompting and model class first. Workshop examples: ~10–12× from a vague vs specific prompt on the same model; ~175× when that stacks with the wrong expensive model. Each lever is modest (~12–15%); they compound.

---

## 7. Rules, skills, and MCP hygiene

- Keep always-apply rules **short**. They are prefix and are re-fed every turn.
- Prefer **skills** for playbooks, checklists, and long how-tos. The body loads when relevant.
- Do not change always-on rules mid-session unless you mean to. That busts provider cache. The blip is small — still switch model or provider when the task needs it.
- Disable unused MCPs. Extra tool surface is extra prefix and extra chances to wander.
- Do not paste huge files "for context." Point at them.

---

## 8. Integrations: MCP vs CLI

When both a dedicated MCP / connector and an ad-hoc CLI/`curl` path exist for the **same** service job, **prefer MCP**.

**Prefer MCP** when a connector exists (Notion, GitHub, Slack, X, etc.), when auth / pagination / structured results matter, or when bots should stay on the sanctioned tool surface (`GetDynamicTools` → `CallDynamicTool`) instead of scraping or inventing HTTP.

**Only exception:** a paid MCP with no credits left falls back to the web for that job. Return to the MCP when credits are back.

**X reads.** Grok Bots read public X (posts, users, search, trends, news) through the built-in free X connector. They don't scrape X, call the paid X API, or need an X connection. The built-in connector can't act as Agustín. DMs, bookmarks, and the home timeline need the X plugin, which can't post. Limits per user are 30 calls a minute, 1000 a day (UTC day), and at most 25 results per call.

**Third-party repos.** Use akit's [`draft-upstream`](https://github.com/amillez/akit/blob/main/skills/draft-upstream/SKILL.md) skill for every issue or PR to a repo outside `amillez`, `KaikuLabs`, and `Peersyst`. It drafts in the `amillez/<repo>` fork, and Agustín files upstream himself. Agents never write to the upstream repo.

**Third-party commits.** Commits meant for a third-party repo, including those on `amillez/<repo>` fork branches, are plain commits authored by Agustín's GitHub user (`amillez`), with no AI `Co-authored-by` trailer and no "Generated with" line in the commit message or PR body.

**Prefer CLI** when no MCP exists; for CLI-native host tooling (`git`, `gh` for forge ops already done that way, Orca CLI, Argent CLI, package managers); or for one-off scripts / pipes / batch shell MCP does not cover well.

**Anti-patterns:** signed-in browser or invented HTTP when an MCP exists; dual-pathing MCP + CLI for the same mutation without a reason; enabling unused MCPs (see §7).

Decision checklist: [MCP vs CLI](../playbooks/mcp-vs-cli.md). Source: [Friday digest 2026-09-18](../sources/friday-digest-2026-09-18.md).

---

## 9. Production vs throwaway AI code

[Boris Cherny's frame](https://x.com/bcherny/status/2098217571153838124) (Sep 2026): **both modes are valid** — pick explicitly before the agent starts. Throwaway work (spikes, mockups, one-off probes) can be a black box with low blast radius. Anything merged to `main` or touched again in six months is **production** and needs a **higher bar than human-written code**: reviewable, owned, tested, CI, and the cross-model review the [Review row](#1-coding-host-routing) requires.

If production agent output misses the bar, escalate model or effort, invest in skills/rules, or have the agent pay down debt — do not merge slop because it "mostly works."

---

## 10. Research hygiene

When researching **Anthropic / Claude tooling**, prefer primary builder accounts (e.g. [@ClaudeDevs](https://x.com/ClaudeDevs), shipping notes, official docs) over marketing accounts. Marketing posts lag product reality.

---

## 11. Dependency versions

This rule covers project dependencies in every repo: npm packages, Expo and React Native SDKs, CocoaPods, Gradle, and any other package a project declares.

- Install, bump to, or migrate to a version only when it is **at least 1 month old** (from its publish date) and has **no significant reported issues**. Significant issues are open regressions or crash reports in the issue tracker, or release notes or a follow-up patch that warn against the version.
- A newer version waits until it is a month old. Pick the newest version that passes both checks. Do not take `@latest` or `@next` blindly, and that includes skill steps such as `expo-upgrade`'s `npx expo install expo@latest`.
- Before the change, check the publish date (`npm view <pkg> time --json`, the GitHub release, or the CocoaPods or Maven publish date) and the issue tracker. State the version, its release date, and the issue check in the PR description.
- Where the package manager supports it, enforce the age check in config, for example pnpm `minimumReleaseAge: 43200` (30 days in minutes) in `pnpm-workspace.yaml`. See [hard constraints](../playbooks/hard-constraints.md).
- Host tooling on the Orca hosts (Claude Code, Codex, `gh`, Argent) is out of scope and keeps its own update rules.
- Skill or doc text copied from an upstream such as pstack is not a dependency, so the age rule does not apply to it. Its pin is tracked in the skill's `UPSTREAM.md` (for pstack, akit [`skills/amillez-mode/UPSTREAM.md`](https://github.com/amillez/akit/blob/main/skills/amillez-mode/UPSTREAM.md)) and moves with the weekly [pstack revisit](../playbooks/steal-from-pstack.md#upstream).

---

## 12. Orca hosts and resource limits

Coding sessions run on two Orca hosts. Bots pick one per [pick a host](#pick-a-host). Agustín picks his own host. Every limit is a number in the host table, so change it there. Launch commands, including `--environment m4`, are in akit's [Orca launches](https://github.com/amillez/akit/blob/main/skills/amillez-mode/references/orca-launch.md).

### Host table

| | `agent-m1` | M4 |
| --- | --- | --- |
| Role for bots | Default host | Overflow host, used when `agent-m1` is `blocked` or `busy` |
| Owner | Bots | Agustín. It is his day-job laptop. |
| Orca environment | Local runtime, no flag | `m4` (`--environment m4`) |
| Host id | `cbfdfd05-8447-4018-ad6b-26eb8a0e83b1` (Grok Bot `machineId`) | `bbe089fa-62c6-4081-8850-f3c23fd4d303` |
| Hardware | 16 GB RAM, 245 GB disk | Not recorded |
| Health check | `bash ~/agent-work/bin/host-health.sh` | `bash ~/orca/host-health.sh` |
| Disk hard stop (free space) | 30 GB | 30 GB |
| Busy (soft) when any of | 1-minute load per core at or above 1.0, memory free under 15%, swap used over 6 GB | Same as `agent-m1` |
| Simulator and emulator cap | 1 Android emulator | 2 iOS and 1 Android in total, Agustín's included |
| Off-limits to bots | Nothing beyond this policy | Agustín's own repos, checkouts, and credentials. Bots work only in Orca's worktree folder. |
| Secrets | Fleet secrets live here | None. Sessions use the `git`, `gh`, and agent CLI logins already on the M4. |
| Recheck interval while both hosts are blocked | 5 minutes | 5 minutes |
| Wait before messaging Agustín | 2 hours | 2 hours |
| Health checks | Ben | Ben |

Ben's health check script prints one JSON line with free disk, load per core, free memory, swap, booted simulators and emulators, free simulator slots, `status`, and `reasons`. Add `--human` for a readable summary. It exits 0 when `status` is `ok` or `busy`, 1 when `blocked` (under the disk hard stop), and 2 on a script error. The script holds the same numbers as this table. When a number changes, change both. Ben owns the script.

On 2026-10-24, `agent-m1` had about 34 GB free and the M4 about 40 GB. One Android build worktree takes about 9 GB, so Android work is the likeliest to hit the disk hard stop.

### Storage on agent-m1

On `agent-m1`, worktrees and all data that can be moved go on the external drive at `/Volumes/AgentData`. The drive holds:

- The T3 worktree directory.
- The Android SDK and AVDs.
- The `jobs`, `out`, and `tmp` folders of `~/agent-work`.
- The Gradle caches and wrapper, the React Native cache, and the npm cache.

**When the drive is not mounted.** The Android SDK and AVD paths are symlinks to the drive, so Android tools and Gradle builds that use the SDK stop working without it. The health check does not check the drive. Before Android work or other work that needs the drive, check that it is mounted, for example with `mount | grep -Fq ' on /Volumes/AgentData ('`. If it is not mounted, do not start that work. Mark that leg unproven and tell Ben. Do not recreate the data on the internal disk.

**What the disk hard stop covers.** On `agent-m1`, the health check reads free space on the internal disk only. The disk hard stop covers the internal disk, not `/Volumes/AgentData`.

### Pick a host

These rules are for bots. Before Agustín launches a session, akit shows him free disk, load, and running simulators as a warning that does not block the launch.

1. Run the health check on `agent-m1`. It is a plain shell check with no model run.
2. If `agent-m1` is `blocked` or `busy`, run the [finished-session cleanup](../playbooks/agent-dispatch-lifecycle.md#delete-the-session-when-the-task-is-done) there first, then check again.
3. If `agent-m1` is still `blocked` or `busy`, run the health check on the M4, through Orca with `--environment m4` or over ssh, per akit's [Orca launches](https://github.com/amillez/akit/blob/main/skills/amillez-mode/references/orca-launch.md). If the M4 is `blocked` or `busy`, run the finished-session cleanup there for bot sessions only, then check again. If the M4 is `ok`, run the session there.
4. If both hosts are still `blocked` or `busy`, wait. Recheck both at the recheck interval with the health check alone. After the wait in the host table, message Agustín once with both hosts' `--human` output.

Disk is a hard stop. Never start a session, a heavy build, or an emulator on a host the health check reports as `blocked`. Busy is soft. A short urgent fix may still start on a `busy` host.

### Simulators and emulators

`agent-m1` has 16 GB of RAM, and on 2026-10-10 three Android emulators plus Gradle and Kotlin daemons filled memory and disk, froze the host, and killed a Codex job with `ENOSPC`. The `agent-m1` Android cap comes from that incident.

- **Count what is running, not what bots started.** Before you boot a simulator or emulator, run the health check. `ios_slots_free` and `android_slots_free` count every simulator and emulator on the host, Agustín's included on the M4. Use `simfleet status` or `simfleet emu list` for claims when simfleet is up.
- **At the cap, move or wait.** On `agent-m1`, wait for a running emulator or reuse it through a simfleet claim. Never boot past the cap. On the M4, run the simulator task on `agent-m1` or wait. simfleet has no emulator-count setting today, so this check is the cap. If simfleet gains that setting, set the cap in its config.
- **Shut down only your own.** Bots shut down only the simulators and emulators they booted.
- **Android teardown.** When an Android job finishes, run `./gradlew --stop` in the project's `android/` directory to stop the Gradle and Kotlin daemons. Then shut down every simulator, emulator, and Metro or Expo server the job started, per the teardown rules in [§1](#1-coding-host-routing). Check with `pgrep -fl 'GradleDaemon|KotlinCompileDaemon'` and kill any daemon from this job that is still listed.
- **Tell Ben.** When Android work is done, tell Ben, the [infra bot](../playbooks/eng-team-of-bots.md#specialization), so Ben can clear caches safely.
- **Disk before heavy work.** Run the health check before a heavy build or an emulator boot. Heavy builds are a native iOS or Android build, `expo prebuild`, `pod install`, a Gradle build, and a full test matrix. If the host is `blocked`, run the finished-session cleanup first. If it is still `blocked`, ping Ben with the `--human` output and wait.

### Slim devices by default

On 2026-10-25, Agustín decided that both hosts run slimmed simulators and emulators by default. The tools are simfleet 0.1.1, simslim 0.14.0, avdslim 1.0.16, baguette, and scrcpy. Boot fleet devices with `simfleet sim boot` or `simfleet emu boot`, which slim them. Use a stock device only when the task needs something slim disables. akit's simfleet skill lists those features under "Go stock when the task needs what slim disables" in its [rules](https://github.com/amillez/akit/blob/main/skills/simfleet/SKILL.md#rules).

Ben measured the savings on 2026-10-25:

| | Stock | Slim |
| --- | --- | --- |
| iOS host footprint | 4.0 to 4.4 GB | 1.0 to 1.1 GB |
| Android cold boot | 4.2 GB | 3.2 to 3.7 GB |

- **Slim Android from boot.** Android slim helps only when it is on from boot. Slimming a running emulator saved nothing on `agent-m1`.
- **Restore for a stock baseline.** `simfleet sim boot --stock` only skips the auto-slim. For a stock baseline, run `simfleet sim restore <udid>` or `simfleet emu restore <avd>`.
- **Let an Android restore settle.** After `simfleet emu restore`, wait about 30 seconds and let adb sync before you shut the emulator down. If you shut it down sooner, the restore is lost.
- **Measure with the slim tools.** Use `simslim measure` or `avdslim measure`. Never sum process RSS.

**Open item, waiting for Agustín.** On 2026-11-02, `agent-m1` has two AVDs. `agent-Pixel7-api35` is untuned, with `hw.ramSize=2G` and `tuned: false` in simfleet. `agent-Pixel7-api35-fonts` is tuned, with `hw.ramSize=1536` and `tuned: true`. `tune-avd` (1536M RAM, Metal GPU) is not a rule until Agustín decides.

---

## 13. Overrides

This policy applies to **all agents**. It is not scoped to a team, product, or bot flavor.

- A **chat override** wins for that ask only ("use Fable", "stay in this thread", "skip the plan").
- Do not promote a chat override into standing policy. That takes a PR to this repo.
- If a playbook and this policy conflict, follow this policy for defaults, the playbook for the how-to, and the chat for the one-off.

---

## Related

- [Policy: Grok Bot fleet norms](fleet-norms.md)
- [Playbook: Model selection & token efficiency](../playbooks/model-selection-and-token-efficiency.md)
- [Playbook: MCP vs CLI](../playbooks/mcp-vs-cli.md)
- [Playbook: Eng team of bots](../playbooks/eng-team-of-bots.md)
- [Playbook: Agent dispatch lifecycle](../playbooks/agent-dispatch-lifecycle.md)
- [Playbook: Big-work orchestration](../playbooks/big-work-orchestration.md)
- [Source: workshop](../sources/cursor-model-selection-token-efficiency.md)
- [Source: research digest 2026-09-12](../sources/research-digest-2026-09-12.md)
- [Source: Friday digest 2026-09-18](../sources/friday-digest-2026-09-18.md)
