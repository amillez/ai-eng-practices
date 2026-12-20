# Agent proof feedback loop

Standing practice for eng work on the [Orca hosts](../policies/agent-use-policy.md#12-orca-hosts-and-resource-limits) (Claude Code, or the Grok CLI at xHigh, with Codex for review and the [raster image exception](../policies/agent-use-policy.md#codex-raster-image-exception)). Inspired by Lingxi's "complete feedback loop" — adapted to flexible proof.

Related: pstack's prove-it-works and verification-skill pattern — see [Steal from pstack](steal-from-pstack.md). Checks that must fail closed: [Hard constraints](hard-constraints.md).

## Rule

A coding agent is not done when CI is green or files changed. It is done when it has **produced and inspected** task-relevant proof that the ask was met.

## Choose proof by task type

- **Visual / UI**: screenshots (before/after when useful); screen recordings when a still cannot show the flow (animations, transitions, multi-step interactions). Prefer Argent skills: `argent-ios-simulator-setup` or `argent-android-emulator-setup` → `argent-react-native-app-workflow` → `argent-test-ui-flow` (or `argent-screenshot-diff`).
- **Multi-platform apps** (Expo/RN and similar): verify on **every supported platform** named in the task (typically iOS + Android). iOS-only or Android-only is not done unless the task explicitly scoped one platform.
- **Non-visual behavior**: logs, test output, CLI exit codes, network traces, profiler summaries — whatever a human would check.
- **Do not** attach screenshots for purely backend/logic changes just for show. Do not claim "verified" without reading the proof.

## Host

- **Only:** an [Orca host](../policies/agent-use-policy.md#12-orca-hosts-and-resource-limits), picked per [pick a host](../policies/agent-use-policy.md#pick-a-host), with simulators/AVDs already provisioned. Requires **Argent CLI + MCP** (`@swmansion/argent`) — skills alone are not enough.
- **Disk before each native build.** Right before each native build, run the host's health check from the [pick a host](../policies/agent-use-policy.md#pick-a-host) table, with `--disk-only`. A host whose script ignores the flag still prints `status` and `disk_free_gb`. Native builds include Android and iOS builds, `expo prebuild`, and `pod install`. If free disk is under the host's floor, run the [finished-session cleanup](agent-dispatch-lifecycle.md#delete-the-session-when-the-task-is-done) and check again. If it is still under the floor, don't start that leg. Mark it unproven in the Proof section, never as passed, ping Ben, and carry on with the rest of the session.

## Thorough launch prompt

A thin prompt produces thin proof. When a Grok Bot kicks off a coding agent on an Orca host, write the launch prompt so the agent can close the loop on its own. Every launch prompt **must** include:

1. **Goal / success criteria.** State what "done" looks like in observable terms. Not "fix the header" — "header title no longer truncates on iPhone SE; tapping back returns to Home."
2. **Scope and constraints.** Name the files, packages, or areas in play. Say what is off-limits (no dependency bumps, no API changes, don't touch `ios/Podfile`, etc.).
3. **Skills to invoke, by name.** Always name `amillez-mode` first. Then list the skills this task needs, using the [skill chooser](#skill-chooser) below. Include **craft** skills (how to build it) as well as **proof** skills (how to show it works). Tell the agent it may pick additional skills when the task clearly needs them, and to say which ones it used.
4. **Proof expected.** Spell out the exact evidence to return and inspect:
   - UI: before/after screenshots of named screens/states (or `argent-screenshot-diff` output).
   - Behavior: specific log lines, network requests, or profiler summaries.
   - Logic: the test command to run and the pass criteria (e.g. `yarn test src/cart` — all green, new test covers the empty-cart case).
5. **Host routing.** Note the host from [pick a host](../policies/agent-use-policy.md#pick-a-host) (Claude Code or the Grok CLI at xHigh, with Argent + provisioned sims/AVDs). Pick the harness per the [model lanes](../policies/agent-use-policy.md#default-picks) + Claude Code usage > 70% rule.

Do not launch until all five are in the prompt. If you cannot state the proof expected, the task is not defined enough to launch.

### Skill chooser

Match the task to every row that fits and name the union of those skills in the prompt. Most UI tasks match more than one row.

| Task smell | Required skills |
| --- | --- |
| Any coding task (single agent or Orca worker) | `amillez-mode` |
| RN UI, screens, native chrome (headers, tab bars, lists, forms) | `apple-design`, `react-native-best-practices` |
| Motion, gestures, sheet feel, spring or interruptible press motion, transitions, haptics | `animate-expo`, `apple-design` |
| Plain scale or opacity press feedback in a uniwind project | `uniwind` (`active:` variants), plus `apple-design` and `react-native-best-practices` as needed |
| Critiquing existing motion ("does this feel right?") | `review-animations` (+ `animate-expo` if also fixing) |
| Device proof (screenshots, flows, recordings) | Argent: `argent-ios-simulator-setup` / `argent-android-emulator-setup` → `argent-react-native-app-workflow` → `argent-test-ui-flow` (+ `argent-screen-recording` for motion) |
| Uniwind `className` work | `uniwind` |
| Any `.ts` or `.tsx` file | `typescript-best-practices` |

**Proof skills alone are never enough for feel-sensitive UI.** If the task touches sheets, motion, native chrome, or feel, include the craft skills above as well as Argent. A launch prompt that names only Argent skills for a sheet or animation task is incomplete. `review-animations` is not auto-invoked (`disable-model-invocation: true` upstream), so name it explicitly when you want a critique pass.

Example (bottom sheet with drag-to-dismiss): `Skills: amillez-mode, animate-expo, apple-design, react-native-best-practices, argent-ios-simulator-setup, argent-android-emulator-setup, argent-react-native-app-workflow, argent-test-ui-flow, argent-screen-recording; review-animations for a final motion critique.`

### Template

```text
Goal: <what done looks like, observable>
Scope: <files/areas>. Constraints: <what not to touch / limits>
Skills: amillez-mode, <craft skills from chooser>, <proof skills>. Use other skills if the task clearly needs them; list any you add.
Proof expected: <screenshots before/after of X | logs showing Y | run `<cmd>` and all pass>. Inspect the proof before reporting done; if it doesn't match, iterate or report the blocker with evidence.
Host: agent-m1 | M4 — Claude Code | Grok CLI xHigh — <pick + reason>
```

## Loop

1. Launch with a [thorough prompt](#thorough-launch-prompt) — success criteria, skills, and expected proof stated up front.
2. Implement.
3. Collect proof with Launch, Doctor, Drive, and Evidence ([prove and inspect](#prove-and-inspect)). Publish it in the PR description, which is the [review guide](#review-guide-in-the-pr-description).
4. **Inspect** proof against the success criteria. The coding agent that drove the app reads every asset, visual or not, and reports pass or fail with specifics.
5. If mismatch: follow up and repeat until proof matches — or report the blocker with evidence.
6. [Tear down](#teardown-after-proof) everything booted for the task.
7. Package repeated unblock steps into a skill/playbook note (avoid re-discovering env flakiness).

## Review guide in the PR description

The PR description is the review guide. akit's [`review-guide`](https://github.com/amillez/akit/blob/main/skills/review-guide/SKILL.md) skill writes it. There is no Orca artifact, no HTML file, no link-out, and no "Review guide" section with a URL. Nothing goes into git: no proof media on the PR branch and no `review.md`. Proof is never pushed to a media branch. The `media` branches in `KaikuLabs/favvy-app` and `Peersyst/near-mobile` stay as read-only history, not deleted and with no new pushes, so old PR images keep working. New proof uses `gh pr create --attach`, `gh pr edit --attach`, or `gh pr comment --attach`. Video is first-class proof for visual/UI flows when a still is insufficient.

The body has these sections, in this order:

1. Summary and risk.
2. What changed and why.
3. Blast radius.
4. Proof. Put the pass or fail against the success criteria next to each asset.
5. How to reproduce.
6. Review order. List critical files first, each linked to exact lines on the PR head.
7. Critical parts and why.
8. Diagrams, when the change spans modules or changes a flow.

Diagrams and media:

- Draw diagrams as Mermaid fenced blocks in the body, in the light theme. Make `%%{init: {'theme': 'default'}}%%` the first line of each block. Without it, GitHub draws the dark theme for a reader in dark mode. With it, the diagram stays light (verified on github.com in dark mode, 2026-11-12).
- Hand-built HTML or SVG diagrams are a fallback for when Mermaid is too limited. Export one as SVG or PNG and attach it like a screenshot.
- Screenshots and video must render in the description itself, never only behind a link. Save them under `~/agent-work/proof/<slug>/`. The akit install allows Claude Code to Read only that directory outside the working directories, so an auto-mode session does not stop on the first-read prompt while it holds a device.
- Write the body to a file in that directory and reference each asset as `![alt](./x.png)`. Pass absolute paths to `gh`, for example `proof_dir="$HOME/agent-work/proof/<slug>"` and then `gh pr create --body-file "$proof_dir/body.md" --attach "$proof_dir/x.png"`. `gh` resolves the two kinds of path differently. It resolves an `--attach` argument from the working directory. It resolves a relative reference inside the body file from the body file's directory first, then from the working directory. It uploads each attached file to `https://github.com/user-attachments/assets/<uuid>`, rewrites the matching reference in place, and appends an attachment the body does not reference.
- After each push, update the body in place with `gh pr edit --body-file "$proof_dir/body.md"`. Keep the user-attachments URLs already in the body, and pass `--attach "$proof_dir/<file>"` only for new or changed media.
- Never include secrets, tokens, or personal user data in screenshots.

`--attach` facts, checked 2026-11-12 against gh 2.103.3, the gh v2.99.0 release notes, GitHub's attaching-files docs, and the gh source, and rechecked 2026-12-21 against gh 2.108.0 (v2.107.0 added `--attach` to `gh pr review`; v2.104.0 to v2.108.0 change none of the limits or upload rules below):

- It needs gh 2.99.0 or later and write access to the repo. It takes PNG, JPEG, GIF, WebP, SVG, MP4, MOV, and WebM. Images and GIFs can be up to 10 MB each. One command takes up to 50 files.
- Uploads in a public repo open without sign-in. Uploads in a private or internal repo open only for people with access to the repo, so they do not render in email notifications either.
- GitHub.com and GitHub Enterprise Cloud support it. GitHub Enterprise Server does not.
- The upload endpoint accepts tokens from only some GitHub Apps. The Actions `GITHUB_TOKEN` is a GitHub App token, so attach from a bot host's `gh` login, not from CI.

## Prove and inspect

Prove the change on the real surface with the project's `verify-<app>` skill when the repo has one. Without one, run the same four steps by hand:

1. **Launch.** Start the app for verification and confirm it is ready. For Expo/RN, use Argent simulator or emulator setup.
2. **Doctor.** Run one read-only check that the instance is worth driving: process up, right build, port owned by this task. Run it again after any surprising drive.
3. **Drive.** Exercise the real user path with stable handles (accessibility labels, test IDs, routes), not internal setters or test-only endpoints. For Expo/RN, drive with Argent.
4. **Evidence.** Capture the action and the resulting state, plus side effects such as files written or requests sent. Screenshots, videos, logs, test output, and exit codes go in the Proof section of the [PR description](#review-guide-in-the-pr-description). Proof must be captured after the last UI-affecting commit. After any UI change, re-capture proof before calling the PR ready.

Then inspect the evidence against the success criteria in the launch prompt:

- The coding agent that drove the app inspects every asset and reports **pass or fail with specifics**: what matched, what did not, and which asset shows it.
- When the task matches a visual reference, the success criteria list per-element checks: each icon's glyph, relative sizes, presentation type, and native versus drawn chrome. Whoever inspects reports pass or fail per element, not an overall match.
- A second judge is not required when the implementer already proved the change on device.
- **Third-party 429.** A 429 from a third-party service is a hard stop for writes, with no retry loop. A read may back off once, then stop and mark it unproven. Proof behind a lock screen or a rate limit is marked unproven in the Proof section of the PR description and never counts as passed.
- A separate verification session is optional. Give it the success criteria and the PR link. It only inspects proof and never implements. Pick its model per task from the [agent chooser](../policies/agent-use-policy.md#agent-chooser-examples).

## Teardown after proof

Teardown is part of done — same bar as inspecting proof.

- After proof is collected and inspected, shut down what you started: iOS Simulator / Android emulator, Metro/dev servers, watchers, temporary tunnels — anything booted for the task.
- Prefer Argent/device skills to shut down cleanly (e.g. `stop-all-simulator-servers` scoped to the devices this session used). Otherwise quit the sim/emulator and kill leftover node/Metro processes for that workstream.
- For Expo/RN work, explicitly find and kill the matching `expo/bin/cli`, `expo start`, and `expo run` processes started for the worktree; do not rely only on `metro` or `Simulator` process-name patterns. Then verify that nothing is listening on every Metro port used (commonly 8081 and 8090). Ben's infra bot sweep of `agent-m1` is a backstop; the task owner still tears down.
- On macOS, review the matching PIDs before terminating them, then check the common ports (add any port the task used):

  ```bash
  pgrep -fl 'expo/bin/cli|expo (start|run)' || true
  # After confirming the matches belong to this worktree:
  pkill -TERM -f 'expo/bin/cli|expo (start|run)' || true
  for port in 8081 8090; do
    lsof -nP -iTCP:"$port" -sTCP:LISTEN || true
  done
  ```

  Empty `lsof` output for each used port is the teardown check. Do not leave sims or emulators running "for the next agent." The next workstream boots what it needs.
- For Android jobs, also run `./gradlew --stop` in the project's `android/` directory. See [Orca hosts and resource limits](../policies/agent-use-policy.md#12-orca-hosts-and-resource-limits).

## Skills allowlist

Only these skills are approved for launch prompts. Use each when its skill description matches the task, unless noted.

- `amillez-mode` (amillez skill, core). **Required** working mode for every coding agent, single agent or Orca worker. Name it in every launch prompt and worker brief. Grok Bots do not load it; attaching the right skills to prompts is one of their most important jobs, and `amillez-mode` is always first.
- **Argent** — all `argent-*` skills (device setup, interaction, UI flows, screenshot diff, profiling, recording, etc.); pick by description.
- `animate-expo` — building animations.
- `apple-design` — building UIs.
- `review-animations` (Emil) — reviewing / critiquing existing motion against Emil's craft bar. **Not auto-invoked** (`disable-model-invocation: true` upstream): name it explicitly in launch prompts for critique passes.
- `grill-me` (installs with `grilling`, which it forwards to). Settle a contested product or preference call that a prototype can't settle.
- `simfleet` (amillez skill, mobile). Boot, claim, and shut down simulators and emulators, and run worktree lanes with leased Metro ports, whenever `simfleet serve` is up or the project has `.sim-fleet/project.json`. Argent still drives the UI and captures proof.
- **Expo** (`expo/skills`):
  - `expo-dev-client` — build and distribute Expo development clients locally or via TestFlight for internal testing. For production TestFlight releases and store submission, use `eas-app-stores`.
  - `expo-upgrade` — per skill description: Expo SDK upgrades, dependency conflicts, deprecated packages, cache cleanup. The target SDK must meet the [dependency age rule](../policies/agent-use-policy.md#11-dependency-versions), not the skill's `expo@latest` or `expo@next` step.
- `react-native-best-practices` (`software-mansion-labs/skills`) — per skill description; use when writing, reviewing, or debugging ANY React Native or Expo code.
- `uniwind` (`uni-stack/uniwind`) — per skill description; use when building or debugging Uniwind `className` styling in React Native.
- `typescript-best-practices` (amillez skill, core). TypeScript type discipline for any `.ts` or `.tsx` file. Auto-loads by file path in Claude Code and by description in Codex. React Native library usage defers to `react-native-best-practices`.
- `orchestrate-agents`. Size gate, then Orca for large work, with the worker brief template (every brief names `amillez-mode`) and retry by failure mode.
- `create-verification-skill`, `maintain-verification-skill` (amillez skill, core). Generate and maintain a project's `verify-<app>` skill and feature map.
- `create-formal-verification-skill`, `maintain-formal-verification-skill` (amillez skills, core). Run only on an explicit slash command. Use them for a race, retry, state machine, parser, or invariant that tests rarely reach, and to bring the check back in line after the covered code changes.
- `statechart` (amillez skill, core, verbatim from pstack). Runs only on an explicit `/statechart`. Reads TLA+ results and models a feature that is mainly a state machine; pairs with `create-formal-verification-skill`.
- [`review-guide`](https://github.com/amillez/akit/blob/main/skills/review-guide/SKILL.md) (amillez skill, core). Writes the PR description as the [review guide](#review-guide-in-the-pr-description). Use it when you open or update a non-trivial PR, and skip it for docs-only PRs.
- `correct`, `blast-radius`, `reflect`, `show-me-your-work`, `figure-it-out`, `unslop` (amillez skills, core). Run each on an explicit slash command or when an amillez-mode trigger names it, not on every launch. `correct` for a mistake Agustín corrects a second time. `blast-radius` for a diff you don't trust. `reflect` when Agustín asks to reflect on a session. `show-me-your-work` for long, autonomous, or later-reviewed work. `figure-it-out` for long single-agent work no narrower playbook fits. `unslop` for any prose surface. See [steal from pstack](steal-from-pstack.md).
- `draft-upstream` (amillez skill, core). Loads by description when an agent drafts an issue or PR for a third-party repo. It opens the draft only in the `amillez/<repo>` fork and hands Agustín the text to file. It never writes to the upstream repo. Required for every third-party issue or PR per the [agent use policy](../policies/agent-use-policy.md#8-integrations-mcp-vs-cli).
- [`sharpen`](https://github.com/amillez/akit/blob/main/skills/sharpen/SKILL.md) (amillez skill, core). Runs only on an explicit `/sharpen`. It answers four questions about a task (what a top professional would add, the rawest material to start from, their methods and tools, and an outside check that the result is right). Then it returns only a rewritten prompt, which asks the agent to prototype any choice an experiment can settle, and does not do the task.
- [`reframe`](https://github.com/amillez/akit/blob/main/skills/reframe/SKILL.md) (amillez skill, core). Runs only on an explicit `/reframe`. It teaches the expert words for what the operator is building (8 to 12 ranked terms, each with a checked real source, plus terms from neighboring fields). Then it rewrites the operator's description with those words.
- `setup-amillez-models` (amillez skill, core). Install or refresh the Claude Code and Codex model-lane rules that mirror the [agent use policy](../policies/agent-use-policy.md#default-picks).
- **Native / Nitro** (only when building native modules): `api-design`, `build-nitro-modules`, `cpp`, `kotlin`, `swift`, `react-native-mmkv`, `nitro-fetch`, `react-native-vision-camera`; pick by description.

### Skill store

Canonical install/update lives in the private repo [amillez/akit](https://github.com/amillez/akit). **Before coding on `agent-m1`, run `./scripts/ensure-install.sh`**. Skip it on the M4, which keeps Agustín's own install. It ensures **core+mobile** on the host at `~/.claude` / `~/.agents` (no `~/.codex`, never into the project tree) and continues when already present. Use `./scripts/install.sh` for a full install and `./scripts/update-install.sh` / `./scripts/update-upstream.sh` to refresh or pull upstream updates. Machines should not hand-duplicate skill folders.
