# Agent dispatch lifecycle

How bots dispatch work to coding agents: projects, worktrees, and teardown.

Standing stack: the [Orca hosts](../policies/agent-use-policy.md#12-orca-hosts-and-resource-limits), `agent-m1` by default and the M4 as overflow, running Claude Code (default coder), the Grok CLI (Grok 4.7 xHigh when Claude Code usage > 70%), and Codex (code review only, plus the [raster image exception](../policies/agent-use-policy.md#codex-raster-image-exception)). Every session starts through Orca, per [start every coding session through Orca](../policies/agent-use-policy.md#start-every-coding-session-through-orca). Dispatch = Grok Bot → Orca coding session → proof → PR → teardown. Host rules: [agent use policy](../policies/agent-use-policy.md#1-coding-host-routing).

## Units

- **Task** — one ask with success criteria + proof type (bot chat + [thorough launch prompt](agent-proof-feedback-loop.md#thorough-launch-prompt)).
- **Workstream** — one git branch + one worktree + one agent session.
- **Project** (optional) — multi-task effort; thin tracker later (Notion).
- **Size gate → direct agent or Orca Run.** **Small** → corresponding agent (Haiku/Opus/Grok) as one Orca session ([launch recipe](#launch-a-coding-session-through-orca)); no Orca Run. **Large / needs orch** (multi-surface, multi-package, parallelizable, multi-PR, multi-session, unclear blast radius) → eng bot kicks an **Opus 5.5 xhigh** coordinator inside **Orca** (`run-create` → tasks → `worker-start` Claude Code, or the Grok CLI on Grok 4.7 xHigh for a general code, UI, or docs slice when Claude Code usage > 70% → `check --wait`). See [big-work orchestration](big-work-orchestration.md) · [Orca orchestration](https://www.onorca.dev/docs/cli/orchestration).

## Worktrees on an Orca host

Layout:

```text
~/agent-work/
  <repo>/                  # main clone = the repo's one Orca project, sync/human only, agents do not work here
~/orca/workspaces/<repo>/
  <slug>/                  # one workstream = one Orca worktree = one branch (agent/<bot>/<slug>)
```

Rules:

1. **On dispatch:** fetch, then create the session as an Orca worktree and launch the agent per [launch a coding session through Orca](#launch-a-coding-session-through-orca), from an up-to-date base (usually `main`).
   - **One Orca project per repo.** Register the main clone once. Never `orca repo add` a worktree path, since that makes a new project for every session and nothing removes it.
   - `orca agent launch` starts Claude Code in a new Orca worktree with no "Workspace not trusted" prompt (verified 2026-10-24), so do not edit `~/.claude.json`.
2. **Ensure the amillez plugin on `agent-m1` before coding.** Skip this step on the M4, which keeps Agustín's own install. Run [`amillez/akit`](https://github.com/amillez/akit) `scripts/ensure-install.sh`. It installs **core+mobile** at `~/.claude` and `~/.agents` (plus user rules and stamp, nothing under `~/.codex`) and continues when already present. Refresh with `scripts/update-install.sh` when policy or skills change or a human asks. Never install the plugin into the worktree. A project may commit selected stack skills (e.g. `uniwind`) as a teammate mirror, not the whole mobile set. Project `verify-*` skills stay in-repo. **Grok Bot dispatch prompts to coding agents on `agent-m1` include this host ensure step first.**
3. **One coding agent per worktree.** The reviewer tab from [review in the same worktree session](#review-in-the-same-worktree-session) is the one second agent allowed, and it does not write. Parallel work = Orca `worker-start` with disjoint paths (`--worktree new-child`, max 2 under disk pressure) or sequential `--worktree current`. Never two coding agents on one checkout — see [Worktrees and disk](big-work-orchestration.md#worktrees-and-disk).
   - Before launch, pick the host per [pick a host](../policies/agent-use-policy.md#pick-a-host). It covers free disk, load, and running simulators. The health check's `auth` field can falsely report `logged-out`, so that field alone is never a reason to block a session. Confirm first with `grok models`, or the matching command for the other CLI, `claude auth status` or `codex login status`.
4. **PR is the exit artifact.** Its description is the review guide, with the proof inline (see [agent proof feedback loop](agent-proof-feedback-loop.md)). Proof is captured after the last UI-affecting commit, per [prove and inspect](agent-proof-feedback-loop.md#prove-and-inspect).
   - akit's [`review-guide`](https://github.com/amillez/akit/blob/main/skills/review-guide/SKILL.md) skill writes the description. Screenshots and video are uploaded inline with `gh pr create --attach` or `gh pr edit --attach`, never committed to git. See [review guide in the PR description](agent-proof-feedback-loop.md#review-guide-in-the-pr-description).
5. **After merge, close, or abandon:** delete the session per [delete the session when the task is done](#delete-the-session-when-the-task-is-done). Close its terminals, `orca worktree rm` the worktree, and delete its branch. Leave nothing behind.
   - Workstream teardown also covers sims/emulators, Metro/dev servers, watchers, and tunnels, not only the worktree. See [Teardown](#teardown) and [teardown after proof](agent-proof-feedback-loop.md#teardown-after-proof).
6. **No long-lived dirty trees.** If blocked, mark blocked with evidence; park or discard. No zombies on disk.

## Executor vs parent on `agent-m1`

Grok Bot **executor** Task subagents can pass `machineId` to Shell and Read, so they run on `agent-m1` as well as on the box.

- The **parent** Grok Bot or its executor runs `agent-m1` Shell/Read with `machineId` (agent-m1 = `cbfdfd05-8447-4018-ad6b-26eb8a0e83b1`). Either can create the worktree on m1 and launch the session through Orca.
- Executors can't message other agents or read agent transcripts. The parent bot sends those messages and reads transcripts.
- Executors also handle `gh`, API, and box work.

## Launch a coding session through Orca

Every coding session starts through Orca, even without orchestration, so Agustín and every bot can reach it. Each repo is one Orca project, and each session is an Orca worktree in it. Recipe (parent or executor Shell with `machineId`, after the host ensure step):

```bash
orca repo list --json | jq -r '.result.repos[].path'   # once per repo: is ~/agent-work/<repo> listed?
orca repo add --path ~/agent-work/<repo> --json        # only if it is not
git -C ~/agent-work/<repo> fetch origin
W=$(orca worktree create --repo name:<repo> --name <slug> --no-parent --json | jq -r .result.worktree.path)
git -C "$W" branch -m agent/<bot>/<slug>
orca agent launch --agent claude --worktree path:$W --surface terminal \
  --model claude-opus-5-5 --effort high \
  --prompt "Use amillez-mode first. <thorough launch prompt>" --json
```

Rules:

- `orca repo add` takes only the main clone, `~/agent-work/<repo>`. Never pass it a worktree path.
- `orca worktree create` checks out `origin/main` into `~/orca/workspaces/<repo>/<slug>` on branch `amillez/<slug>`, because Orca prefixes the branch with the repo's git username. Rename it to `agent/<bot>/<slug>` before the launch. Orca follows the rename. `--no-parent` keeps the session out of the caller's Orca lineage.
- **Existing branch.** For a session on a branch that already exists, such as a [pre-Orca PR branch](../policies/agent-use-policy.md#start-every-coding-session-through-orca), create the worktree from that branch, switch to it, and delete Orca's placeholder branch. Orca follows the switch (verified 2026-10-30, Orca 1.4.237). Git refuses a branch that another worktree has checked out, so first commit or push what is left in the old worktree and run `git -C <old worktree> switch --detach`.

  ```bash
  W=$(orca worktree create --repo name:<repo> --name <slug> --no-parent --base-branch origin/<branch> --json | jq -r .result.worktree.path)
  git -C "$W" switch <branch>
  git -C "$W" branch -D amillez/<slug>
  ```
- Pick `--agent`, `--model`, and `--effort` from the [lanes table](../policies/agent-use-policy.md#1-coding-host-routing). Always pass `--model` and `--effort`, except Grok (`--agent grok`), which takes neither. Orca rejects `--model` for `grok`, and `--effort` requires `--model`. Grok gets xHigh from `default_reasoning_effort = "xhigh"` under `[models]` in `~/.grok/config.toml`, set on both Orca hosts. `--model` is the full id, never an alias such as `opus`.
- `--surface terminal` makes the session a terminal, so `orca terminal` commands can address it. The launch JSON returns its handle at `result.outcome.handle`. List live sessions in a worktree with `orca terminal list --worktree path:<worktree> --json`.
- **Grok trust prompt.** The first `--agent grok` launch per repo can show a one-time "Do you trust the contents of this directory?" prompt, even with the permissions bypass. Answer it with `orca terminal send --terminal <handle> --text y`.
- **M4.** Run on the M4 only when [pick a host](../policies/agent-use-policy.md#pick-a-host) sends the session there. Add `--environment m4` to each `orca` command. From `agent-m1` on 2026-11-02, `orca worktree create`, `orca repo list`, and `orca terminal list` worked with the flag, and `orca agent launch --environment m4 --agent grok` failed with `agent_launch_replay_unsupported` (`agent-m1` Orca 1.4.237, M4 Orca 1.4.246, likely version skew, unconfirmed). The verified Grok launches on the M4 ran Orca locally there. Terminal handles belong to the environment that issued them. On the M4, run `git` only inside the session worktree. Agustín's own clones back the Orca projects there, so never `orca repo add`, fetch, or run any other `git` command in them.
- **Lost launch reply.** Re-issue the same command from the same directory with `--retry-launch <operationId>` from the error. Never retry as a fresh launch.
- Then arm hop-1 finite settle-watch per standing skill `agent-m1-completion-ping` / [Babysit until merged](#babysit-until-merged).
- **agent-m1 disconnected.** If Grok Bot shows `agent-m1` disconnected, do not relaunch jobs. Orca sessions keep running locally on `agent-m1`, so wait for the reconnect, then check them with `orca terminal list --json`.

### Review in the same worktree session

When the [Review row](../policies/agent-use-policy.md#1-coding-host-routing) requires a review, start the reviewer as a second agent tab in the same Orca worktree session as the main agent, with `--worktree path:<main worktree>`. Never start a review in a new child worktree. Do not use `orca worktree create` or `worker-start --worktree new-child` for a review, and do not start one with a direct `claude -p` or `codex exec` call.

```bash
orca agent launch --agent codex --worktree path:$W --surface terminal \
  --model gpt-6.2-sol --effort high --prompt "<review brief>" --json
orca terminal wait --terminal <handle> --for tui-idle --json
orca terminal read --terminal <handle> --json
```

For Codex-authored work, launch `--agent claude --model claude-opus-5-5 --effort high` instead. The review brief is amillez-mode's [code-review brief](https://github.com/amillez/akit/blob/main/skills/amillez-mode/references/code-review.md), and it tells the reviewer to stay read-only.

## Lifecycle

```text
intake → thorough prompt (skills + proof) → provision worktree
  → ensure amillez core+mobile (host) → agent runs
  → collect & inspect proof → open PR → checks, plus review when required
  → merge | changes-requested | abandon → teardown worktree
```

Statuses: `queued` → `running` → `needs-proof` → `ready-for-review` → `merged` | `blocked` | `discarded`

The [Review row](../policies/agent-use-policy.md#1-coding-host-routing) says which PRs need a cross-model review.

When the size gate says large/needs-orch, a parent **Orca Run** with an **Opus 5.5 xhigh** coordinator fans out Dispatches before integrate/prove; babysit still owns the landing PR(s) until terminal. Small work skips the Orca Run. See [big-work orchestration](big-work-orchestration.md).

## Restate reports before acting

When the ask comes from a bug report, an issue, a user-feedback message, or a chat thread, the launcher (Grok Bot or an eng bot) passes the raw report or a link to it in the launch prompt and asks the agent to restate the underlying issue in plain words before any code. The launcher does **not** add its own hypothesis or suspected cause. A guess in the prompt anchors the agent and hides misreadings. Put the success criteria, skills, and proof type in the prompt as usual. If the launcher already has evidence (a stack trace, a failing command, a bisect result), include it labeled as evidence, not as the diagnosis. Read the agent's restatement first and correct a misreading before it builds. amillez-mode's Bug fix and Investigation playbooks start with the same restate step.

## Teardown

After proof, the task owner shuts down the iOS Simulator, Android emulator, Metro/dev servers, watchers, and tunnels started for the worktree. For Expo/RN work, also find and kill the matching `expo/bin/cli`, `expo start`, and `expo run` processes — they may not match `metro` or `Simulator` filters — then verify that no process is listening on every Metro port used (including 8081 or 8090). Ben's infra bot sweep of the Orca hosts is a backstop, not a substitute for the task owner's teardown. Use the [copy-pasteable check](agent-proof-feedback-loop.md#teardown-after-proof). For Android jobs, also run `./gradlew --stop` per [Orca hosts and resource limits](../policies/agent-use-policy.md#12-orca-hosts-and-resource-limits).

### Delete the session when the task is done

When the PR merges or closes, or the task is abandoned, delete the session. The Orca project for the repo stays.

```bash
W=$HOME/orca/workspaces/<repo>/<slug>; br=agent/<bot>/<slug>
for h in $(orca terminal list --worktree path:$W --json | jq -r '.result.terminals[].handle'); do
  orca terminal close --terminal "$h" --tab --json
done
orca worktree rm --worktree path:$W --json
git -C ~/agent-work/<repo> branch -D "$br"                 # if it is still listed
git -C ~/agent-work/<repo> push origin --delete "$br"      # if the remote branch is still listed
```

- `orca worktree rm` removes the checkout and its git worktree. It also deletes the local branch, but it can keep one it cannot prove merged, such as a branch with an unpushed commit. If `git branch --list "$br"` still shows it, delete it with `git branch -D`. Skip `push origin --delete` when GitHub already deleted the branch on merge.
- **On the M4**, add `--environment m4` to the `orca` commands, and skip the two `git -C ~/agent-work/<repo>` lines, since Agustín's own clones back the projects there. Delete the remote branch from the `agent-m1` main clone instead. If `orca worktree rm` leaves the local branch on the M4, leave it and say so in the report. To verify, use only `orca worktree list --environment m4 --json`, `orca terminal list --environment m4 --json`, and `git ls-remote` from `agent-m1`. Routine runs can't reach the M4 through Orca to verify, so a worker that used the M4 records its teardown in the task: the worktree, terminals, simulators or emulators, and the disk freed.
- The removal can finish a few seconds after the command returns. Check after that: `orca worktree list --json` and `git -C ~/agent-work/<repo> worktree list` no longer list the path, `git branch --list "$br"` and `git ls-remote --heads origin "$br"` print nothing, and `orca terminal list --json` lists none of the session's handles.

## Babysit until merged

1. **Own the workstream until a terminal status.** Terminal = merge, close, or abandon. Agent idle or session settle is not done. The bot merges only per [fleet norms rules 8 and 9](../policies/fleet-norms.md).
   - **Real base.** Right before any sync or merge step, re-read the base with `gh pr view <n> --json baseRefName`. Never trust the base recorded at launch. On `Peersyst/near-mobile` the base is `next`, and `main` is for prod and hotfixes only, so never open a `main`-into-`next` sync PR automatically.
2. **Hop 1 — session settle: arm a finite settle-watch.** Do not rely on silent background Shell wakes alone. The bot arms a finite weekday `*/10` Europe/Madrid routine that checks the coding session on its Orca host, **must message** the user on settle, block, or deadline, then deletes itself. See standing skill `agent-m1-completion-ping`. A routine run cannot create, update, resume, or enable routines, so the settle-watch hands back to the parent bot, which arms hop 2 and does any re-arming.
   - **Blocking waits.** No blocking wait over about 45 minutes; use a finite watch instead. Wait with a PID file and `wait <pid>`, or match processes with `pgrep -f '[p]attern'`. `wait` works only in the shell that started the job. From another shell, use the bracketed pattern, which keeps the waiting command from matching itself.
   - **Handoff.** When the session settles with a PR open, the settle-watch run reports the babysit spec to the parent bot: the repo, the PR number, and the listener events (the default pack, always including `pr-merged` and `pr-closed`). The parent bot arms the babysit from that spec and confirms that it exists, per item 3.
   - **No self-edits.** Settle-watch and babysit routines never pause, resume, or edit their own routine. The self-delete at the end is the only change a routine makes to itself.
   - **Isolated private repos.** For an isolated private repo such as `KaikuLabs/favvy-app`, the settle-watch reads the PR body before review and checks it for host or fleet references: disk numbers, host names such as `agent-m1` or `m4`, and bot names. If it finds one, its report names it, and the parent bot sends the coding agent back to remove it before review.
3. **Hop 2 — PR open: switch to GitHub listeners.** Babysit with PR-scoped GitHub event listeners (review, CI, push, `pr-merged`, `pr-closed`), not polling. `pr-merged` and `pr-closed` are always in the pack. Listeners do not reliably self-delete on merge, so every babysit routine prompt says explicitly to delete its own routine on the `pr-merged` or `pr-closed` wake. Launch prompts carry no Grok Bot webhook keys, and coding agents send no finish pings to a webhook. After setting up the PR watch, the bot lists its routines and listeners, confirms the listener for this PR exists with the right PR number and events, and says so in its report. If setup fails or the listener is missing, the bot tells the user and quotes the error. It never stays quiet or assumes the watch works.
4. **Match the PR on every listener wake.** On every GitHub listener wake, confirm the event's PR number matches this workstream's `pr_number`; ignore cross-PR payloads.
5. **Do not stop at settle.** While the PR is OPEN and review threads are unresolved, do not delete the settle-watch or stop babysitting just because the coding session finished.
6. **Filter listener noise, keep watching.** Empty-body COMMENTED reviews and agent fix-ack replies on unresolved threads can wake as review-commented. Stay quiet on pure noise, but do not treat it as a hard failure that abandons babysit. Coding sessions post thread replies with `gh` as `amillez`. A wake whose only new activity is in-thread replies from the session the bot launched, with no new review and no new reviewer comment, is a no-op. Start no session and leave the Amillez Tasks card unchanged. The filter also applies before any thread reply, by the bot or a session it launched. If the thread already has our reply for that head SHA or event, and no newer reviewer comment, post nothing. Real feedback still follows item 7.
   - **Own pushes.** The session log is the source of truth. A push counts as ours only if the babysit can match its head SHA to a SHA our session pushed. The `amillez` author proves nothing either way. Any push the babysit can't match stays Agustín's, and the babysit treats it as a human change it must not overwrite.
7. **Apply Agustín's review comments once per submitted review.** Start a coding session only after a review is submitted, never one per inline comment. Before the launch, check `orca terminal list --worktree branch:<branch> --json` for a busy session on the PR's branch, and never reuse a busy session. Batch every unresolved thread into one session. No asking permission, no "I'll follow it" chatter. Ping only for real blockers, requested settle/proof results, or merge/close. Carve-out: a comment that can only be met by overriding platform behavior (new native module, dependency patch, native build change, dynamic font linking) ships the platform default plus a thread reply that names the override's cost. Build the override only on the reviewer's go.
8. **Changes requested or CI fails → follow up.** Send the coding agent back in, or open a follow-up workstream. Never go silent. Rounds of agent code review follow the [round cap](https://github.com/amillez/akit/blob/main/skills/amillez-mode/references/code-review.md#review-rounds) in amillez-mode's code-review brief.
9. **Tear down in two stages.** Sims, emulators, dev servers, and matching Expo CLI processes go when proof is done; PR listeners and worktree stay until terminal. On terminal, the babysit routine deletes itself, and the bot sweeps any stale babysit routines left for the merged or closed PR. Verify every Metro port used is no longer listening.
10. **Keep status current.** `blocked` is not terminal — report it with evidence and keep watching or close it out.

Related: the coding agent's side of a babysit (what it does when sent back with review comments or red CI) is the amillez-mode [Babysit playbook](https://github.com/amillez/akit/blob/main/skills/amillez-mode/playbooks/babysit.md). The bot side stays here.

## Checks where a repo has no CI

[Fleet norms rule 9](../policies/fleet-norms.md) says when these checks count as CI and how to post the results. Check out the exact PR head and run the repo's commands from its root:

- `amillez/akit`: `scripts/check-links.sh && scripts/test-install.sh && scripts/test-statechart.sh`
- `amillez/ai-eng-practices`: `scripts/check-links.sh`

A new push needs a new run on the new head.

## Roles

- **Eng bots (Mark / Sam / Emily):** write the prompt, pick skills and proof type (always attach `amillez-mode` for coding agents; knowing which skills to attach is one of the bot's most important jobs), start the agent on the host picked per [pick a host](../policies/agent-use-policy.md#pick-a-host), follow up, verify proof and the PR the agent opens, babysit it until merged or closed, tear down. Responsibility ends at merge/teardown, not at agent launch.
- **Coding agent:** works only in its own workstream, under `amillez-mode`, and opens its PR. Never merges, arms auto-merge, or closes the PR. Bots merge per [fleet norms rules 8 and 9](../policies/fleet-norms.md).
- **Jarvis:** postmortems when the lifecycle breaks (merged without proof, orphan worktrees).

## Do not

- Use Cursor cloud agents, Cursor Projects, My Machines, `register-worker-dir`, Composer, or Grok 4.6. No Cursor path is allowed.
- Skip the size gate: Orca Run for a rename, or one mega-agent for large multi-surface work. Small → direct agent; large → Orca + Opus 5.5 xhigh coordinator (see [big-work orchestration](big-work-orchestration.md)).
- Merge outside [fleet norms rules 8 and 9](../policies/fleet-norms.md).
- Paraphrase a report into your own diagnosis in the launch prompt. Pass the raw report and ask for a restatement.
- Let agents share the `main` checkout.
- Run `orca repo add` on a worktree path, or leave a session's worktree, terminals, or branch behind after its task is done.
- Put two coding agents in the same worktree.
- Leave sims, emulators, or dev servers running after proof.
- Delegate a message to another agent, or a transcript read, to a Grok Bot **executor** Task subagent. The parent bot does those.

## Related

- Orca `worker-start` readiness timeouts and the one-time Orca host install: [big-work orchestration](big-work-orchestration.md).
