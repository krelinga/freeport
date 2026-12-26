# Freeport: high-level design

Dec 25, 2026

## Summary

Freeport runs Claude Code on repositories where agents do most of the work and changes may merge without a human reading them. Each such repo gets its own Proxmox VM with the repo’s dev container inside, an egress allowlist around it, and only narrow or short-lived credentials in it. Work is assigned through GitHub issues and comes back as pull requests.

Freeport is a sibling of Drydock, not a replacement. Drydock stays the tool for supervised work: phone and laptop handoff, VS Code, and Remote Control. Freeport takes the work nobody is watching.

This is a first draft. The Decisions table marks what is decided, what is proposed, and what is still open.

## Goals and non-goals

Freeport makes unattended agent work safe enough to leave alone, without creating a second way of developing.

Goals:

- Contain an agent run so it can’t reach the home network, other repos, or long-lived credentials.
- Keep `devcontainer.json` as the single definition of the development environment, for the agent and the human alike.
- Make it easy to step into the same environment for a manual change.
- Put human attention where it counts, on workflows and releases, instead of on every change.
- Run on one Proxmox host and stay operable by one person.

Non-goals for now:

- LAN access from agent workspaces.
- Interactive sessions from a phone. Remote Control stays in Drydock.
- VS Code integration beyond attaching over SSH.
- Protecting a repo from its own agent, or vouching for what the agent builds.
- Secrets for external services inside agent VMs.
- Multi-user use.

## Threat model

The threat is a prompt-injected or misbehaving agent in a run nobody is watching. Freeport assumes that anything inside an agent VM can be read or controlled by an attacker.

Freeport protects:

- The home network and the Proxmox host.
- The dev server VM and the supervised repos on it.
- Other agent repos.
- Credentials: the Claude token, GitHub access beyond the one repo, publishing secrets, and the Proxmox API token.

Freeport does not protect:

- The repo the agent works in. The agent can write anything there.
- What gets built and published from that repo, and anything that later pulls and runs it.

Three principles follow:

- Isolation follows the repo, not who is typing. A repo nobody reviews is untrusted for human sessions too.
- A gate only counts if the agent can’t edit or bypass it. Tests that live in the repo are a quality check, not a security control.
- An allowlist is not airtight. Any allowed service where an attacker can hold an account is a way out, so an agent VM should hold nothing worth taking beyond its own repo.

## Architecture overview

Freeport is one small VM plus a set of agent VMs, all siblings of the dev server on one Proxmox host.

*Diagram: The only way out of an agent VM is the proxy on the Freeport VM*

```text
                     You                        Internet
         Laptop or phone, on the LAN   GitHub, package registries,
                      |                       Anthropic API
                      |                             ^
                     SSH                    allowlisted HTTPS
                      |                             |
+-- Proxmox host -----|-----------------------------|-------------+
|                     v                             |             |
|  +-- Freeport VM --------------------------------------------+  |
|  | [holds the secrets]                                       |  |
|  | Control plane: clones and destroys agent VMs              |  |
|  | Egress proxy with a domain allowlist                      |  |
|  | SSH jump host; holds the Claude token and GitHub App key  |  |
|  +-----------------------------------------------------------+  |
|                                ^                                |
|                         proxy port only                         |
|                                |                                |
|  +...........................................................+  |
|  : Agent bridge: internal, no uplink, one VLAN per agent VM  :  |
|  :                                                           :  |
|  : +-- Agent VM, repo A ------+ +-- Agent VM, repo B ------+ :  |
|  : | [runs unreviewed code]   | | [runs unreviewed code]   | :  |
|  : | Clone of the generic     | | One interface, no        | :  |
|  : | template                 | | gateway, no DNS          | :  |
|  : | Dev container with       | | Two narrow tokens,       | :  |
|  : | Claude Code inside       | | nothing else             | :  |
|  : +--------------------------+ +--------------------------+ :  |
|  +...........................................................+  |
|                                                                 |
|  +-- Dev server VM ------------------------------------------+  |
|  | Drydock and supervised repos                              |  |
|  | Not attached to the agent bridge                          |  |
|  +-----------------------------------------------------------+  |
+-----------------------------------------------------------------+
```

