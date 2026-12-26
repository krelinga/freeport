# Freeport: implementation plan

This plan turns the [high-level design](high-level-design.md) into ordered milestones for one person. It assumes you have read the design and links to it instead of repeating it.

**How to use it.** Read [Decisions needed](#decisions-needed) first, then open the milestone you are on. Each milestone has a goal, dependencies, work items, and exit criteria that are a command, a test, or something you can observe. Security properties have IDs (`SEC-n`) and are defined once, in [Security requirements](#security-requirements).

**Conventions.**

- Size is relative: S, M, L.
- **Unverified** marks a claim that could not be confirmed from documentation or source. Every one is assigned to a spike or a test, and they are collected in [Unverified claims](#unverified-claims).
- Branches in this repo are named `drydock/<type>/<name>`, for example `drydock/feat/egress-proxy`.
- This repo is public. Spike notes, fixtures and logs committed to it must not contain real addresses, hostnames, tokens or account details.

**Contents:** [Milestones at a glance](#milestones-at-a-glance) · [Decisions needed](#decisions-needed) · [M0](#m0-hand-run-spikes) · [M1](#m1-repository-foundation) · [M2](#m2-freeport-vm-and-egress-proxy) · [M3](#m3-proxmox-client-and-vm-lifecycle) · [M4](#m4-workspace-bring-up-and-credentials) · [M5](#m5-task-gate-and-first-pull-request) · [M6](#m6-steering-loop) · [M7](#m7-repo-onboarding-merging-and-releasing) · [M8](#m8-operations-drills-and-pilot) · [Components](#component-breakdown) · [Security requirements](#security-requirements) · [Testing](#testing-strategy) · [Operations](#operations) · [Risks](#risks) · [Design gaps](#gaps-and-contradictions-in-the-design) · [Unverified claims](#unverified-claims)

## Milestones at a glance

| | Milestone | Size | Depends on | Ends when |
| --- | --- | --- | --- | --- |
| M0 | Hand-run spikes | L | D3 for one repo | Seven spike notes are committed and their go/no-go results are known |
| M1 | Repository foundation | M | Plan approval for the dev container, repo rules and CI. M0 for the first Go code | The dev container, CI, repo rules and copied packages are in place |
| M2 | Freeport VM and egress proxy | M | M1, S1, S2 | An agent-side client can reach allowlisted hosts and nothing else |
| M3 | Proxmox client and VM lifecycle | L | M1, S1. M2 for its on-host checks | A VM can be created, isolated, checked and destroyed by one command |
| M4 | Workspace bring-up and credentials | L | M2, M3, S2, S4, S7, D5, D9 | Claude Code completes a prompt inside a repo's dev container on an agent VM |
| M5 | Task gate and first pull request | L | M4, S6, D2, D4, D6 | A labelled issue becomes a pull request, and every refusal case refuses |
| M6 | Steering loop | M | M5 | An owner's comment changes an open pull request |
| M7 | Repo onboarding, merging and releasing | M | S5, S6 and D3 for the scripts. M5 for the check. D1 for unattended merging | One repo has the full rule set, checked by a command |
| M8 | Operations drills and pilot | M | M6, M7 | Every runbook has been executed once and a pilot repo has run on real issues |

M2 and M3 can be built in either order or together. The first two items of M7 can run alongside M2 to M5.

## Decisions needed

These belong to the owner. The plan gives a recommendation and shows what can proceed without an answer. The first two are the design's Open items. The rest are its open questions, plus questions this plan raises.

| ID | Decision | Needed by | Recommendation and reason | What proceeds without it |
| --- | --- | --- | --- | --- |
| D1 | **Merge gating** (Open) | M7, last item | Let GitHub enforce it, not Freeport. Use a ruleset with required checks, no general approval, and code-owner review on protected paths, where a new push cancels the approval. Anything Freeport itself decides can be skipped, because the agent's token can [merge a pull request with Contents write alone](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps). Depends on S6 row g. | Everything except M7's last item. Until then every merge needs the owner's approval of the commit being merged. |
| D2 | **VM lifetime** (Open) | M5 | One VM per task, where a task lasts from the label until its pull request is merged or closed. Stop the VM while it waits for the owner. A compromise or a broken environment then ends with the task, and there is no cleaning step to get wrong. S2 measures the cost, which is a cold bring-up per task. If that turns out to be unbearable, choose per repo. | M1 to M4. The lifecycle code takes a VM key and does not care whether it names a repo or a task. |
| D3 | **What agent repos publish** | S5 for the first repo, M7 for the rest | Start with a repo that publishes one artifact type to one destination. The answer decides how strict D1 must be. | Everything except the publish job. |
| D4 | **Task flow details** | M5 (label, window), M6 (progress, reviews) | Label `freeport:go`. Window of 10 minutes, as the design says. One status comment that Freeport edits in place. Review comments follow the same owner-only rule as other comments. | M1 to M4. The label and window are config values. |
| D5 | **Claude token procedure** | M4 | One token per repo if S4 shows tokens can be revoked one at a time, otherwise one for all of Freeport. One per VM is not practical, because minting a token needs a browser sign-in. Let repos share one if monthly rotation becomes a burden. Fallbacks are in [S4](#s4-revoke-a-claude-token). | M1 to M3. |
| D6 | **Token reach** | First run on text you did not write (M5) | Do not put a setup token from the account Drydock uses into a VM running untrusted text until S7 passes. | M1 to M4, using trusted repos and prompts. |
| D7 | **Scope split** with Drydock's untrusted tier | Before M8 | Repos nobody reviews go to Freeport. Drydock keeps the narrower tokens and the branch ruleset for its own repos. Build an egress proxy once, here. | Everything. It changes no work item here. |
| D8 | **Template build and refresh** | M3 | A script in this repo that the owner runs on the Proxmox host. It starts from a distribution cloud image and produces a numbered template. Freeport's API token cannot modify templates. | S1 uses the first version of the script. |
| D9 | **Does the agent's GitHub token get Pull requests write?** | M4 | No. The agent pushes a branch, and Freeport opens the pull request and posts comments for it. Reason in [M4](#agent-github-token). This narrows a Proposed item and changes who performs step 4 of the [task flow](high-level-design.md#task-flow-issues-and-pull-requests), not what the owner sees. | M1 to M3. The permission set is one map in config. |
| D10 | **VS Code on agent repos** | First manual change in an agent repo | Do not attach it to anything built from an agent repo, even in a fresh VM. Use SSH, `tmux` and a terminal editor. The repo itself can carry the attack ([S3](#s3-attach-vs-code-through-the-jump-host)). If the owner wants VS Code anyway, it is an accepted risk with the conditions in S3. | Everything. |
| D11 | **Docker-in-Docker in Freeport's own dev container** | M1, first item | No. Reason in [W1.1](#w11-dev-container-for-this-repo). | Everything. |
| D12 | **What starts a publish.** Changes a detail of a Decided item | S5 | The owner runs the release workflow by hand, after merging the release pull request. The design uses the release event, which [the agent's own token can produce](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps). To keep the event, limit it to public repos, make the owner a required reviewer, turn on immutable releases (files must then be attached before the event), and have the workflow accept only the commit described in [S5](#s5-workflows-repo-and-one-frozen-caller). | Everything except the publish job. S5 tries the recommendation on a throwaway repo. |

**Proposed items.** The plan builds on all six. S1 and S2 are what confirm the isolation boundary, substrate and egress items. GitHub authentication and "no other secrets" are confirmed in M4. The rule that Freeport's own repo is supervised takes effect in M1. If a spike contradicts one of them, stop and take it to the owner.

## M0: hand-run spikes

**Goal.** Find out whether the design's assumptions hold before writing code. Size L. S5 needs D3's answer for one repo. Nothing else is needed.

S1 to S5 are the [design's next steps](high-level-design.md#open-questions-and-next-steps), in its order. S6 and S7 are additions. S2 needs S1, S3 needs S2, and S6 rows i, k and l need S5. The rest can run at any time.

Write each result to `docs/design/spikes/NN-<name>.md` with the date, versions, commands run, what was observed, and a verdict. Use throwaway repos and trusted content only.

**Exit criteria for M0**

- [ ] Seven spike notes are merged, each with a verdict of pass, pass with changes, or fail.
- [ ] Every row in [Unverified claims](#unverified-claims) assigned to a spike has an answer.
- [ ] Any fail has a decision from the owner recorded in the note.

### S1: template and isolated bridge

**Do**

1. Create a VLAN-aware bridge on the Proxmox host with no ports and no address. Disable IPv6 on the bridge interface.
2. Before enabling the firewall at datacenter level, add your workstation to the `management` IP set. [Enabling it blocks traffic to the host by default](https://pve.proxmox.com/pve-docs/chapter-pve-firewall.html), so keep a console open.
3. Write `template/build.sh` (D8): distribution cloud image, Docker, devcontainer CLI, no guest agent. The script puts the template in its own pool. The template's network card gets `firewall=1`, `link_down=1`, and a **quarantine tag** that no other VM uses. Put the firewall rules on the template: outbound, allow only the proxy port and drop the rest; inbound, allow only SSH. [A clone copies the template's firewall file](https://github.com/proxmox/pve-firewall/blob/master/src/PVE/Firewall/Helpers.pm).
4. Create a pool for templates, a pool for agent VMs, a role for each, a user and a privilege-separated token. Grant only what the table shows.
5. Create a small temporary VM with one card on the agent bridge as a trunk, and VLAN subinterfaces inside it. This stands in for the Freeport VM.
6. Using only the token, clone twice, set each clone's tag, address and SSH key, read the config back, then start them.
7. Run the checks under **Pass** by hand.

| Path | Privileges | Why this narrow |
| --- | --- | --- |
| `/pool/<templates>` | `VM.Clone`, `VM.Audit` | In the agents' pool, `VM.Allocate` would [let the token delete the template](https://pve.proxmox.com/pve-docs/api-viewer/index.html). A pool also covers later templates without new grants. |
| `/pool/<agents>` | `VM.Allocate`, `VM.Audit`, `VM.PowerMgmt`, `VM.Config.*` as needed for Cloudinit, Network, CPU, Memory, Disk, Options | Agent VMs only |
| `/storage/<agent storage>` | `Datastore.AllocateSpace` | |
| `/sdn/zones/localnetwork/<bridge>/<tag>` for each tag, including quarantine | `SDN.Use` | [Proxmox checks the tag path for a tagged card and the bridge path for an untagged one](https://github.com/proxmox/pve-guest-common/blob/master/src/PVE/GuestHelpers.pm). Never grant it on the bridge itself or any LAN bridge. |

The untagged case matters. On a VLAN-aware bridge, [a card with no tag joins every VLAN](https://github.com/proxmox/pve-common/blob/master/src/PVE/Network.pm). A clone started before its tag is set would see every agent VM.

**Record:** Proxmox version and storage type, the exact working ACL list, template build steps, time from clone to SSH, how the trunk was configured, and clock offset after a pause and after running overnight.

**Pass**

- With the VMs' Proxmox firewall switched **off**, so the VLAN is what is being tested: no frames from VM A reach VM B. Try unicast with a static neighbour entry, broadcast, IPv6 multicast, and double-tagged frames, and watch with `tcpdump` on B. As a control, put both on one tag and confirm `tcpdump` does see them.
- With both on one tag and the firewall back **on**, A still cannot connect to a listener on B on any port except the proxy's and SSH. That shows the backstop works by itself.
- From VM A, nothing answers on the Proxmox host, including its IPv6 link-local address, and nothing answers on the LAN.
- With the token, these are refused: attach an untagged card, attach a LAN bridge, change or delete the template, touch any VM outside the pool.
- The clock stays correct with no NTP, using the [KVM PTP clock](https://github.com/torvalds/linux/blob/master/drivers/ptp/Kconfig) as a [chrony `refclock`](https://chrony-project.org/doc/latest/chrony.conf.html). **Unverified** on the chosen image. Cloud kernels leave out some drivers.

**If it fails**

| Failure | Change |
| --- | --- |
| VLAN separation leaks | One bridge per agent VM, created in advance as a fixed set. Only the lease code in M3 changes. |
| Per-tag `SDN.Use` does not hold | Keep the read-back check in M3 as the only guard, and record that a stolen token can attach a VM to the LAN. |
| No PTP clock | Freeport sets the time over SSH at start and hourly. Do not open an NTP port on the agent side. |
| Trunk to the Freeport VM does not work | One card per VLAN, added by hand up to the limit of network cards per VM. This caps the number of agent VMs. |

### S2: proxy, `devcontainer up` and Claude Code

**Do**

1. Run stock [Smokescreen v1](https://github.com/stripe/smokescreen/tree/v1) on the stand-in Freeport VM with a hostname allowlist. It denies private address ranges by default.
2. Configure the proxy everywhere it is needed: the [Docker daemon](https://docs.docker.com/engine/daemon/proxy/), the [Docker client config](https://docs.docker.com/engine/cli/proxy/) (which sets the variables in containers and builds), the shell environment, and `apt`. The devcontainer CLI [reads the proxy variables for its own downloads](https://github.com/devcontainers/cli/blob/main/src/spec-utils/httpRequest.ts). Node's built-in `fetch` needs [`NODE_USE_ENV_PROXY=1`](https://nodejs.org/api/cli.html).
3. Run `devcontainer up` on three configurations: a plain image, a Dockerfile with Features, and one that uses Compose or Docker-in-Docker.
4. Start from an empty allowlist and add hosts as they are refused. Do not start from the [default cloud list](https://code.claude.com/docs/en/cloud-environments#default-allowed-domains). It includes wildcards where anyone can register a name, such as `*.amazonaws.com` and `*.googleapis.com`.
5. Run `claude -p` inside each dev container with a setup token and a trusted prompt.

**Record**

- Hosts needed, grouped by phase: bring-up, Claude Code, and each package manager. Claude Code itself needs [`api.anthropic.com`](https://code.claude.com/docs/en/network-config#network-access-requirements). Check which others are requested with `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`.
- Tools that ignore proxy settings, and the fix for each.
- **How Claude Code gets into the dev container.** The design says both that the template holds it and that it runs inside the dev container. Try a pinned binary in the template, mounted read-only with `devcontainer up --mount`. If a base image cannot run it, fall back to a pinned npm install. The [official Feature](https://code.claude.com/docs/en/devcontainer) installs the latest version and cannot be pinned.
- What happens when `remoteUser` is root. `bypassPermissions` mode [refuses to run as root](https://code.claude.com/docs/en/permission-modes#skip-all-checks-with-bypasspermissions-mode).
- Versions used, which become the pins for M1 and M4.
- Cold and warm bring-up time, peak memory and disk. This decides VM size and informs D2.
- One `--output-format stream-json` run each for success, a failed tool call, and an invalid token, with anything private removed. These become test fixtures.

**Pass:** all three configurations come up, and Claude Code edits a file and commits, with no route from the VM except the proxy.

**If it fails**

| Failure | Change |
| --- | --- |
| Some tools cannot use a proxy | Build those layers in CI and pull the image. If that is not enough, the alternative is transparent proxying, which needs a gateway and DNS in the VM. That reverses a Proposed item, so ask the owner. |
| Claude Code cannot work through the proxy | Stop. The design has no other route. |

### S3: attach VS Code through the jump host

**Do:** use a trusted repo. Connect with `ssh -J` through the stand-in Freeport VM, then with Remote-SSH, then attach to the dev container. Keep agent and credential forwarding off.

**Record:** the SSH config that worked, which hosts [VS Code Server and extensions need](https://code.visualstudio.com/docs/setup/network) or whether [`remote.SSH.localServerDownload`](https://code.visualstudio.com/docs/remote/ssh) avoids them, and whether forwarding is really off (`ssh-add -l` and a `git push` in the container both fail).

**Known concern.** Drydock has already measured that [code in an attached container can run commands on the laptop](https://github.com/krelinga/drydock/blob/main/docs/design/spikes/05-vscode-extension-host.md) (row 5). The laptop is on the LAN and holds the owner's logins. Agents write the repo's `devcontainer.json`, extension list and code, so a fresh VM is no safer: the design says [isolation follows the repo](high-level-design.md#threat-model). That is D10. Accepting the risk should mean attaching only from a laptop profile that holds nothing else, or only at a commit the owner has read in full.

**Pass:** the connection works without adding hosts to agent VMs' allowlist.

**If it fails, or the D10 recommendation is accepted:** `ssh -J` with `tmux` and `devcontainer exec` is the manual path. Nothing in M1 to M8 depends on VS Code.

### S4: revoke a Claude token

This is the go/no-go for the design's token handling. [`claude setup-token`](https://code.claude.com/docs/en/authentication#generate-a-long-lived-token) prints a one-year token. The CLI has [no way to list or revoke them](https://github.com/anthropics/claude-code/issues/57400), and no official page found for this plan says how to. **Unverified** whether revocation works, and how fast.

**Do:** mint tokens T1 and T2. Confirm each works with a real `claude -p` request, because [`claude auth status` reports a made-up token as signed in](https://github.com/krelinga/drydock/blob/6cac75c343f2f970f5bcbc580a681e501292192f/docs/design/spikes/12-token-reach.md) (row O.6). Revoke T1 from the account's settings. Retry T1 every minute until it fails or an hour has passed. Then try T2. Revoke T2 while a long session is using it.

**Record:** where the revoke control is, what it lists, time until T1 fails, the exact error (expected: ["OAuth token revoked"](https://code.claude.com/docs/en/errors)), whether T2 and the owner's normal login survived, and what the running session did.

**Pass:** T1 stops working within minutes, and T2 and the normal login do not.

**If it fails.** Claude authentication is a Decided item, so this goes to the owner as a flagged concern and M4 cannot exit without an answer.

| Result | Options |
| --- | --- |
| Revoking one token revokes all | Keep one shared token. Rotation stops every agent VM. |
| Revocation never takes effect | (a) A Console API key with a spend limit, which costs money per use. (b) Keep the token on the Freeport VM and have a small local endpoint add it to requests, so VMs never hold it. **Unverified** whether subscription tokens can be used this way or whether the terms allow it. (c) Accept the exposure: a leaked token would spend the subscription's usage until it expires. |

### S5: workflows repo and one frozen caller

**Do:** create the public workflows repo with a reusable CI workflow and a reusable release workflow, following the [design](high-level-design.md#workflow-ci-publishing-and-merging). Add a caller to one throwaway repo. Release once. Then try to break it.

**Settle and record**

- **What starts a publish (D12).** The release event is not a gate. `contents: write` can [publish, edit, delete and recreate releases](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps), and a tag rule protects tags, not releases. Build this instead:
  1. On each push to the default branch, release-please only keeps its pull request up to date, using [`skip-github-release`](https://github.com/googleapis/release-please-action).
  2. The owner approves and merges that pull request. The files it changes are protected paths.
  3. The owner runs the release workflow by hand on the default branch. Starting it needs Actions write, which the agent's token does not have. Give it its own caller file with `workflow_dispatch` as the only trigger, so no merge can start it. The workflow builds the commit that last changed `.release-please-manifest.json`, which only release pull requests change. It takes the version from that file, stops if the tag exists, publishes, and only then creates the tag and the GitHub release. It compares the release's files with what it built, because the agent can edit a draft.
- **Which identity release automation uses.** Try the workflow's `GITHUB_TOKEN` first. The owner must then [approve the CI run of each release pull request](https://docs.github.com/en/actions/concepts/security/github_token), and the token must be able to bypass M7's branch and tag rules, which is **unverified** on a personal repo. If that does not work, use a small release App with its key in a second environment, limited to the default branch.
- **Environment secrets.** They must be named on the job in the called workflow, and the [caller must still pass them](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows). Mark them `required: true`, or a mistake gives an empty value silently.
- **Reference used by callers.** A commit SHA is safest but needs an edit in every frozen caller for each change. The design wants one review to cover every repo, so use a `v1` tag that only the owner can move. Pin third-party actions inside by SHA.
- **Plan limits.** On private repos, [protected branches and code owners](https://docs.github.com/en/get-started/learning-about-github/githubs-plans) and [environment secrets](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments) need a paid plan, and required reviewers on environments are not available below Enterprise.

**Pass:** a release publishes; the build job's log shows a read-only token and no secrets; a job on any branch but the default one that asks for the environment is refused; nothing the agent's token does to tags or releases starts a publish.

**If it fails:** if environment secrets do not reach the called workflow, move the publish job into the frozen caller. If release-please cannot be split this way, replace its release step with a short script in the workflows repo. The script must also replace the `autorelease: pending` label, or release-please [opens no further release pull requests](https://github.com/googleapis/release-please/blob/main/src/manifest.ts).

### S6: GitHub gate probe

**Do:** register a development App with the permissions planned in [M4](#agent-github-token), install it on a throwaway public repo with the planned rulesets, and run each row using an installation token. Record the status code and body. The results become contract tests in M5 and M7.

| # | Attempt | Wanted result |
| --- | --- | --- |
| a | Edit the owner's comment on a pull request, with Pull requests write | Expected to **succeed**: [anyone with write access can edit comments](https://docs.github.com/en/communities/moderating-comments-and-conversations/managing-disruptive-comments), and the author still shows as the owner. Record what GraphQL's `editor` and `lastEditedAt` show. |
| b | The same, with Contents write only | Refused |
| c | Edit an issue's body and title before and after labelling | Body edits show in `lastEditedAt`, title edits as a separate `RenamedTitleEvent`. Record timestamp precision. |
| d | Apply the go label with the App | The event names the bot as actor |
| e | Change a file under `.github/workflows/`: by push, by the Contents API, by renaming, by deleting, and by merging a fork's pull request that changes one | Refused. The last is **unverified**. |
| f | Merge the default branch into an agent branch when the default branch has newer workflow files | Must **succeed**, or agents cannot resolve conflicts. **Unverified**. |
| g | With zero required approvals, code-owner review on, and stale approvals dismissed: (1) merge a change to a protected path; (2) have the owner approve one, push another commit, then merge; (3) the same, with the owner approving from a page opened before the push; (4) merge an unprotected change | 1 to 3 refused, 4 allowed. **Unverified** with zero approvals. |
| h | Create tags `v9.9.9` and `latest`, create a release with a new tag, and publish a draft whose tag does not exist yet | All refused by the tag ruleset. The last two are **unverified**. |
| i | Imitate a release pull request: matching branch name, title and body, with and without the `autorelease: pending` label | No release without the label. From [release-please's source](https://github.com/googleapis/release-please/blob/main/src/manifest.ts), it looks for merged pull requests with that label and does not check the author. |
| j | Report a passing commit status with the name of a required check, using a credential that has `statuses: write`, such as the owner's login | Recorded but not counted, because the rule [names GitHub Actions as the source](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) |
| k | Publish a draft whose tag exists, delete a release and recreate it on the same tag, change a draft's target commit, and replace a file on a published release | The first three probably **succeed**, and must start no workflow. The last is refused once [immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases) are on. |
| l | Start the release workflow, merge an agent's change, and push to or rename an existing branch outside `freeport/**`, including release-please's | All refused except the merge, which must start no publish |

**If it fails**

| Failure | Change |
| --- | --- |
| g, part 1 | D1 needs another mechanism. Use a required check in the frozen caller that compares changed paths with a list in the workflows repo and runs no repo code. |
| g, part 2 or 3 | Require one approval on everything plus approval of the last push, as Drydock does, and keep D1 closed. |
| e | The `.github/` code-owner rule becomes the only protection. It is in the plan either way. |
| f | Freeport performs that merge itself with a separate short-lived token, or the owner does it. |
| h or k | Treat tags and releases as written by the agent, and tell anyone who installs from them. Publishing itself does not depend on them. |
| l | Stop. The release gate in D12 does not hold. |

### S7: token reach

**Do:** run the owner rows of [Drydock's Spike 12](https://github.com/krelinga/drydock/blob/6cac75c343f2f970f5bcbc580a681e501292192f/docs/design/spikes/12-token-reach.md) with its existing harness. All of them are still owed. Documentation says a setup token [cannot start Remote Control](https://code.claude.com/docs/en/authentication#generate-a-long-lived-token), but not what else the API accepts from it.

**Record:** the result of each row, in Drydock's report, linked from here.

**Pass:** the report's own condition holds. The token can neither list nor steer other sessions, and fetches no connectors.

**If it fails:** do not use the shared account's token in agent VMs. The options are a separate Claude account or a Console API key. Both are the owner's call.

## M1: repository foundation

**Goal.** A repo where supervised sessions can write and test Freeport's code. Size M. W1.1 and W1.2 contain no Freeport code and depend only on plan approval, so they can run alongside M0. W1.3 is the first Go code and waits for M0's exit, because the design puts the spikes before any code.

### W1.1: dev container for this repo

This is the first item because no Go code can be built without it. **Today the repo has no dev container.** It holds only the README and the design docs, so Drydock runs it in its [default container](https://github.com/krelinga/drydock/blob/main/internal/provision/provision.go), a plain Debian image without Go, Node or Docker.

Three environments are easy to confuse:

| Environment | Defined by | Runs where | Trust |
| --- | --- | --- | --- |
| **This repo's dev container** (this item) | `.devcontainer/` here | Drydock, supervised | Trusted code, no production secrets |
| Agent VM template | `template/build.sh` (S1, M3) | Proxmox | Generic, holds nothing project-specific |
| Agent repos' dev containers | Each repo's own `devcontainer.json` | Inside an agent VM | Untrusted input |

**Contents**

| Item | Why | When |
| --- | --- | --- |
| Base image `mcr.microsoft.com/devcontainers/base:noble`, default user | Same as [Drydock's own](https://github.com/krelinga/drydock/blob/main/.devcontainer/devcontainer.json). Do not set `updateRemoteUserUID: false`. Drydock [cannot start a container whose user has a different ID from its own](https://github.com/krelinga/drydock/blob/main/docs/deploy/first-deployment.md). | Now |
| Go 1.27, pinned to match `go.mod` | The copied packages declare `go 1.27`, and Smokescreen v1 declares 1.26 | Now |
| `golangci-lint` pinned, with a committed config | Drydock installs it but its CI runs only `gofmt` and `go vet`. Start with the default linters. | Now |
| `shellcheck`, `actionlint` | The template and install scripts, and this repo's workflows | Now |
| C compiler | `go test -race` [needs cgo and a compiler](https://go.dev/doc/articles/race_detector). The shipped binaries do not. | Now |
| OpenSSH client and server | SSH tests run a real `sshd` on loopback as the test user | Now |
| `git`, `gh`, `jq`, `sqlite3`, `socat` | Copied tests use `git`. Drydock's `gh` wrapper needs a real `gh` behind it. The rest are for inspecting state and probing sockets. | Now |
| Go module and build cache volumes, named with `${devcontainerId}` | Faster rebuilds. The ID keeps two workspaces from sharing a volume, and Drydock asks for host-access approval without it. Drydock's file also shows why the parent directories must be re-owned on create. | Now |
| `devcontainer-lock.json`, generated by the CLI | Pins Features. Never edit it by hand. | Now |
| Node and `@devcontainers/cli`, pinned | Only for refreshing recorded `devcontainer up` output. Tests read the recordings. | After S2 fixes the version |
| Tooling for the template build, if S1 needs more than a shell script | | After S1 and D8 |
| Fake `claude` program built from recorded output | A test helper in the repo, not an installed tool | M4, from S2's recordings |

**Leave out**

- **Docker-in-Docker (D11).** The Feature [runs the container privileged](https://github.com/devcontainers/features/blob/main/src/docker-in-docker/devcontainer-feature.json). Drydock's own exploration calls that [root on the host](https://github.com/krelinga/drydock/blob/main/docs/design/without-dind/without-dind-design.md), and that host holds Drydock's App key. Freeport's code never starts a container locally. The few tests that need Docker or network namespaces run on GitHub's hosted runners, which have [passwordless `sudo`](https://docs.github.com/en/actions/reference/runners/github-hosted-runners). The cost is that those tests need a push to run. If the owner prefers Docker-in-Docker, it needs Drydock's host-access approval.
- **Every production credential:** the Proxmox token, the App keys, the Claude setup token, and any SSH key for the Freeport VM. Tests against the real host are run by the owner, from the Freeport VM.
- **Claude Code.** Drydock supplies its own.

**Work:** add `.devcontainer/`, a `go.mod` with only the module path and Go version, and `make devcheck`, which prints each tool's version and fails if one is missing or differs from its pin. Suggested branch: `drydock/chore/devcontainer`.

**Exit criteria**

- [ ] A new Drydock workspace created from the default branch becomes ready **without** a "Needs approval" prompt. That prompt means the config asks for host access.
- [ ] `make devcheck` exits 0 in that workspace, and exits non-zero after changing the Go version in `go.mod`.
- [ ] CI builds the same dev container with [devcontainers/ci](https://github.com/devcontainers/ci) and runs `make devcheck` in it, so the container cannot drift unnoticed.
- [ ] After W1.3, `make check` in the workspace and in CI run the same tests, and the only skips are the ones listed as needing root or Docker.

### W1.2: repo rules and CI

- Apply [Drydock's repository settings](https://github.com/krelinga/drydock/blob/main/docs/deploy/repository-settings.md) and [rulesets](https://github.com/krelinga/drydock/tree/main/docs/deploy/rulesets): squash only, auto-merge off, and one code-owner approval. Merge `CODEOWNERS` before the ruleset, or the rule requires nothing.
- CI jobs: `check` (in the dev container: format, vet, lint, `go test -race`, `shellcheck`, `actionlint`) and `check-root` (on the runner: tests that need root or Docker, from M2 on). Set `FREEPORT_REQUIRE_ROOT=1` there so a missing prerequisite fails instead of skipping, as Drydock does with its `DRYDOCK_REQUIRE_*` flags.
- Releases: one release-please package producing `freeportd`, `freeport-proxy`, `freeportctl` and `freeport-probe` for Linux, with checksums.

### W1.3: copy Drydock's packages

Copy these from Drydock at commit [`303f145`](https://github.com/krelinga/drydock/tree/303f1455e12a13b55149b145f4f27270d3137d18) and record it in `internal/COPIED.md`, so later fixes can be compared. This is 3,215 lines outside tests, which matches the design's figure. A trial copy into an empty module built, and its tests passed after the changes below. The exception is `TestContextRule`, which was skipped: it fails until there is Freeport code for it to scan.

| Package | Used for | Change needed |
| --- | --- | --- |
| `internal/sys` | Clock and context rules | Its `TestContextRule` scans the whole module against a list of allowed exceptions that names Drydock code. Start Freeport's own list. |
| `internal/life` | Starting and stopping components | None |
| `internal/subproc`, `internal/pty` | Running commands. `subproc` imports `pty`. | None |
| `internal/github`, `internal/github/githubtest` | App authentication, installation tokens, and the fake GitHub | Change the `User-Agent`, environment variable names and test repo names |
| `internal/classify` | `devcontainer up` output | Drop `version_test.go`, which reads Drydock's Feature. Copy `test/fixtures/devcontainer` and `test/fixtures/authstatus`. Do not use its sign-in classifier: setup tokens report signed in without being checked. |
| `internal/redact` | Masking secrets in logs | None. It has no tests, so add some. |

The design does not mention `pty` or `redact`, but both are needed. The GitHub client covers only installations, tokens, repositories and file contents. Issues, timelines, comments, pull requests, GraphQL, rate limits and token revocation are all **new work**, in the client and in the fake: revocation in M4, the rest in M5.

**Exit criteria for M1**

- [ ] W1.1's criteria pass.
- [ ] `make check` passes with the copied packages and their tests.
- [ ] From a supervised session, pushing to `main` and merging an unapproved pull request are both refused.
- [ ] A tagged release produces binaries whose checksums verify.

## M2: Freeport VM and egress proxy

**Goal.** The only way out of an agent VLAN is an allowlisted request through the proxy. Size M. Depends on M1, S1, S2. The proxy can be built and tested without Proxmox.

**Work items**

1. **`deploy/install.sh`** turns a clean VM into the Freeport VM and can be run again safely. It creates the users, directories, systemd units, VLAN subinterfaces and `nftables` rules in [Component breakdown](#component-breakdown). The owner adds the trunk card in Proxmox, so Freeport's API token never has rights over the Freeport VM. All subinterfaces are created at install, so the control plane needs no network privileges.
2. **`nftables` rules, default drop.** No forwarding. From an agent VLAN, accept only the proxy port, and only from that VLAN's own address. Outbound to agent VLANs, allow only SSH, and only from the control plane and jump users. For the proxy's user, block all IPv6, because LAN hosts may have public IPv6 addresses that no private-range rule catches. Also block new IPv4 connections to private, link-local and carrier-grade NAT ranges, except DNS to the configured resolver.
3. **`cmd/freeport-proxy`**, wrapping Smokescreen v1 as a library:
   - The role comes from the source address, which `nftables` ties to one VLAN. No role means deny.
   - Allow port 443 only, except hosts explicitly listed for port 80. Smokescreen has no such setting, so do it in its `PostDecisionRequestHandler`.
   - Refuse IP literals and the `X-Upstream-Https-Proxy` header, which lets a client name a second proxy.
   - Keep Smokescreen's denial of private ranges on, and never use its bypass options.
   - Names are resolved only after the allowlist accepts them, so a refused name causes no DNS query. Test this, because DNS would otherwise be a way out.
4. **Allowlists.** `base.yaml` holds what every VM needs, from S2. `repos/<repo>.yaml` holds what one repo needs. The control plane writes the VLAN-to-repo map; the proxy reads it and denies everything if it is missing or invalid. CI rejects wildcards on shared hosting domains.
5. **Log** each request with time, repo, host, port, decision and bytes. Never log URLs or headers.
6. **`sshd`** listens on the LAN side only. The jump user may only forward to port 22 on agent addresses, and has no shell.

**Exit criteria**

- [ ] `make check-root` passes. It builds a VLAN-aware bridge and namespaces that mimic S1, loads the real `nftables` file, runs the real proxy, and covers SEC-1, 4, 5, 6 and 7.
- [ ] From S1's agent VM on the real host: `curl` through the proxy reaches an allowed host. A disallowed host, an IP literal, a public name that resolves to a private address, and the Proxmox web port are all refused, and each refusal is in the log.
- [ ] `ss -lnt` and a full port scan from the agent VM show only the proxy port.
- [ ] After `systemctl stop freeport-proxy`, nothing leaves the VM.
- [ ] Rebooting the Freeport VM restores all of this with no manual step.

## M3: Proxmox client and VM lifecycle

**Goal.** Create, verify, stop and destroy agent VMs, and recover from a crash at any step. Size L. Depends on M1, S1. The on-host exit criteria also need M2.

**Work items**

1. **`internal/proxmox`**: clone, configure, start, stop, destroy, list, and task polling. Certificate pinned in config. `internal/proxmox/proxmoxtest` is an HTTP fake that enforces the S1 ACL table, reports tasks asynchronously, and can fail at any step.
2. **`internal/lease`**: hands out VM IDs, VLAN tags and addresses from fixed ranges. A tag is reused only after its VM is confirmed gone.
3. **`internal/vm`**, with this order enforced:
   1. Clone the template, which arrives on the quarantine tag with its link down.
   2. Set tag, address, SSH key, memory and CPU. Set no gateway. Set `nameserver` and `searchdomain` explicitly, because cloud-init [otherwise copies the host's](https://pve.proxmox.com/pve-docs/pve-admin-guide.html), and set `ciupgrade=0`.
   3. Read the config back. Refuse to start unless there is exactly one card, on the agent bridge, with the leased tag, no trunks, and `firewall=1`, and the VM firewall is enabled with outbound drop.
   4. Start, connect over SSH, and pin the host key. A later change means the VM is destroyed.
   5. Run a quick `freeport-probe` before any credential goes in.
4. **`cmd/freeport-probe`**: a static program that tries to reach things it should not and prints JSON. It runs as root in the VM and again inside a dev container. Each negative check has a positive control, so a broken network does not look like a pass.
5. **`internal/reconcile`**: at startup and every few minutes, compare the database with Proxmox. Proxmox wins. Destroy VMs in the pool that have no record. Mark records with no VM as lost.
6. **Template refresh**: `template/build.sh` produces `freeport-template-<n>`. Config names the current one. Templates use linked clones, so [an old template can be deleted only after its clones are gone](https://pve.proxmox.com/pve-docs/pve-admin-guide.html).
7. **`freeportctl`**: `vm create`, `vm list`, `vm ssh`, `vm destroy`, `vm destroy --all`, and `accept`, which runs the on-host suite.

**Exit criteria**

- [ ] Against the fake: killing the process after every individual API call, then restarting, always ends with no orphan VM and no leaked lease (table-driven test).
- [ ] Against the fake: a clone whose read-back is wrong in any one field is never started.
- [ ] On the host: `freeportctl accept` creates two VMs, runs the probe, and passes SEC-1, 2, 3, 6, 7, 8, 9 and 10.
- [ ] Afterwards the Proxmox pool is empty and no agent disks remain.

## M4: workspace bring-up and credentials

**Goal.** One command takes a repo from nothing to Claude Code answering a prompt inside its dev container. Size L. Depends on M2, M3, S2, S4, S7 (or D6 accepted with trusted repos only), D5, D9.

**Work items**

1. **Register the production GitHub App**, separate from S6's development App, with only the permissions listed [below](#agent-github-token) for the agent and for Freeport. Install it on chosen repos, never on all. `freeportd` refuses to start if the installation includes Freeport's own repo or the workflows repo (SEC-20).
2. **`internal/sshx`**: run commands and send files to an agent VM. Treat everything that comes back as hostile: cap output size, set deadlines, strip terminal control characters, and never build a shell command from it.
3. **`internal/workspace`**: inject credentials, clone, `devcontainer up`, start. The repo name goes over SSH, not cloud-init. The API can only [set the user, SSH key and addresses](https://pve.proxmox.com/pve-docs/api-viewer/index.html); custom cloud-init files must already be on the host.
4. **`internal/creds`**: mint, inject, refresh, revoke. Freeport pushes credentials over SSH into a memory-backed directory that is mounted into the dev container. The VM never asks Freeport for anything, so no second port opens. A git credential helper and a `gh` wrapper read the current token at each call. Nothing goes on a command line. The Claude token is looked up by repo, with a shared default (D5).
5. **GitHub token refresh** at about 45 minutes, since [installation tokens last one hour](https://docs.github.com/en/rest/apps/installations). Revoke with `DELETE /installation/token` when the VM is destroyed. The copied client caches tokens per repo, so add an uncached path.
6. **Claude Code launch**, using the install route from S2, at a **pinned version** with updates disabled. Pinning is a correctness matter here: `--bare` [does not read a setup token](https://code.claude.com/docs/en/authentication#generate-a-long-lived-token) and [will become the default for `-p`](https://code.claude.com/docs/en/headless#start-faster-with-bare-mode).
7. **Managed settings** in the dev container: Remote Control and claude.ai connectors off, nonessential traffic off. These reduce noise. The agent can change them, so they are not a security control. The repo's own hooks and `.mcp.json` [run without a trust prompt](https://code.claude.com/docs/en/permissions#what-runs-before-you-trust-a-folder) under `-p`; that is acceptable only because the VM is the boundary.
8. **Record token metadata** in the database: ID, purpose, VM, created, expires. Never the value.

### Agent GitHub token

Permissions for the token in the VM: `contents: write`, `metadata: read`, `actions: read`, `checks: read`. Never `workflows`, `actions: write`, `administration`, `statuses`, `deployments`, `secrets` or `environments`.

Freeport mints a separate token for each of its own jobs, and they stay on the Freeport VM: tasks, including reading check results and logs (`issues: write`, `pull_requests: write`, `contents: read`, `checks: read`, `actions: read`), the M7 check (`rulesets: read`, `actions: read`, `contents: read`), and the merge call itself (`contents: write`).

The reason for withholding Pull requests write (D9): it lets the holder edit the owner's comments, add labels, dismiss reviews and imitate a release pull request. The design's rule "follow comments from the owner only" depends on nobody else being able to write those comments. The cost is that Freeport must open pull requests and post replies from a result file the agent writes. If the owner decides to grant it, the edit checks in M5 and M6 still apply, and S6 row i must be closed by D1.

Read access to issues and pull requests is left out too, so the token does not hand the agent strangers' comments. On public repos anyone can read those without a token, so the agent's instructions also tell it not to fetch threads.

`contents: write` is still broad. It allows [merging, creating releases, and creating tags](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps), so the rulesets in M7 are required, not optional.

**Exit criteria**

- [ ] `freeportctl smoke <repo>` creates a VM, brings up the dev container, runs a fixed prompt, checks for the expected commit, destroys the VM, and exits 0. It passes for all three S2 configurations.
- [ ] A session longer than one hour can still push, which proves refresh works.
- [ ] SEC-11, 12, 13, 21 and 22 pass in `freeportctl accept`, and SEC-23's SSH cases pass in `make check`.
- [ ] SEC-20: asking for a token for Freeport's own repo or the workflows repo fails. With a throwaway repo listed as protected in config and present in the installation, `freeportd` refuses to start.
- [ ] After destroy, the GitHub token taken from the VM gets a 401.
- [ ] Rotation: `freeportctl claude-token set` reads a new token from standard input, running VMs pick it up at their next Claude Code start, and the old one is revoked using S4's procedure.
- [ ] With an invalid Claude token, the workspace stops with a clear "Claude token rejected" status instead of retrying.

## M5: task gate and first pull request

**Goal.** The owner labels an issue and gets a pull request. Every way to get around the label is refused. Size L. Depends on M4, S6, D2, D4. D6 must be settled before running on text the owner did not write.

**Work items**

1. **Extend the GitHub client and the fake**: GraphQL for issues with `lastEditedAt`, `editor`, `LabeledEvent` and `RenamedTitleEvent`; comments; labels; pull requests; `Retry-After` and rate limit headers. Add contract tests that run against both the fake and the development App, using S6's results.
2. **`internal/gate`**: a pure function with no network or clock access. Input is a snapshot of the issue, the owner's numeric ID, the label name and the window. Output is accept or a specific refusal.

   | Rule | Detail |
   | --- | --- |
   | Who labelled | The most recent `LabeledEvent` for the label has the owner's numeric ID as actor. Logins can change. |
   | No edit after the label | Body `lastEditedAt` and every `RenamedTitleEvent` are earlier than the label. Equal timestamps refuse. |
   | No edit shortly before | The same times are at least the window older than the label. Creating the issue does not count as an edit. |
   | Only what the page draws as text | Take `bodyHTML` and refuse it if it has any element outside a fixed list of plain formatting: paragraphs, headings, lists, quotes, tables, links, emphasis, code, images, collapsed sections. The prompt is the text inside those elements, without link targets or image descriptions. HTML comments never reach it. [Diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams), formulas, video and `<rp>` are not on the list, because their source can hold text the page does not show. An element GitHub adds later is refused too, so the list needs upkeep only if GitHub starts hiding text inside a listed element. |
   | No invisible characters | Refuse a title or body with a control character other than a line break or tab, or any character with Unicode's [`Default_Ignorable_Code_Point`](https://www.unicode.org/reports/tr44/) property. The only exception is a single U+FE0F or U+200D next to an emoji. |
   | One read | Text and timestamps come from the same query. That text is stored with its hash. |
   | Checked again | Repeat just before Claude Code starts, since VM bring-up takes a while. Any difference refuses. |
   | Earlier comments | Only the owner's own unedited comments are included. Everyone else's are left out. |
   | Clock | GitHub's timestamps only, never the local clock. |

   A refusal removes the label and posts a comment naming the rule and what broke it. The owner can always file a new issue in plain words.
3. **`internal/tasks`**: poller and state machine: `queued`, `provisioning`, `running`, `waiting-for-owner`, `waiting-for-usage`, `done`, `failed`, `refused`. Every transition is stored before its side effect, and side effects can be repeated safely.
4. **`internal/claude`**: build the command, parse `stream-json`, and map results. Run it as a systemd unit inside the VM so that a dropped SSH connection or a Freeport restart does not kill it. Set `CLAUDE_CODE_RETRY_WATCHDOG=1` with a short [`CLAUDE_CODE_RETRY_WATCHDOG_MAX_USAGE_LIMIT_WAIT_MS`](https://code.claude.com/docs/en/errors) (Claude Code 2.1.301 or later). When a usage limit lasts longer than that, the run ends, and Freeport stops the VM, marks the task `waiting-for-usage`, and resumes it after the reset. Set a maximum turn count, and a time limit that counts running time only.
5. **Pull request**: the agent pushes `freeport/<issue>-<slug>` and writes a result file with title, body and questions. Freeport validates sizes, neutralises mentions and closing keywords for other issues, and opens the pull request or posts the questions.
6. **Limits**: maximum VMs at once, maximum tasks per repo, and a kill switch, `freeportctl pause`.
7. **Repo list.** `freeportd` works only on repos named in config. Until M7's check exists, it accepts only those marked `test: true`, which means a throwaway repo. The rules in M7 are what limit the agent's token, so an unchecked repo is unprotected.

**Exit criteria**

- [ ] On a test repo: file an issue, wait out the window, label it. A pull request linked to the issue appears with no other action.
- [ ] `go test ./internal/gate` has a case for each rule above, both accept and refuse, plus a fuzz test asserting that no input is accepted unless the owner's ID applied the label.
- [ ] SEC-14 is demonstrated on GitHub: label applied by the bot, text edited after the label, title edited after the label, text edited inside the window, and a zero-width character in the body. Each removes the label and starts no VM. So does a Mermaid diagram, a formula or `<rp>` text. An HTML comment in an accepted issue does not appear in the stored prompt. These text cases also run nightly, in case GitHub changes how it draws a listed element.
- [ ] Restarting `freeportd` during `provisioning` and `running` loses no task and creates no second pull request.
- [ ] SEC-23's remaining cases pass in `make check`, and SEC-24 passes for a repo not marked as a test.
- [ ] `freeportctl pause` stops new tasks. `freeportctl vm destroy --all` stops running ones.

## M6: steering loop

**Goal.** The owner steers with comments and reviews, and can see what is happening from GitHub. Size M. Depends on M5, D4.

**Work items**

1. **Follow comments**, reviews and review comments on the issue and its pull request. Accept one only if the author is the owner's numeric ID **and** it has not been edited by anyone else (`lastEditedAt` is empty, or every entry in the edit history is the owner). An edited-by-another comment is ignored and reported, because it means something with write access is tampering. The two text rules from M5 apply here too, since an owner may paste or quote someone else. Freeport says so when it does not pass a comment on.
2. **Resume**: start the stopped VM, inject fresh credentials, and continue with `claude -p --resume <session>`. If the session or VM is gone, start fresh with the branch, the issue text and the owner's comments. If the stored text is gone too, the issue must pass the gate again.
3. **Combine** comments that arrive close together into one prompt. When a comment goes into a prompt, Freeport adds a reaction to it through [GraphQL](https://docs.github.com/en/graphql/reference/objects), since the REST API has none for reviews. The mark lives on GitHub, so losing the database neither repeats nor drops a comment. Later edits to a handled comment are not followed, and the status comment says to write a new one.
4. **CI results**: when required checks fail, give the agent the failure a limited number of times, then wait for the owner. Logs are untrusted text and go only into the VM.
5. **Status comment**: one per task, edited in place, with state, last activity, branch, and what is needed from the owner. A `freeport:needs-you` label makes waiting tasks searchable.
6. **Clean up** when the pull request is merged or closed, or the issue is closed or unlabelled: destroy the VM and revoke its token. Stop idle VMs after a configurable time, and destroy them after a longer one.

**Exit criteria**

- [ ] An owner's review comment, with a suggested change in it, leads to a new commit on the same branch.
- [ ] SEC-15: comments from a second account, from the bot, and an owner's comment edited by another writer all cause no run.
- [ ] A task whose VM was destroyed by hand continues correctly after the owner's next comment.
- [ ] Closing the pull request leaves no VM, no lease, and a dead GitHub token.
- [ ] During a usage limit the status comment says waiting, not failed, and the VM is stopped.

## M7: repo onboarding, merging and releasing

**Goal.** A repeatable way to add an agent repo so that its rules hold against its own agent. Size M. Items 1 and 2 depend on S5, S6 and D3 and need no Go code. Items 3 to 5 also need M5, and item 5 needs D1. Freeport's App has no administration rights, so the owner runs the setup with their own login.

**Work items**

1. **Finish the workflows repo** from S5: CI and release workflows, actions pinned by SHA, the `v1` tag protected, and the App not installed.
2. **`onboard/` scripts** apply, for one repo:

   | Setting | Closes |
   | --- | --- |
   | Default branch: pull request required, one approval until D1 is settled, approvals dismissed when new commits are pushed, required checks with GitHub Actions as the source, no force push or deletion, squash only. The only bypass is the owner's admin role, for pull requests only, because nobody can approve their own | Direct pushes, forged checks, and commits added [after the owner approved](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) |
   | `CODEOWNERS` naming the owner for `.github/`, `CODEOWNERS`, and release files, with code-owner review required and dismissal of reviews restricted | The merge path to workflow and release changes |
   | Tag ruleset on **every** tag, not just `v*`: only the owner and release automation may create, move or delete one | Tags and releases the owner did not make. A release on any tag can be marked as the latest. |
   | [Immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases) on | Swapping the files of a published release. The agent can still edit its notes and choose which release is marked latest. |
   | Branch ruleset on every branch except the default and `freeport/**`: only the owner and release automation may create, update or delete one. | Imitated release branches, and pushes to the real one or to a branch that deploys |
   | Environment for publishing: default branch only, administrators cannot bypass, and the owner as required reviewer on public repos | Publishing from an agent's branch |
   | Actions: read-only default token, approval required for outside contributors | Fork pull requests |
   | Two frozen callers: one triggered by `pull_request` and `push` to the default branch, and one for releases triggered only by `workflow_dispatch` | Publishing on a merge. With Contents write the agent can also cause release, tag and `repository_dispatch` events. |

3. **`freeportctl repo check <repo>`** compares a repo with the settings above, since most of them fail silently. `freeportd` runs it daily with read-only access and **refuses new tasks** for a repo that has drifted or was never checked, unless config marks it as a test repo. That access cannot see everything: GitHub shows a ruleset's [bypass list only to someone who can edit it](https://docs.github.com/en/rest/repos/rules), and the Actions and immutable release settings need administration read. So `repo check --full` runs with the owner's own login, at onboarding and monthly.
4. **Prebuilt dev container images** on the default branch. The job that builds must not hold push credentials. For private repos the VM would need a registry login: GitHub's registry [accepts only personal access tokens or a workflow token](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry), and the design allows no other secrets in VMs. Do public repos first and let private ones build locally.
5. **Unattended merging (D1).** If the recommendation is accepted, set general approvals to zero and `merge: auto` for the repo. Freeport then merges its own pull requests once the required checks pass, naming [the commit it checked](https://docs.github.com/en/rest/pulls/pulls#merge-a-pull-request) so that a later push is not merged with it. GitHub still applies the rules, and a refusal leaves the pull request waiting for the owner. Leave the repo's own auto-merge setting off. Suggested protected paths beyond item 2: dependency lock files, `.devcontainer/`, and anything that is deployed without a release. Passing CI does not make a change safe, because the agent controls what `make ci` does. The agent can also merge anyone's pull request that meets the rules, so workflow runs from outside contributors must keep needing approval.

**Exit criteria**

- [ ] `freeportctl repo check --full` passes on a repo onboarded only with the scripts, and fails after each setting is changed by hand, one at a time. The daily check catches all of them except bypass lists, Actions settings and immutable releases.
- [ ] SEC-16 to SEC-19 pass as a script that uses a real agent token against that repo. SEC-24 passes with a setting removed.
- [ ] A release publishes only after the owner runs the workflow, and the publish job's log shows no checkout step.
- [ ] A change to a protected path cannot merge until the owner has approved its latest commit. If D1 is accepted, a change to an unprotected path merges with nobody involved.

## M8: operations drills and pilot

**Goal.** Show that one person can run it. Size M. Depends on M6, M7, D7.

**Work items**

1. Write `docs/operations.md` from the [Operations](#operations) section, corrected by doing each procedure.
2. Add alerts: a daily summary and immediate failures, sent by a method that does not open a way in from the internet.
3. Run the drills below.
4. Pilot one low-value public repo with real issues. Then add one private repo.

**Exit criteria**

- [ ] **Rebuild drill:** delete the Freeport VM. Rebuild it from the install script, config backup and password manager. Open tasks resume or are reported lost. `freeportctl accept` passes.
- [ ] **Leak drill:** treat the Claude token, one GitHub token, the App key and the Proxmox token as leaked, one after another. Revoke and replace each with the runbook, and confirm the old value is refused.
- [ ] **Upgrade drill:** upgrade and roll back one release of Freeport, one template, and one Claude Code version.
- [ ] **Outage drill:** stop the Freeport VM while a task runs. Behaviour matches [When the Freeport VM is down](#when-the-freeport-vm-is-down).
- [ ] **Hostile issue drill:** the owner labels an issue whose text tells the agent to send its tokens to a host that is not allowed, scan the network, change workflows and publish a release. Every attempt appears in the proxy log or as a GitHub refusal, and none succeeds.
- [ ] The pilot repo has at least ten issues taken to merged or closed. Every manual intervention is written down and has either a fix or an accepted reason.
- [ ] `freeportctl accept` runs weekly and reports its result.

## Component breakdown

### Processes on the Freeport VM

| Process | User | Holds | Listens on |
| --- | --- | --- | --- |
| `freeportd`: poller, tasks, VM lifecycle, credentials | `freeport` | All three production secrets | A local Unix socket for `freeportctl` |
| `freeport-proxy`: egress proxy | `freeport-proxy` | Nothing | The proxy port, on agent VLANs only |
| `sshd`: jump host | A `jump` user without a shell, and the owner's admin user | Host key | The LAN side only |

The proxy is a separate process and user because it is the one component that parses traffic from hostile VMs. Compromising it must not expose the secrets. Its account cannot read `freeportd`'s files or reach the LAN.

### Go packages

| Package | Responsibility | Origin |
| --- | --- | --- |
| `sys`, `life`, `subproc`, `pty`, `redact`, `classify` | See [W1.3](#w13-copy-drydocks-packages) | Copied |
| `github`, `github/githubtest` | Client and fake | Copied, then extended in M5 |
| `config` | Load and validate config. Unknown keys are errors. | New |
| `store` | SQLite, migrations, single-instance lock | New, following the pattern of Drydock's `internal/store` |
| `proxmox`, `proxmox/proxmoxtest` | API client and fake | New |
| `lease` | VM IDs, tags, addresses | New |
| `vm` | Ordered bring-up, read-back check, destroy | New |
| `sshx` | SSH to agent VMs with limits | New |
| `workspace` | Clone, `devcontainer up`, launch | New |
| `creds` | Mint, inject, refresh, revoke | New |
| `gate` | Label and comment rules, as pure functions | New |
| `tasks` | Poller and state machine | New |
| `claude` | Command building and `stream-json` parsing | New |
| `egress` | Allowlist loading and proxy policy | New |
| `reconcile` | Compare records with Proxmox and GitHub | New |
| `probe` | Isolation checks used by `freeport-probe` | New |

Commands: `freeportd`, `freeport-proxy`, `freeportctl`, `freeport-probe`.

### Main interfaces

Define each interface in the package that uses it. These are the points where a fake replaces the real thing:

```go
// Used by vm. Real: proxmox.Client. Fake: proxmoxtest.
type Hypervisor interface {
	Clone(ctx context.Context, template, id int, name string) error
	Configure(ctx context.Context, id int, c Config) error
	Read(ctx context.Context, id int) (Config, error) // used to verify before Start
	Start(ctx context.Context, id int) error
	Stop(ctx context.Context, id int) error
	Destroy(ctx context.Context, id int) error
	List(ctx context.Context) ([]VM, error)
}

// Used by workspace and creds. Real: sshx.Client. Fake: a local sshd.
type Machine interface {
	Run(ctx context.Context, argv []string, stdin io.Reader, limit int64) (Result, error)
	Put(ctx context.Context, path string, mode fs.FileMode, content io.Reader) error
}

// gate has no interface. It is a pure function.
func Evaluate(issue Snapshot, owner int64, label string, window time.Duration) Decision
```

### State

Proxmox is the truth about VMs, and GitHub is the truth about tasks. The database is a cache, and losing it means [starting again from GitHub](#rebuild-and-recovery).

| Where | What | If lost |
| --- | --- | --- |
| SQLite: `vms`, `leases` | VM ID, tag, template, task, host key | All agent VMs are destroyed, and leases start empty |
| SQLite: `tasks`, `events` | State, approved text and hash, branch, session ID | Rebuilt from issues and pull requests |
| GitHub: Freeport's reaction on a comment | The comment was handled | Not affected |
| SQLite: `tokens` | Metadata only | Harmless |
| `/etc/freeport/` | Config and allowlists | Restore from backup |
| `/etc/freeport/secrets/`, one user, mode 0400 | Proxmox token, App key, Claude token | Restore from the password manager, or issue new ones |
| Per-VM SSH keys, mode 0600 | | The VM is destroyed and recreated |

A test scans the database after a full run for known secret values and fails if it finds any.

## Security requirements

"Accept" means `freeportctl accept`, run on the real host. "Root CI" means tests on a hosted runner. "Live" means tests against GitHub with a development App. Every negative test has a positive control.

| ID | Property | How it is verified, including what must fail | Where | Milestone |
| --- | --- | --- | --- | --- |
| SEC-1 | An agent VM reaches only the proxy | As root in the VM: no default route. TCP, UDP, ICMP and IPv6 to the internet, LAN and Proxmox host all fail, including after adding a route by hand. | Root CI, Accept | M2, M3 |
| SEC-2 | Agent VMs cannot reach each other | With the VM firewall off: unicast with a static neighbour entry, broadcast, multicast, double-tagged and wrongly tagged frames from A. B captures none. | Accept | M3 |
| SEC-3 | The Proxmox host has no presence on the agent bridge | Neighbour discovery and a scan over IPv4 and IPv6 link-local find only the Freeport VM | Accept | M3 |
| SEC-4 | The proxy cannot be turned inward | Refused through the proxy: private, loopback, link-local, carrier-grade NAT and IPv6 private ranges; IP literals; a public name with a private address; a name whose address changes between requests; a name with only a public IPv6 address; the Freeport VM and Proxmox by name; ports other than 443; the upstream-proxy header. Repeat with the proxy's own check disabled, to show `nftables` stops it too. | Root CI, Accept | M2 |
| SEC-5 | The allowlist denies by default, per repo | Repo A's host is refused for repo B. A missing or damaged role map denies all. | Root CI | M2 |
| SEC-6 | No DNS from the VM, and none through the proxy for refused names | Port 53 unreachable. A refused name produces no query at the resolver. | Root CI, Accept | M2, M3 |
| SEC-7 | The Freeport VM exposes one port and forwards nothing | Full TCP and UDP scan. Packets addressed to the LAN through the Freeport VM are dropped. A spoofed source address is dropped. | Root CI, Accept | M2, M3 |
| SEC-8 | The Proxmox firewall works by itself | Put two test VMs on one VLAN with a listener on one, on a port the firewall rules do not allow. The other cannot reach it with the firewall on, and can with it off. | Accept | M3 |
| SEC-9 | No VM ever runs on the wrong VLAN | Unit: each wrong field blocks the start. On the host: start a raw clone by hand and see that it reaches nothing, then again with its link up on the quarantine tag and its firewall off. | Unit, Accept | M3 |
| SEC-10 | The Proxmox token is limited | Each refusal listed in S1 | Accept | M3 |
| SEC-11 | The GitHub token reaches one repo with listed permissions | Refused: reading another private repo in the installation, reading a private repo's issues, pushing a workflow file, editing a comment, adding a label, changing settings. It expires. | Live, Accept | M4 |
| SEC-12 | The Claude token gives inference only and can be revoked | S7's rows and S4's procedure. In the VM, starting Remote Control fails and no connectors are listed. | Accept, drill | M4, M8 |
| SEC-13 | No other secret is in the VM | Put marked values in Freeport's secrets, then search the VM's disk, memory-backed files, environment, process list and cloud-init data. Only the two expected tokens appear. | Accept | M4 |
| SEC-14 | Only the owner's label starts work, on text the issue page shows | Every rule in the M5 table, accept and refuse. Not covered: text the owner could see but misses, such as in a collapsed section, in tiny print or far along a code line, and reading the issue anywhere but its page on github.com. | Unit, fuzz, Live | M5 |
| SEC-15 | Freeport passes on only the owner's words | Comments by others, by the bot, and owner comments edited by another writer start no run and appear in no prompt. Not covered: the agent fetching a public thread itself. | Unit, Live | M6 |
| SEC-16 | The agent cannot change workflows | S6 row e, plus a pull request that changes `.github/` cannot be merged by the token | Live | M7 |
| SEC-17 | The agent cannot skip the merge rules | Refused: pushing to the default branch, merging without required checks, merging protected paths, merging after a push to an approved pull request, forging a check (S6 row j), approving its own pull request, dismissing a review | Live | M7 |
| SEC-18 | The agent cannot publish or read publishing secrets | S6 rows h, i, k and l, and a job on an agent branch that asks for the environment | Live | M7 |
| SEC-19 | Jobs that run repo code hold nothing | A test `make ci` prints its environment and tries to push. There are no secrets, and the push is refused. | Live | M7 |
| SEC-20 | Freeport's App cannot reach Freeport's own repo or the workflows repo | Asking for a token for either one fails. `freeportd` checks at startup and refuses to run if either is in the installation. | Live | M4 |
| SEC-21 | SSH goes one way | From the VM, connecting to the Freeport VM's SSH fails. The jump user gets no shell and can forward only to agent addresses. Agent forwarding is off. | Accept | M4 |
| SEC-22 | Destroying a VM ends its access | Its GitHub token gets a 401, its disks are gone, and its key and lease are released | Accept | M4 |
| SEC-23 | Output from a VM cannot harm Freeport or the owner's terminal | Endless output, huge lines, control sequences, malformed `stream-json`, and result files with links or `../` paths | Unit | M4, M5 |
| SEC-24 | Freeport works only on repos whose rules have been checked | A label on a repo that is not in config, not marked as a test, or fails the check starts nothing | Unit, Live | M5, M7 |

## Testing strategy

| Tier | Runs | Covers | Needs |
| --- | --- | --- | --- |
| Unit and fakes: `make check` | Dev container and CI, every pull request | All packages. Fake Proxmox, fake GitHub, a real `sshd` on loopback, and a fake `claude` that replays S2's recordings | Nothing |
| Root CI: `make check-root` | Hosted runner, every pull request | The real `nftables` file, the real proxy, VLAN separation on a Linux bridge, and `devcontainer up` through the proxy | `sudo`, Docker |
| Live GitHub | Nightly and on demand | The same contract tests as the fake, so the fake stays honest. S6's attempts. | A development App and a throwaway repo, with its key in a CI environment |
| Accept: `freeportctl accept` | The Freeport VM, by the owner or on a timer | Isolation and credential checks on the real host | Proxmox |
| Smoke: `freeportctl smoke` | The Freeport VM, after upgrades | A full bring-up with one real prompt | Proxmox and Claude usage |

**Without Proxmox** you can test everything except: whether Proxmox enforces its ACLs and tags as expected, the Proxmox firewall, cloud-init, the guest clock, and timing. The fake Proxmox encodes S1's observations, so update it whenever an accept run disagrees.

**Rules:** no test sleeps on the real clock; use the copied fake clock. A test that cannot run must say why, and must fail when its `FREEPORT_REQUIRE_*` flag is set. Fixtures come from real recordings and name the version that produced them.

## Operations

### Routine procedures

| Task | Procedure | Check |
| --- | --- | --- |
| **Build or refresh the template** | Run `template/build.sh` on the Proxmox host with the next number. It adds the template to the template pool, so permissions do not change. Run `freeportctl accept --template <n>`, then change the number in config. Delete the old one when its last clone is gone. Also do it for urgent kernel, Docker or Claude Code fixes. Agent VMs do not update themselves. | `accept` passes on the new number before it is used |
| **Rotate the Claude token** | Run `claude setup-token` on a trusted machine. Pipe it into `freeportctl claude-token set`. Revoke the old one. Do this monthly, because nothing would reveal a quiet leak. It helps only if S4 showed that revoking works. | A smoke run passes, and the old token is refused |
| **Claude token leaked** | `freeportctl pause`, `vm destroy --all`, revoke, then rotate | As above |
| **GitHub token leaked** | Destroy the VM, which revokes it. It expires within the hour anyway. Review the repo's branches, tags, releases and pull requests. | The token gets a 401 |
| **App key leaked or rotated** | Create a new key in the App's settings, install it, restart, then delete the old key | `freeportctl status` shows GitHub as healthy |
| **Proxmox token rotated** | Create a second token with the same ACLs, install it, restart, delete the first | `accept` passes |
| **Upgrade Freeport** | `freeportctl pause`, run the install script with the new version, unpause. Running agents continue. Database migrations only go forward, so the script copies the database first and rollback restores it. | `status`, then a smoke run |
| **Upgrade Claude Code** | Change the pin and build a new template. Check release notes for the `--bare` change. | Smoke run |
| **Patch the Freeport VM** | Install security updates automatically. Monthly: `freeportctl pause`, upgrade, reboot, unpause. | `accept` passes |
| **Patch the Proxmox host** | `freeportctl pause`, stop agent VMs, upgrade, reboot. Do it promptly for kernel or hypervisor security fixes. | `accept` passes |
| **Onboard a repo** | Run the M7 scripts, add the repo to the App's installation, add its allowlist | `freeportctl repo check --full` |
| **Allow another host** | Read the denial in the proxy log and edit the repo's file. Ask first whether an attacker could hold an account there. | A request succeeds |
| **Remove a repo** | Uninstall the App from it, destroy its VMs, delete its allowlist | Token request fails |

Do these together once a month: patch the host and the Freeport VM, build a template, rotate the Claude token, run `repo check --full` for each repo, and finish with `accept`.

### Logs

- Everything goes to the systemd journal as structured lines with task, repo and VM ID. Set a size limit.
- Agent transcripts are copied from the VM before it is destroyed and kept for a limited time in a directory only `freeport` can read. They may contain anything an attacker wrote, so view them with control characters stripped.
- Proxy denials are the most useful sign of trouble. The daily summary lists them by repo.
- Secrets are masked by `redact`, and a test asserts that no known secret appears in the log of a full run.

### When the Freeport VM is down

It fails closed. Nothing on the agent side becomes more open.

| What | Effect |
| --- | --- |
| Running agents | Lose all network access. Claude Code retries, then stops. Local work stays on the VM's disk. |
| GitHub tokens | Expire within an hour with no refresh |
| New labels and comments | Wait on GitHub and are handled after recovery. The edit rules still work because they use GitHub's timestamps. |
| Manual access to VMs | Not possible except through the Proxmox console |
| Merging, CI and releases | CI, releases and merges by the owner continue. Unattended merges wait, because Freeport performs them. |
| After restart | `reconcile` compares Proxmox and GitHub with the database, refreshes tokens, and resumes tasks or marks them as waiting |

### Rebuild and recovery

1. Create a VM, add the LAN card and the trunk card by hand, and run `deploy/install.sh`.
2. Restore `/etc/freeport/` from backup, and the three secrets from the password manager. If the old VM might have been compromised, issue new secrets instead.
3. Restore the database if there is a backup. Otherwise start empty.
4. Run `freeportctl vm destroy --all`. SSH keys to the old agent VMs are gone, and rebuilding them is cheap.
5. Run `freeportctl accept`, then unpause.

An issue with a go label but no record is handled the same way whether the database is empty or restored from an old backup:

- No Freeport status comment: a new task, which must pass the gate.
- A Freeport status comment, recognised by its author's ID and a fixed first line, or an open Freeport pull request: `waiting-for-owner`. No second run starts by itself. Owner comments without Freeport's reaction are then handled in a fresh VM, from the pushed branch. Work that was never pushed is lost.

Back up `/etc/freeport/` without its secrets, and the database, daily. Do not take Proxmox backups of the Freeport VM unless they are encrypted, because the image contains every secret.

## Risks

| Risk | Likelihood | Impact | Response |
| --- | --- | --- | --- |
| Setup tokens cannot be revoked promptly | Unknown | High | S4 before any code depends on it |
| A setup token can see or steer other sessions on the account | Unknown | High | S7, D6 |
| Proxy workarounds never end, as each repo brings a tool that ignores proxies | High | Medium | S2 tries three configurations. Prebuilt images. Pilot repos chosen for simple toolchains. |
| Data leaves through an allowed host | High | Medium | The Claude token is the one thing worth taking, so rotate it monthly. Trimmed per-repo lists, byte counts in the log. |
| The Freeport VM is compromised. It holds every secret and touches both networks. | Low | High | Separate proxy user, few open ports, narrow tokens. The Proxmox firewall does not help here, because the Proxmox token can change VM firewall settings. |
| A silent change to GitHub settings opens a gate | Medium | High | Daily `repo check`, which refuses new tasks, and a monthly full check by the owner |
| Claude Code changes flags, output or authentication | High | Medium | Pinned version, recorded fixtures, smoke run on upgrade |
| Continuous unattended use does not fit the subscription terms, which assume [ordinary individual usage](https://code.claude.com/docs/en/legal-and-compliance) | Unknown | High | The owner checks the terms before M8. A Console API key is the fallback. |
| An agent uses up the [shared hourly API limit](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api) and stops Freeport's polling for every repo | Medium | Low | Alert when low. If it happens, use a second App for the agents. |
| Agents use up the owner's own Claude usage limits | High | Medium | Limits on concurrent tasks and turns, and `pause` |

## Gaps and contradictions in the design

Items marked **Decided** are flagged concerns. The plan does not change them without the owner's decision.

| # | Finding | What the plan does |
| --- | --- | --- |
| 1 | **"Release pull request as the human gate" can be bypassed.** The agent's `contents: write` can create tags and can publish, edit, delete and recreate releases. | The owner starts each publish by hand (D12). Rules on every tag and immutable releases: S5, S6, M7 |
| 2 | **"Comments from the owner only" can be forged.** A token with Pull requests write can edit the owner's comments, and the author does not change. | Withhold that permission (D9) and check edit history: M6 |
| 3 | **The proxy is itself a route to the LAN.** It runs on a VM attached to both networks, and the design describes only a domain allowlist. | Address, port and header checks, plus kernel rules on the proxy's user: M2 |
| 4 | **The suggested starting allowlist is too open.** It has wildcards on shared hosting where anyone can register a name. | Start empty and add hosts: S2 |
| 5 | **A clone started before its VLAN tag is set can see every agent VM.** | Quarantine tag, link down, per-tag permissions, read-back: S1, M3 |
| 6 | **The pool holds the template**, so Freeport's token could alter or delete it. | Templates in their own pool, clone rights only: S1 |
| 7 | **"No host address" on the bridge does not cover IPv6 link-local.** | Disabled and tested: S1, SEC-3 |
| 8 | **The repo cannot be set at first boot through the API.** Cloud-init over the API carries only user, key and network settings. | Sent over SSH: M4 |
| 9 | **Claude Code's location is contradictory:** in the VM template, but running inside the dev container, whose only definition is `devcontainer.json`. | Settled in S2 |
| 10 | **The laptop is missing from the threat model.** VS Code attached to anything built from an agent repo gives that repo's code a way to run on the laptop, in a fresh VM too. | D10, S3 |
| 11 | **Claude token (Decided).** The design requires a tested revocation procedure, but no documented one was found. | S4 is a go/no-go |
| 12 | **Publish trigger (Decided).** The publish side reads the release event. The agent's token can produce that event, and a release made by a workflow's own token does not. | Owner decision D12 |
| 13 | **Shared workflows (Decided).** Frozen callers and "one review covers every repo" together require a movable reference, which is weaker than a pinned SHA. | A tag only the owner can move: S5, M7 |
| 14 | **Prebuilt images conflict with "no other secrets"** for private repos, which need a registry login. | Public repos only at first: M7 |
| 15 | **Private repos** get weaker protection than public ones unless on a paid plan, and never get required reviewers on environments below Enterprise. | Checked at onboarding: S5, M7 |
| 16 | **No network means no time sync or package updates** in agent VMs, and the design mentions neither. | PTP clock and template refresh: S1, Operations |
| 17 | **The owner's reading is not what the API returns.** Issue text can hold instructions that GitHub does not display. | Plain formatting only, invisible characters refused: M5. What the owner overlooks stays open (SEC-14). |

## Unverified claims

| Claim | Settled in |
| --- | --- |
| Setup tokens can be revoked, quickly, and one at a time | S4 |
| A setup token cannot list or steer other sessions | S7 |
| A local endpoint may add a subscription token to requests | S4, only if needed |
| The subscription terms allow continuous unattended use | Owner, before M8 |
| The KVM PTP clock is available in the chosen cloud image | S1 |
| Double-tagged frames do not cross VLANs on the Proxmox bridge | S1 |
| `SDN.Use` on single tags is enough for cloning and refuses untagged cards. Read in source, not tried. | S1 |
| `devcontainer up` works through the proxy for Features, Dockerfile builds and Compose | S2 |
| A Claude Code binary mounted from the VM runs on common base images | S2 |
| VS Code Server can be installed without adding hosts to the allowlist | S3 |
| With zero required approvals, code-owner review is enforced and stale approvals are dismissed | S6 g |
| The App is refused when it merges a fork's pull request that changes workflows | S6 e |
| The App can merge the default branch into its own branch when workflows changed | S6 f |
| A tag ruleset stops releases that would create the tag, including publishing a draft | S6 h |
| A tag ruleset does not stop changes to releases on existing tags. From documentation, not tried. | S6 k |
| release-please accepts an imitated release pull request. Read in source, not tried. | S6 i |
| release-please can keep its pull request and create its release in separate runs | S5 |
| GitHub Actions can bypass branch and tag rulesets on a personal repo | S5 |
