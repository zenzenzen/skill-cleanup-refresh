# Skill cleanup and refresh

![Skill Cleanup and Refresh: Find and update installed skills across your machines.](.github/branding/banner.jpg)

This skill helps an agent update installed skills across hosts and free space held by old copies. It keeps the inventory tied to files and upstream commits the agent actually checked. A bot can follow [SKILL.md](SKILL.md) directly. The diagram shows the same sequence for a person reviewing the run.

```mermaid
flowchart TD
    A[Identify hosts and active skill roots] --> B[Inventory installs, sources and backups]
    B --> C{Source and upstream verified?}
    C -- No --> D[Record unknown origin and preserve entry]
    C -- Yes --> E{Upstream changed?}
    E -- No --> F[Record current]
    E -- Yes --> G[Stage exact release and inspect changes]
    G --> H[Replace install and verify files]
    H --> I{Old copy duplicated or restorable?}
    I -- Yes --> J[Remove approved stale copy]
    I -- No --> K[Keep unique source or archive]
    D --> L[Report inventory and remaining work]
    F --> L
    J --> L
    K --> L
```

## Invoke it

Ask an agent with access to your skill directories to use `skill-cleanup-refresh`. Name the hosts or roots you want covered, and say whether to delete verified stale copies. For example:

> Use skill-cleanup-refresh on my Codex and Claude Code skill folders. Compare active installs with known upstreams, update supported skills, and remove old installed copies after verifying the replacements. Keep local profiles and unique research archives.

The skill works with filesystem skills on other hosts too. The agent should use that host’s own package manager for managed plugins and runtime-bundled skills.

## Inventory record

For a repeatable run, record one row per installed entry. A JSON object with the following fields is easy for another agent to inspect:

```json
{
  "host": "codex",
  "name": "example-skill",
  "installed_path": "/path/to/active/skill",
  "kind": "directory",
  "installed_digest": "sha256:...",
  "source": "owner/repository at commit ...",
  "status": "update available",
  "action": "install staged upstream snapshot"
}
```

Use `current`, `update available`, `locally modified`, `upstream removed or renamed`, or `origin unknown` for freshness `status`. Record a separate retention decision (active, on demand, reversibly disabled, native replacement, removal candidate), observed use or unknown, tested host/model/effort and substitute evidence. An inventory may contain private paths and names. Keep it on the owner’s machine unless they ask to share it.

## Install

Clone this repository into a skill root supported by your agent. For Codex:

```sh
git clone https://github.com/zenzenzen/skill-cleanup-refresh.git ~/.codex/skills/skill-cleanup-refresh
```

For a second agent host, install the same repository in that host’s skill root. The host can load the root `SKILL.md` without a script, language runtime, or network connection. Network access is needed when a later cleanup run checks upstream releases.

## What this release covers

The workflow grew from an inventory of 88 Codex and 39 Claude Code skills. It updated 25 active installs from verified upstream downloads, checked their files, and removed stale snapshots plus a dependency directory duplicated in a complete archive. Those observations shaped the instructions. This repository contains the reusable procedure and no private inventory or backup contents.
