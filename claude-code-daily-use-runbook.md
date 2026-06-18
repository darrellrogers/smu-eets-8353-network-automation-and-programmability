# Claude Code for Daily Use — Two-VM HA Setup

> **Companion runbook for the 20-minute presentation.** Everything covered in the deck, in the level of detail you'd want when actually doing the work. Written for Darrell's Sedna + homelab context.
>
> _Last updated: May 2026_

---

## Table of contents

1. [The architecture in plain English](#1-the-architecture-in-plain-english)
2. [Day 1: install on both VMs](#2-day-1-install-on-both-vms)
3. [Shared state on Synology NFS](#3-shared-state-on-synology-nfs)
4. [Authentication](#4-authentication)
5. [Default authorizations and the permissions model](#5-default-authorizations-and-the-permissions-model)
6. [CLAUDE.md — your persistent memory](#6-claudemd--your-persistent-memory)
7. [Skills](#7-skills)
8. [MCP servers](#8-mcp-servers)
9. [Building the custom Sedna MCP](#9-building-the-custom-sedna-mcp)
10. [Failover runbook](#10-failover-runbook)
11. [Daily workflow](#11-daily-workflow)
12. [Tips and tricks](#12-tips-and-tricks)
13. [Pitfalls](#13-pitfalls)
14. [Appendix — useful slash commands](#14-appendix--useful-slash-commands)

---

## 1. The architecture in plain English

Two Ubuntu 24.04 VMs running on two different Proxmox hosts. They are configured _identically_ — same Node version, same Claude Code version, same NVM layout, same shell aliases. Only the hostname and IP differ.

| Role | Hostname | Host | IP |
|---|---|---|---|
| Primary | `claude-dev` | `pvmehost1` | `192.168.4.58` |
| Standby | `claude-dev-bkp` | `pvmehost2` | `192.168.4.59` |

The trick that makes this work: **persistent state lives on Synology NFS**, not on either VM's local disk. Both VMs mount `/mnt/synology-shared/claude-shared/` and use symlinks to put `CLAUDE.md`, `commands/`, and `projects/` under `~/.claude/`. Either VM, when it starts a session, sees the same conversation history and the same custom configuration as the other.

**Cold standby, never both at once.** Run `claude` on one VM at a time. NFS does protect against corruption with file locks, but two clients writing to the same session-state files leads to confused last-write-wins behavior and the dreaded `.nfs00000000XXXXX` silly-rename files when one client kills a process while another has the file open. Treat the standby as cold standby and you avoid the problem entirely.

> **Why active/standby and not active/active?** Claude Code's session state is per-directory and assumes a single writer. There's no merge logic. A two-VM cold-standby setup is dramatically simpler and gives you the actual property you want — survival of one host failing — without the pain.

---

## 2. Day 1: install on both VMs

Run **identical** steps on `claude-dev` and `claude-dev-bkp`. Don't drift.

### 2.1 Node 20 via nvm

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# Reload shell (or source ~/.bashrc)
exec $SHELL -l

nvm install 20
nvm alias default 20
node --version    # v20.x.x
```

### 2.2 Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code

claude --version   # confirm install
```

### 2.3 Pin the version in shared CLAUDE.md

Add a line to your shared `CLAUDE.md` like:

```markdown
## Tooling versions (both VMs)
- Node:        20.x  (nvm default)
- Claude Code: <whatever version> — upgrade both VMs together
```

This is the human-readable contract. If the standby ever drifts ahead of the primary, you're risking a behavior change discovered during a real failover.

### 2.4 Snapshot

Before doing anything else, take a Proxmox snapshot of each VM. Name them `claude-code-installed`. This is your known-good rollback if a future upgrade breaks things.

---

## 3. Shared state on Synology NFS

### 3.1 Mount the share

Add to `/etc/fstab` on both VMs:

```
synology:/volume1/claude-shared  /mnt/synology-shared  nfs  defaults  0 0
```

```bash
sudo mkdir -p /mnt/synology-shared
sudo mount -a
ls /mnt/synology-shared/claude-shared/
```

### 3.2 Replace local config with symlinks

Run the following block **on both VMs**. Important: only run after you've already used Claude Code at least once on the primary so the directory structure exists.

```bash
# CLAUDE.md
rm -f  ~/.claude/CLAUDE.md
ln -s  /mnt/synology-shared/claude-shared/CLAUDE.md   ~/.claude/CLAUDE.md

# Custom slash commands
rm -rf ~/.claude/commands
ln -s  /mnt/synology-shared/claude-shared/commands    ~/.claude/commands

# Per-project session state
rm -rf ~/.claude/projects
ln -s  /mnt/synology-shared/claude-shared/projects    ~/.claude/projects

# Skills (also shared)
rm -rf ~/.claude/skills
ln -s  /mnt/synology-shared/claude-shared/skills      ~/.claude/skills
```

### 3.3 Verify

```bash
ls -la ~/.claude/ | grep '\->'
# Should show 4 symlinks pointing at /mnt/synology-shared/claude-shared/...
```

### 3.4 What to share, what to keep local

| Item | Location | Why |
|---|---|---|
| `CLAUDE.md` | NFS | Same context on both VMs |
| `commands/` | NFS | Custom slash commands |
| `projects/` | NFS | Session history per-directory |
| `skills/` | NFS | Skill definitions |
| `.credentials.json` (OAuth token) | **Local** | Device-bound; sharing corrupts auth |
| `settings.json` | **Local** | Per-host MCP scope and version paths |
| `~/.npm-global/` | **Local** | Node packages installed locally |
| `~/.ssh/`, `/etc/...` | **Local** | OS-level state |

> **Stale `.nfs00000000...` files** in the shared dir indicate a process got killed while it had a file handle open. They self-clean when the NFS server times out the handle (typically minutes). If they linger more than a few hours, unmount/remount the share.

---

## 4. Authentication

Use **Claude.ai subscription auth** (Pro or Max plan), not an API key. This bills against your subscription rather than charging API spend, which matters if your workspace has spend limits.

### 4.1 Make sure no API key is leaking

```bash
grep -E 'ANTHROPIC_API_KEY' ~/.bashrc ~/.profile /etc/profile.d/*.sh 2>/dev/null
```

If anything matches, comment it out and re-source. Claude Code prefers `ANTHROPIC_API_KEY` when present, which silently switches you onto the API billing path.

### 4.2 Login flow (headless SSH)

```bash
claude
# inside the prompt:
/login
```

Claude Code prints an OAuth URL. Because you're SSH'd in from a Windows desktop, the browser doesn't auto-open — you copy the URL, paste it into a browser on your desktop, complete OAuth, and paste the resulting code back into the terminal.

The token gets stored in `~/.claude/.credentials.json` (or similar) on the local VM only. **Do not symlink this to NFS.** Each VM authenticates separately.

### 4.3 Keep the standby authenticated

Tokens expire after ~30 days of non-use. Cold-start the standby once a month:

```bash
ssh drogers@claude-dev-bkp
claude /status     # check if auth is still valid
# if expired:  claude  then /login
```

Better yet, automate it: set a reminder in ClickUp tied to the first of every month.

### 4.4 Verify which auth mode is active

```bash
claude /status
```

It tells you whether you're on subscription auth or API auth.

---

## 5. Default authorizations and the permissions model

Claude Code asks before running shell commands or editing files. You can pre-approve patterns globally (via `~/.claude/settings.json`) or per-project (via `.claude/settings.json` checked into the repo).

### 5.1 Recommended global rules

Edit `~/.claude/settings.json` (this stays local to each VM since it can include host-specific paths):

```json
{
  "permissions": {
    "allow": [
      "Bash(git status:*)",
      "Bash(git diff:*)",
      "Bash(git log:*)",
      "Bash(ls:*)",
      "Bash(cat:*)",
      "Bash(grep:*)",
      "Bash(find:*)",
      "Bash(kubectl get:*)",
      "Bash(kubectl describe:*)",
      "Bash(tofu plan:*)",
      "Bash(tofu validate:*)",
      "Bash(tofu fmt:*)"
    ],
    "deny": [
      "Bash(rm -rf /*)",
      "Bash(shutdown:*)",
      "Bash(reboot:*)",
      "Bash(git push origin master:*)",
      "Bash(git push origin patch:*)"
    ]
  }
}
```

### 5.2 Per-project tightening

For production-touching repos, drop a `.claude/settings.json` into the repo root:

```json
{
  "permissions": {
    "ask": [
      "Bash(tofu apply:*)",
      "Bash(kubectl apply:*)",
      "Bash(kubectl delete:*)"
    ],
    "deny": [
      "Bash(tofu destroy:*)"
    ]
  }
}
```

This file should be committed and reviewed in MR — same as any other infra change.

### 5.3 Quick categorization

| Category | Examples |
|---|---|
| **Always allow** | Read-only git, ls/cat/grep/find, `kubectl get`/`describe`, `tofu plan`/`validate` |
| **Ask each time** (default) | `git push`, `git commit`, `kubectl apply`/`delete`, `tofu apply`/`destroy`, anything against production hosts |
| **Always deny** | `rm -rf /<absolute>`, `shutdown`/`reboot`, direct edits to OpenBao secrets, pushes to `master` or `patch` |
| **Project overrides** | `.claude/settings.json` per repo — tighter for prod, looser for sandbox |

---

## 6. CLAUDE.md — your persistent memory

This file is loaded automatically into every Claude Code session. Yours lives at `/mnt/synology-shared/claude-shared/CLAUDE.md`, symlinked to `~/.claude/CLAUDE.md` on both VMs.

### 6.1 What to put in it

- **Identity:** your name, email, GitLab username, org
- **Sites and conventions:** branch model, provider versions, secret paths
- **Host inventory:** Proxmox hosts, iLO addresses, OpenBao paths (NOT plaintext credentials)
- **Hard rules:** "Never push directly to master or patch", "Never echo secrets"

### 6.2 Example structure

```markdown
# Sedna Infrastructure — Claude Code context

## Identity
User: drogers@sedna.net  |  GitLab: drogers7  |  Org: sedna-inc

## Sites
- azp-1 (Iron Mountain Phoenix) — primary
- wpa-1 (Franklin / Boyers) — standby

## Conventions
- Branch model: dev / next / master / patch  (per Peter's strategy guide)
- All CI secrets via OpenBao + CI_JOB_JWT_V2  (never GitLab CI variables)
- Proxmox provider: bpg/proxmox ~> 0.66       (migrated from telmate)

## Hosts (creds in OpenBao, never in this file)
| Host       | IP            | iLO IP        | Vault path                   |
|------------|---------------|---------------|------------------------------|
| pvmehost1  | 192.168.4.10  | 192.168.4.110 | secret/proxmox/pvmehost1     |
| pvmehost2  | 192.168.4.11  | 192.168.4.111 | secret/proxmox/pvmehost2     |

## Tooling versions
- Node 20.x (nvm default on both VMs)
- Claude Code <pinned version>

## Never
- Push directly to master or patch
- Echo plaintext secrets to terminal
- Commit anything that looks like a token to GitLab
```

### 6.3 Rules of thumb

| Rule | Why |
|---|---|
| **Reference, don't store secrets** | Use OpenBao paths; one leak = full rotation |
| **Stay under ~300 lines** | Bigger files dilute attention; the model reads less carefully |
| **Project-level for repo-specific rules** | A `CLAUDE.md` in a repo root is auto-loaded when you cd into it |
| **Update via merge** | Treat changes like infra — have Jordan review |

---

## 7. Skills

A skill is a folder containing a `SKILL.md` file. Claude Code reads the YAML front-matter `description` of every skill on session start, and pulls a skill in automatically when the task matches the description. There is no SDK, no build step. Skills are just markdown, optionally with supporting scripts and reference files.

### 7.1 Where they live

```
/mnt/synology-shared/claude-shared/skills/   ← shared, both VMs
├── proxmox-runbook/
│   ├── SKILL.md
│   └── references/
├── openbao-secrets/
│   └── SKILL.md
├── gitlab-mr-flow/
│   ├── SKILL.md
│   └── scripts/
├── talos-cluster/
│   └── SKILL.md
├── sedna-ci-templates/
│   └── SKILL.md
└── smu-coursework/
    └── SKILL.md

~/.claude/skills/    ← (optional) host-local, only-on-this-VM
```

Project-scoped skills go in `.claude/skills/` inside a repo and travel with the repo on clone.

### 7.2 Anatomy of SKILL.md

```markdown
---
name: proxmox-runbook
description: Use when the user asks to provision, patch, or troubleshoot
  a Proxmox VM at Sedna. Covers tofu workflows for the proxmox-vms module
  and the bpg/proxmox provider conventions.
---

# Proxmox runbook

## When to use this skill
- New VM in azp-1 or wpa-1
- Migrating from telmate to bpg modules
- iLO/IPMI debugging on pvmehost1 / pvmehost2

## Steps
1. Read `secret/proxmox/<host>` from OpenBao for the API token
2. Run `tofu plan` against the target stack in `infrastructure/proxmox/...`
3. Open MR via `glab mr create`, request review from Jordan
4. After merge, run `tofu apply` from the CI pipeline (not locally)

## References
- Provider docs in references/bpg-proxmox-cheatsheet.md
- Sedna conventions in /mnt/synology-shared/claude-shared/CLAUDE.md
```

### 7.3 Building your first skill — the workflow

1. **Notice repetition.** If you've copy-pasted the same context into Claude Code three times, it's a skill.
2. **Make the folder.**
   ```bash
   mkdir -p /mnt/synology-shared/claude-shared/skills/proxmox-runbook
   cd /mnt/synology-shared/claude-shared/skills/proxmox-runbook
   ```
3. **Write SKILL.md.** Front-matter `name` and `description` are what Claude matches on. Be concrete — vague descriptions never trigger.
4. **Test.** Open a Claude Code session, ask a question that should trigger the skill. If it doesn't activate, make the description more specific. Good descriptions name the user action and the technology, not abstractions.

### 7.4 Skills worth building first

| Skill | What it captures | Triggers when |
|---|---|---|
| `proxmox-runbook` | bpg/proxmox conventions, plan/apply order, snapshot rules | Tasks touching pvmehost1/2 or modules/proxmox-vms |
| `openbao-secrets` | Vault paths, JWT auth flow with `CI_JOB_JWT_V2`, rotation | Mention of OpenBao, secrets, CI variables |
| `gitlab-mr-flow` | Branch model (dev/next/master/patch), reviewer = Jordan, MR template | Creating MRs or branch operations |
| `talos-cluster` | Talos config patches, machine config layout, headframe vs workload | Talos / Kubernetes node provisioning |
| `sedna-ci-templates` | Shared pipeline includes, pre-commit hooks (~2k lines saved) | Editing `.gitlab-ci.yml` or new CI pipelines |
| `smu-coursework` | Lab notes, Ansible examples, Jinja2 patterns from your deck | Coursework / homework references |

### 7.5 Description quality matters

```yaml
# ❌ Won't trigger reliably
description: Helps with infrastructure stuff

# ✅ Triggers consistently
description: Use when the user runs tofu plan against modules/proxmox-vms,
  or asks about the bpg/proxmox provider, or needs to provision a VM in
  azp-1 or wpa-1. Covers the migration from telmate.
```

---

## 8. MCP servers

Model Context Protocol lets Claude Code call external systems through structured tools instead of pasting CLI output. Each MCP server exposes a set of tools; Claude picks the right one based on the task.

### 8.1 Three scopes

| Scope | Stored in | Loads in | Use when |
|---|---|---|---|
| **local** (default) | `~/.claude.json` (per-project entry) | The single project where added | Experimenting; server has secrets you don't want in the repo |
| **project** | `.mcp.json` in repo root | Every clone of that repo | Team workflows; the proxmox/k8s/glab servers your repo expects |
| **user** | `~/.claude.json` (no project key) | Every project on this machine | Personal helpers; doc-fetch tools; general utilities |

### 8.2 Adding a server

```bash
# user scope
claude mcp add -s user kubernetes -- npx mcp-server-kubernetes

# project scope (commits .mcp.json)
claude mcp add -s project proxmox -- npx proxmox-mcp

# remove
claude mcp remove kubernetes
```

You can also edit `~/.claude.json` or `.mcp.json` directly:

```json
{
  "mcpServers": {
    "kubernetes": {
      "type": "stdio",
      "command": "npx",
      "args": ["mcp-server-kubernetes"]
    }
  }
}
```

### 8.3 Verify connectivity

Inside a Claude Code session:

```
/mcp
```

Lists configured servers and connection status (`connected` / `disconnected`).

### 8.4 Recommended servers for Sedna

| Server | Scope | Why |
|---|---|---|
| **kubernetes** (`mcp-server-kubernetes`) | user | Read/describe across `cluster-staging-prod` and homelab Talos. No kubectl copy-paste. |
| **proxmox** (`proxmox-mcp`) | project | Inventory pvmehost1/2, list VMs, snapshots — wraps API calls against your bpg/proxmox setup. |
| **openbao** (custom) | project | Read vault paths instead of pasting tokens. Never echoes plaintext. |
| **filesystem** (`@modelcontextprotocol/server-filesystem`) | user | Browse `~/infrastructure/modules` without tail-and-paste; shines on multi-repo edits. |
| **context7** (`@upstash/context7-mcp`) | user | Pulls authoritative docs (kubectl, tofu, bpg/proxmox) inline — saves a tab switch to docs sites. |

### 8.5 Example install commands

```bash
claude mcp add -s user  kubernetes  -- npx mcp-server-kubernetes
claude mcp add -s project proxmox   -- npx proxmox-mcp
claude mcp add -s project openbao   -- ./scripts/openbao-mcp.sh
claude mcp add -s user  filesystem  -- npx -y @modelcontextprotocol/server-filesystem ~/infrastructure
claude mcp add -s user  context7    -- npx -y @upstash/context7-mcp
```

> **Keep the set small.** Each MCP server's tool descriptions get loaded into context. Five well-chosen servers beats fifteen noisy ones; with too many, the model spends context picking between tools instead of doing work.

---

## 9. Building the custom Sedna MCP

The general-purpose GitLab MCP server didn't reliably pick up your environment variables when running as a Claude Code subprocess (you ran into this earlier). The fix is a small custom MCP that wraps the three tools you actually use daily — `glab` (CLI you already trust), OpenBao (kv reads), and the bpg/proxmox provider via the Proxmox API.

### 9.1 Why a custom one is worth the effort

- **Wraps `glab` directly** — bypasses the env-var passthrough issue with off-the-shelf GitLab MCPs
- **Speaks OpenBao natively** — references vault paths in tool calls, never returns plaintext to chat
- **Knows your topology** — exposes pvmehost1/2 by name, not by ID

### 9.2 Skeleton (Python with FastMCP)

```python
# sedna-mcp/server.py
from fastmcp import FastMCP
import subprocess, os, json, hvac  # hvac = HashiCorp Vault client; works with OpenBao

mcp = FastMCP("sedna-mcp")

# --- glab tools ---
@mcp.tool()
def list_open_mrs(project: str) -> str:
    """List open merge requests for a sedna-inc project."""
    out = subprocess.run(
        ["glab", "mr", "list", "-R", f"sedna-inc/{project}", "--output", "json"],
        capture_output=True, text=True, check=True,
    )
    return out.stdout

@mcp.tool()
def create_mr(project: str, source: str, target: str, title: str) -> str:
    """Create a merge request following Sedna's branch model."""
    if target in ("master", "patch") and source not in ("next", "patch"):
        return "ERROR: Sedna policy disallows direct MRs to master/patch from this source."
    out = subprocess.run(
        ["glab", "mr", "create", "-R", f"sedna-inc/{project}",
         "-s", source, "-b", target, "-t", title, "--yes"],
        capture_output=True, text=True, check=True,
    )
    return out.stdout

# --- OpenBao tools ---
@mcp.tool()
def vault_read(path: str) -> dict:
    """Read a secret from OpenBao. Returns metadata only — never raw values to chat."""
    client = hvac.Client(url=os.environ["OPENBAO_ADDR"], token=os.environ["OPENBAO_TOKEN"])
    secret = client.secrets.kv.v2.read_secret_version(path=path)
    return {
        "path": path,
        "keys": list(secret["data"]["data"].keys()),
        "version": secret["data"]["metadata"]["version"],
    }

# --- Proxmox tools ---
@mcp.tool()
def list_vms(host: str) -> str:
    """List VMs on a Proxmox host (pvmehost1 or pvmehost2)."""
    if host not in ("pvmehost1", "pvmehost2"):
        return "ERROR: unknown host"
    # Real implementation: call Proxmox API with token from OpenBao
    ...

if __name__ == "__main__":
    mcp.run()
```

### 9.3 Install into Claude Code

```bash
# project scope so the .mcp.json travels with the repo
claude mcp add -s project sedna-mcp -- python /path/to/sedna-mcp/server.py
```

### 9.4 Security model

- **Tokens stay outside the LLM.** The MCP server reads OpenBao, gets the value, uses it to call Proxmox/glab, and only returns the *result* — never the token — to Claude.
- **Hard-coded policy checks.** The `create_mr` example refuses to target `master`/`patch` from arbitrary sources. The model can't override this no matter how it's prompted.

---

## 10. Failover runbook

The whole point of the two-VM setup. Practice this once a month so you know it works when you actually need it.

### 10.1 The procedure

```
0:00  pvmehost1 unreachable, OR planned maintenance window
0:10  ssh drogers@claude-dev-bkp     (192.168.4.59)
0:25  ls -la ~/.claude/ | grep '\->' (verify all 4 symlinks present)
0:30  claude /status                 (verify auth — re-/login if needed)
0:45  cd ~/staging                   (or wherever you were working)
0:50  claude
0:55  Session resumes — same projects/, same custom commands
```

### 10.2 What is preserved

| Item | Status |
|---|---|
| Session conversation history (per-directory) | ✅ via `projects/` on NFS |
| Custom slash commands | ✅ via `commands/` on NFS |
| Skills | ✅ via `skills/` on NFS |
| `CLAUDE.md` context | ✅ via the symlink |
| Project-scoped `.mcp.json` | ✅ committed to repo |

### 10.3 What needs attention

| Item | Action |
|---|---|
| OAuth token | Local to each VM. Re-`/login` if standby is stale (>30 days idle) |
| User-scope MCP servers | Stored in local `~/.claude.json`. Re-add or sync |
| `~/.claude/settings.json` | Local — keep an identical copy on both VMs |
| Anything you modified on primary's local FS | Not synced; recreate or rebase from git |

### 10.4 Coming back to primary

When `pvmehost1` is back, the order matters:

1. Stop `claude` on the standby cleanly (Ctrl+C, then exit)
2. Wait 60 seconds for any open NFS file handles to release (if not, you'll see `.nfs00000000...` files)
3. Start `claude` on the primary

You can `ls /mnt/synology-shared/claude-shared/.nfs* 2>/dev/null` to check for stale handles.

### 10.5 If something goes wrong

| Symptom | Likely cause | Fix |
|---|---|---|
| `/compact` returns ENOENT | Symlink target missing or wrong | Re-check `~/.claude/projects` resolves to the populated NFS dir |
| Conversation history empty | Session file in `projects/-home-drogers-XYZ/` not loaded | `cd` to the right directory before `claude`; that's how Claude Code keys session state |
| Auth fails on standby | Token expired | `claude /login` — copy URL, paste back |
| MCP server refuses to start | Project-scoped `.mcp.json` references absolute path that differs between VMs | Use `npx` or relative paths in `.mcp.json` |

---

## 11. Daily workflow

### 11.1 Morning

```bash
ssh drogers@claude-dev          # SSH from Windows desktop
                                # VS Code Server reachable at :8080 in browser
tmux new -s work                # named session so reattach works
cd ~/staging
claude                          # let it auto-load CLAUDE.md
```

First thing: `Read /mnt/synology-shared/claude/Daily Notes/Darrell Master Checklist.md` so the agent has today's context.

### 11.2 Mid-task

- Ask Claude to read a specific MR via the custom MCP (or `glab mr view N`)
- Use `/compact` to collapse history when you finish a logical chunk
- Commit early, push often — the agent works better against a clean tree

### 11.3 End of session

- If you changed `CLAUDE.md`, commit through MR and snapshot the VM if changes are significant
- Push CI template / module updates
- Drop a short note in your Daily Notes: "left at MR !14, talos-cluster module"
- Let the session save naturally on exit

### 11.4 Weekly

- Update Claude Code on **both** VMs together: `npm update -g @anthropic-ai/claude-code`
- Cold-start the standby VM, verify auth, let it run for a minute, shut down — confirms failover would work
- Trim `CLAUDE.md` if it's growing past 300 lines
- Review `skills/` — drop or rewrite any that aren't triggering when expected

---

## 12. Tips and tricks

### 12.1 `/compact` early, not late

Don't wait until 80% context to compact. When you finish a logical chunk (a refactor done, an MR opened), `/compact` to keep the next task starting clean. The model's reasoning gets noticeably worse past 50% context utilization.

### 12.2 Pin Claude Code versions

A surprise upgrade on the standby breaks your failover plan because behavior may have changed. Run the same major version on both VMs and upgrade them together.

### 12.3 Use `glab` over MCP for write operations

Reads through MCP are fine. For commits / pushes / MR creation, `glab` is more reliable than the MCP-based GitLab integrations. Wrap `glab` calls in your custom MCP if you want them callable as tools.

### 12.4 One repo, one `.mcp.json`

Project-scoped MCPs travel with the repo on clone. Anyone who clones gets the same Claude Code experience. New Sedna engineers ramp faster.

### 12.5 Short slash commands

If you type the same phrase twice in a session, save it as `~/.claude/commands/<name>.md`. Now `/<name>` runs it. Some that earn their keep: `/check-mr` (run lint + test before opening MR), `/sync-modules` (pull all 13 module repos), `/who-am-i` (print current GitLab + git config + active context).

### 12.6 Dry-run dangerous tools

In your `proxmox-runbook` or `kubernetes` skills, write instructions like "before any `tofu apply` or `kubectl apply`, summarize the plan and ask for explicit 'apply' confirmation". This converts the "always allow" trap into a soft barrier.

### 12.7 Treat `CLAUDE.md` like infrastructure

Changes go through MR. Jordan reviewing a `CLAUDE.md` edit is as valid as reviewing Terraform — it changes how the agent acts in production work.

### 12.8 Backup the standby auth monthly

Re-`/login` on the backup VM monthly so the token doesn't expire when you actually need it. Set a recurring ClickUp task.

### 12.9 Use `tmux` so SSH disconnects don't kill long sessions

`tmux new -s work` once, `tmux attach -t work` after. A flaky VPN or reboot doesn't lose your context.

### 12.10 Capture session continuation context in your Daily Notes

End-of-session, jot 2-3 lines: where you stopped, what's next, any open tab worth re-opening. The next session starts dramatically faster when this exists.

---

## 13. Pitfalls

### 13.1 Running Claude Code on both VMs at once

**Why bad:** `.nfs00000000...` silly-rename files appear when one VM kills a process while another holds the file open. Last-write-wins on session state means lost history.

**Fix:** Treat the second VM as cold standby. Only start it when primary is down.

### 13.2 Symlinking `~/.claude/.credentials.json` to NFS

**Why bad:** OAuth tokens are device-bound. Two VMs sharing one credential corrupts auth — the token gets invalidated when the second device tries to use it.

**Fix:** Keep credentials local on each VM. `/login` separately on each.

### 13.3 Plaintext secrets in `CLAUDE.md` or `.mcp.json`

**Why bad:** These files get committed to git and end up in history. Exactly what happened with the `tofu@pam!gitlab` token incident — once it's in git history, even removing it doesn't help; you have to rotate.

**Fix:** Reference OpenBao paths, never raw values. Custom MCPs and skills should fetch secrets at runtime, never embed them.

### 13.4 Adding 15 MCP servers because they all look useful

**Why bad:** Each MCP server's tool descriptions consume context window. Past ~5 active servers, the model spends more time picking among tools than doing work. Quality of reasoning drops.

**Fix:** Five servers max as a daily target. Audit monthly. Drop anything you didn't use that month.

### 13.5 Skill descriptions that are too vague

**Why bad:** "Helps with infrastructure" never triggers because the description doesn't match concrete user actions. The skill sits unused, you keep re-pasting context.

**Fix:** Concrete triggers naming the user action and the technology: "Use when the user runs `tofu plan` against modules/proxmox-vms or asks about the bpg/proxmox provider."

### 13.6 Forgetting that user-scope MCPs are local

**Why bad:** You add a useful MCP server on the primary at user scope; it's not present on the standby. During failover, the workflow that depended on it silently breaks.

**Fix:** Either keep an identical `~/.claude.json` on both VMs (rsync as part of monthly check), or use project-scope MCPs which travel via git.

### 13.7 Letting the standby VM drift on Claude Code version

**Why bad:** Behavior changes between versions. You've tuned skills and MCP usage for version X; standby is on version Y; failover surprises you.

**Fix:** Pin the version in `CLAUDE.md`. Upgrade both VMs in the same `npm update -g` session.

---

## 14. Appendix — useful slash commands

Drop these `.md` files into `/mnt/synology-shared/claude-shared/commands/` to make them available on both VMs.

### `/check-mr.md`

```markdown
---
description: Run all pre-MR checks for a Sedna repo and summarize results
---

Before opening an MR, please:
1. Run `tofu fmt -recursive .` and report any reformatting
2. Run `tofu validate`
3. Run `pre-commit run --all-files`
4. Run `glab ci lint` against `.gitlab-ci.yml`
5. Summarize the outcomes in a checklist; flag anything failing
6. Suggest the MR title and description following our template
```

### `/sync-modules.md`

```markdown
---
description: Pull latest from origin on all 13 Sedna module repos
---

For each directory under `~/infrastructure/modules/`:
1. `git fetch --all --prune`
2. `git status` — report any uncommitted changes
3. If clean and on `dev`: `git pull --ff-only`
4. Report a summary table: repo · branch · diverged/clean · last commit
```

### `/where-am-i.md`

```markdown
---
description: Print current shell, git, and Claude Code context
---

Run and summarize:
1. `hostname` and `whoami`
2. `pwd`
3. `git -C "$(pwd)" branch --show-current` (if in a git repo)
4. `git -C "$(pwd)" log -1 --oneline` (if in a git repo)
5. `claude /status` (auth mode, model, current project)
6. `claude mcp list` (active servers)
```

### `/proxmox-snapshot.md`

```markdown
---
description: Take a Proxmox snapshot of the current Claude Code VM
---

Use the `proxmox` MCP server (or call `pvesh` over SSH if MCP unavailable) to:
1. Identify the current VM ID via `hostname` matching against the inventory in `CLAUDE.md`
2. Take a snapshot named `pre-<task-tag>-<date>`
3. Report the snapshot ID and the current `local` storage utilization
4. Warn if `local` is above 70% utilization
```

---

## End notes

The whole architecture rests on three ideas:

1. **Shared state on NFS** — the brain of Claude Code (`CLAUDE.md`, `commands/`, `projects/`, `skills/`) lives in one place; both VMs see the same brain.
2. **Skills + MCP** — skills capture *how* you work; MCP gives Claude the hands. Keep both small and intentional.
3. **Practice the failover** — a standby you've never tested isn't a standby. Cold-start the backup once a month.

Everything else is detail.