Everything an agent VM sends leaves through the proxy on the Freeport VM, and a person gets in only through the Freeport VM over SSH.

Bring-up for one workspace:

1. Freeport clones the template through the Proxmox API and sets the VM’s address, SSH key, and repo at first boot.
2. The VM clones the repo with a short-lived GitHub token and runs `devcontainer up`.
3. Freeport injects the Claude token, and Claude Code starts inside the dev container.
4. Work leaves as branches and pull requests on GitHub.
5. When the work is done or the VM is stale, Freeport destroys it and can rebuild it from the template.

## Environment

The dev container stays the development environment, and it runs inside a generic VM.

- `devcontainer.json` is the only definition of the toolchain. The VM template holds nothing project-specific: Linux, Docker, the devcontainer CLI, and Claude Code.
- The devcontainer CLI runs inside the VM, never on a shared host. In an unreviewed repo, `devcontainer.json` is untrusted input that can run host commands, mount host paths, and request privileged mode.
- Agent VMs are full Proxmox VMs and siblings of the dev server. They are not LXC containers, and they are not nested inside the dev server. Proxmox [doesn’t expose virtualization extensions to guests by default](https://pve.proxmox.com/wiki/Nested_Virtualization), and nesting would put agent VMs inside the machine that holds supervised work.
- Freeport clones each agent VM from one template and configures it at first boot.
- For a manual change, the human uses a VM built the same way and attaches VS Code to the container over SSH. SSH agent and git credential forwarding stay off.

The cost is a cold image cache and reserved memory in every VM. Prebuilding each repo’s dev container image in CI covers most of the cache cost, and only agent-heavy repos move to Freeport.

## Network isolation

An agent VM can reach exactly one thing: an HTTP proxy on the Freeport VM. Agent-heavy repos are assumed to need no LAN access.

- Agent VMs sit on an internal Proxmox bridge with no physical port and no host address.
- Each agent VM gets its own VLAN on that bridge, shared only with the Freeport VM, so agent VMs can’t reach each other. Proxmox sets the tag on the VM’s network card, and a VLAN-aware bridge takes IDs 2 through 4094 by default.
- Each agent VM has one network interface with a static address, no default gateway, and no DNS.
- The Freeport VM sits on both bridges, with an interface in every agent VLAN. On the agent side it exposes only the proxy port and forwards nothing else.
- The proxy enforces a domain allowlist, seeded from [Anthropic’s default list for cloud sessions](https://code.claude.com/docs/en/cloud-environments#default-allowed-domains) and trimmed.
- Per-VM [Proxmox firewall](https://pve.proxmox.com/wiki/Firewall) rules that drop outbound traffic are a backstop. They run on the Proxmox node, and the firewall has to be enabled at the datacenter, VM, and network device levels.
- Freeport calls the Proxmox API with a [privilege-separated token](https://pve.proxmox.com/wiki/User_Management) limited to a resource pool that holds the template and the agent VMs.

The cost is proxy configuration baked into the template for Docker, the containers, and Claude Code. Some tools ignore proxy settings and will need attention.

## Credentials and control

An agent VM holds two credentials, both narrow, and nothing else.

| Credential | Where it lives | Scope and lifetime | Notes |
| --- | --- | --- | --- |
| Claude token from [`claude setup-token`](https://code.claude.com/docs/en/authentication#generate-a-long-lived-token) | Agent VM, injected by Freeport at start | Subscription inference, valid one year | Can’t open Remote Control sessions or fetch claude.ai connectors. Shared by all agent VMs. |
| GitHub App installation token | Agent VM, injected and refreshed by Freeport | One repo, about an hour | The App has no Workflows permission and isn’t installed on the workflows repo. |
| Proxmox API token | Freeport VM only | One resource pool | Privilege-separated. |
| Publishing secrets | GitHub environments only | Release branches or tags | Never in a VM. |

- Treat the Claude token as readable by the agent. Revoking and rotating it needs a tested procedure before Freeport depends on it.
- A credential proxy for GitHub is deferred, because the token is already scoped to one repo and short-lived.

Day-to-day direction goes through GitHub issues and pull requests, as the next section describes. SSH is for manual changes and debugging. The Freeport VM is the jump host, `tmux` keeps sessions alive across disconnects, and VS Code attaches to the dev container over Remote-SSH.

Freeport doesn’t use [Remote Control](https://code.claude.com/docs/en/remote-control). It needs a full login in every VM, which is a broader credential that also expires and needs a browser to renew.

## Task flow: issues and pull requests

GitHub is Freeport’s interface. Work is assigned in issues, comes back as pull requests, and is steered through comments, so nobody has to open a Claude Code session.

1. Anyone can file an issue. Nothing happens yet.
2. The owner reads it and applies a go label. The label is the approval.
3. Freeport polls GitHub, sees the label, and starts Claude Code on the issue in that repo’s agent VM.
4. Claude opens a pull request linked to the issue and asks its questions as comments.
5. The owner steers with comments on the issue or the pull request.

Freeport polls instead of receiving webhooks, so nothing on the internet needs a way into the home network.

Issue text becomes the prompt, which makes it an injection path. Four rules narrow it:

- The label counts only when the owner applied it. [Applying a label takes triage access](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels), and GitHub [records who applied each one](https://docs.github.com/en/enterprise-server@3.23/rest/using-the-rest-api/issue-event-types), so a label from an agent doesn’t count.
- Freeport refuses the issue and removes the label if the text changed after the label went on.
- It does the same if the text changed shortly before the label, with ten minutes as a starting value. That covers an edit made while the owner was reading.
- After the label, Freeport follows comments from the owner only. Everyone else’s text is untrusted.

The gate is not airtight and doesn’t need to be. Anything that slips through lands in a VM with nothing worth taking, and it still has to pass the merge rules. Private repos use the same flow.

The details are still to be designed: the label name, the edit window, how Freeport reads edit times, how it reports progress, and how it handles review comments.

## Workflow: CI, publishing, and merging

Agents can’t change GitHub Actions workflows, and the workflows are built so that credentials and repo code never share a job.

- Freeport’s GitHub App lacks the [Workflows permission](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app), so it can’t push changes under `.github/workflows/`.
- Workflow logic lives in a shared, public workflows repo as [reusable workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/reusing-workflow-configurations). Freeport’s App isn’t installed there. Changes go through supervised sessions, and one review covers every repo.
- Each agent repo has a small caller workflow, added at onboarding and frozen after that. A called workflow can narrow the token permissions its caller passes but can’t widen them.
- CI builds the dev container and runs one entry point inside it, such as `make ci`, using [devcontainers/ci](https://github.com/devcontainers/ci). The agent changes what CI does by editing the Makefile and `devcontainer.json`.
- Jobs that run repo code get no secrets and a read-only token. Jobs that hold secrets or publish never check out the repo. They download the artifact the build job uploaded and push it.
- The publish side treats the artifact as data. It takes the tag, version, and destination from the release event and the caller’s inputs.
- Secrets live in [GitHub environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments) limited to release branches or tags. None sit at repo level or in pull request workflows. Private repos need a paid GitHub plan for environment secrets.

CI needs this care because it runs outside Freeport’s network isolation: GitHub’s runners have open internet access.

How changes get merged is not decided. The leading option is auto-merge on green CI for changes inside rule-defined safe paths, with the release pull request as the human gate. A reviewer model can be added later as an advisory signal.

## Repository and shared code

Freeport gets its own repository, separate from [Drydock’s](https://github.com/krelinga/drydock). Three things in Drydock’s repo decide it:

- Little of its code carries over. The bring-up code assumes one shared Docker daemon, which is the part Freeport’s VMs replace.
- Its rules are the opposite of what Freeport needs. [The agent guidance](https://github.com/krelinga/drydock/blob/main/CLAUDE.md) calls for no TCP listener and a full Claude login, treats repos as trusted, and never stops a workspace automatically.
- Its release and CI assume one product. There is [one release-please package](https://github.com/krelinga/drydock/blob/main/release-please-config.json), the installer pulls the repo’s latest release, and every pull request runs seven required checks.

What does carry over is Drydock’s general-purpose code: the clock, lifecycle and subprocess helpers, the GitHub App client with its fake, and the classifier for `devcontainer up` output. That is about 3,200 of roughly 38,000 lines of Go outside tests.

Freeport starts with copies of those packages and their tests, because Go’s `internal/` rule keeps another module from importing them. They are small and change rarely. A shared module can be extracted once Freeport runs and it is clear what stayed identical.

Freeport’s own repo is developed under supervision. It follows [the merge rules Drydock sets for its repositories](https://github.com/krelinga/drydock/blob/main/docs/deploy/repository-settings.md), and Freeport’s GitHub App is never installed on it. Freeport is the gate, so an agent must not be able to merge a change to it unreviewed.

## Decisions and status

Nine items are decided, six are proposed and waiting for confirmation, and two are open.

| Area | Position | Status |
| --- | --- | --- |
| Product split | Drydock for supervised work, Freeport for unsupervised work | Decided |
| Environment definition | `devcontainer.json`, the same for the agent and the human | Decided |
| Isolation boundary | The dev container runs inside a generic VM, with the devcontainer CLI inside that VM | Proposed |
| Substrate | Proxmox sibling VMs cloned from one template | Proposed |
| LAN access | None for agent workspaces | Decided |
| Egress | Isolated bridge with a VLAN per agent VM and proxy-only access through the Freeport VM | Proposed |
| Claude authentication | Long-lived token instead of a full login | Decided |
| Control | GitHub issues and pull requests behind an owner-applied label, SSH for manual work, no Remote Control | Decided |
| GitHub authentication | Short-lived repo-scoped App token in the VM, no credential proxy yet | Proposed |
| Other secrets | None in agent VMs | Proposed |
| Workflows | Shared public workflows repo, frozen callers, build and publish split, one dev container CI entry point | Decided |
| Repository | Freeport’s own repo, separate from Drydock’s | Decided |
| Shared code | Copies of Drydock’s general-purpose packages to start, a shared module later | Decided |
| Freeport’s own repo | Developed under supervision, with Freeport’s App never installed on it | Proposed |
| Merge gating | Leading option: auto-merge inside safe paths, release as the human gate | Open |
| VM lifetime | One VM per repo or one per task | Open |
| Name | Freeport. Earlier drafts called it Harbor. | Decided |

## Alternatives considered

The closest off-the-shelf fit, Claude Code cloud sessions, fails the requirement that the human and the agent share one environment.

| Alternative | Why it wasn’t chosen |
| --- | --- |
| [Claude Code cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web) | Strong isolation, but [the base image can’t be replaced and there is no shell in the session VM](https://code.claude.com/docs/en/cloud-environments). The dev container can’t be the environment, and a human can’t step in. |
| [Self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments) | In beta for Team and Enterprise plans only. |
| MicroVMs nested in the dev server, such as [Docker Sandboxes](https://docs.docker.com/sandboxes/) | Needs nested virtualization and puts agent VMs inside the machine that holds supervised work. Docker Sandboxes also defines environments with its own kits instead of `devcontainer.json`. |
| A stronger container runtime on the shared Docker host | `devcontainer.json` would still be read on the host, where it can mount host paths or ask for privileged mode. |
| LXC containers on Proxmox | They share the Proxmox host’s kernel. |
| [Remote Control](https://code.claude.com/docs/en/remote-control) for Freeport | Needs a full login in every VM. |
| A GitHub credential proxy from day one | Deferred. The token is already scoped to one repo and short-lived. |
| A secure mode inside Drydock | Drydock assumes a shared Docker host, secrets as environment variables, and VS Code forwarding. Only its general-purpose packages carry over. |
| Freeport inside Drydock’s repo | Free reuse of Drydock’s internal packages, but its agent guidance, release flow and CI all assume one product. |

## Open questions and next steps

The largest gap is how work lands. The isolation is designed in more detail than the path from a finished change to a release.

Open questions:

- VM lifetime: one VM per repo, with a warm cache and state that persists between tasks, or one per task, where nothing persists?
- Merge gating: which changes merge without a person, and which paths always need one?
- Publishing: what do the agent-heavy repos publish or deploy after a merge? The answer sets how strict the gates need to be.
- Task flow details: the label name, the edit window, how Freeport reports progress, and how it handles review comments.
- Claude token: how is it injected, rotated, and revoked, and does revocation take effect promptly?
- Token reach: can a setup token see or steer the account’s other Claude Code sessions, such as Drydock’s? Agent VMs must reach Anthropic’s API, so network isolation does not settle it. Drydock’s [Spike 12](https://github.com/krelinga/drydock/blob/6cac75c343f2f970f5bcbc580a681e501292192f/docs/design/spikes/12-token-reach.md) asks this, and its real-account run is still owed.
- Scope: Drydock’s open [prompt-injection design](https://github.com/krelinga/drydock/blob/5784a9606f783b4cdb014cc91f20c68e7d630485/docs/design/prompt-injection/prompt-injection-design.md) proposes an untrusted tier inside Drydock, with an inference-only credential, narrowed tokens, and later an egress proxy. Which parts stay there, and which are Freeport’s?
- Template: how is the VM template built and kept current?

Next steps, done by hand before any Freeport code:

- [ ] Build the VM template and clone one agent VM onto an isolated bridge.
- [ ] Stand up the proxy, then confirm `devcontainer up` and Claude Code work through it with the long-lived token. Record which hosts were needed.
- [ ] Attach VS Code to the dev container through the jump host.
- [ ] Mint a throwaway Claude token, revoke it, and confirm it stops working.
- [ ] Create the workflows repo with a CI workflow and a release workflow, and wire one repo’s frozen caller to it.

## Sources

Pages and repository files read for this design, between Dec 23, 2026 and the date at the top.

- Claude Code docs: [Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web), [Configure cloud environments](https://code.claude.com/docs/en/cloud-environments), [Self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments), [Remote Control](https://code.claude.com/docs/en/remote-control), [Authentication](https://code.claude.com/docs/en/authentication), [Enterprise network configuration](https://code.claude.com/docs/en/network-config), [Choose a sandbox environment](https://code.claude.com/docs/en/sandbox-environments)
- Proxmox VE wiki: [Nested Virtualization](https://pve.proxmox.com/wiki/Nested_Virtualization), [Firewall](https://pve.proxmox.com/wiki/Firewall), [User Management](https://pve.proxmox.com/wiki/User_Management), [Network Configuration](https://pve.proxmox.com/wiki/Network_Configuration)
- GitHub docs: [Reusable workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/reusing-workflow-configurations), [Deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments), [Choosing permissions for a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app), [Managing labels](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels), [Issue event types](https://docs.github.com/en/enterprise-server@3.23/rest/using-the-rest-api/issue-event-types)
- Docker docs: [Docker Sandboxes](https://docs.docker.com/sandboxes/)
- VS Code docs: [Dev Container CLI](https://code.visualstudio.com/docs/devcontainers/devcontainer-cli)
- Drydock repository: [CLAUDE.md](https://github.com/krelinga/drydock/blob/main/CLAUDE.md), [Repository settings](https://github.com/krelinga/drydock/blob/main/docs/deploy/repository-settings.md), [release-please config](https://github.com/krelinga/drydock/blob/main/release-please-config.json), [Prompt-injection design](https://github.com/krelinga/drydock/blob/5784a9606f783b4cdb014cc91f20c68e7d630485/docs/design/prompt-injection/prompt-injection-design.md), [Spike 12 report](https://github.com/krelinga/drydock/blob/6cac75c343f2f970f5bcbc580a681e501292192f/docs/design/spikes/12-token-reach.md)
