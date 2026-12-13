---
name: skill-cleanup-refresh
description: Inventory installed agent skills, compare them with identifiable upstream releases, refresh supported installs, and reclaim space from verified stale copies. Use when someone asks to update, reinstall, or clean up skills across agent hosts.
---

# Skill cleanup and refresh

Treat an installed skill, its source checkout, a downloaded release, and a backup as separate objects. A matching name alone does not establish that their contents or owners match.

## Start with scope and authority

Identify the hosts and skill roots the user wants maintained. Record the user’s requested updates and deletions, any protected personal skills, and recent update evidence. Current files and upstream commits determine freshness. A prior report supplies a lead to check.

Use the host’s native skill or plugin manager for managed packages. Leave runtime-bundled system skills to the runtime unless the user explicitly asks to replace them. This workflow applies to filesystem installs and source checkouts that the current task can reach.

## Inventory before changing files

For each active skill entry, record its host, path, name, directory or symlink type, resolved target, file digest, declared version if present, and source evidence. Record the size and location of backup directories separately. Identify the actual source through a checkout remote, a package manifest, a recorded installer, or a byte-for-byte source match. Label an uncertain source as unknown.

Compare against an exact upstream ref; preserve unresolved local changes. Keep two separate statuses: **freshness** (current, update available, locally modified, upstream removed or renamed, origin unknown) and **retention** (active, on demand, reversibly disabled, replaced by a native capability, removal candidate). A missing usage record means unknown, not unused. Check for a prior update before downloading again.

## Test native overlap before trimming

Distinguish installed, enabled, discovered, actually loaded and causally useful. On Codex, verify the actual host model, effort and discoverability; Astra 6.2 and 6.3 are distinct test conditions, and persistent reasoning is a separate Astra 6.3 capability only where the host confirms it. A native tool or a shorter prompt does not establish parity. Compare one change at a time on the same model, scope and frozen tests, preserving approval and deterministic checks. Verify which instructions and tools each run could actually see; an ignore flag or fresh worktree alone is insufficient. Prefer a native explicit/on-demand switch or reversible disable, then confirm discovery on a fresh turn. Do not treat an unopened skill or advertised feature as grounds for deletion.

## Prepare each update

Download an exact upstream ref into a staging directory. Record its URL, commit or release, and digest. Inspect its skill entry and included resources. Stage only the skills already installed or specifically requested. If a source checkout has unrelated changes, leave that checkout intact and install a reviewed snapshot from the upstream ref. Resolve upstream renames against local invocations before removing an older name.

Create a replacement beside each target. Compare the staged copy with the source, then swap it into the active skill root. Keep the prior target available until the replacement is present and verified. For a symlink, record its old target before replacing it. On a failed swap, restore the prior entry. Check the new entry, required local links, and any host-specific wrapper. Run the host’s normal discovery check when the user needs confirmation that the skill loads. An updated install may need a new agent turn before it appears in the host’s skill list.

## Reclaim space

Classify each backup before deleting it. A dated copy of an older installed skill is a deletion candidate after the replacement is verified. A source repository, private profile, research snapshot, or the only complete archive is a separate asset. Keep at least one complete restorable copy when removing duplicated contents from an archive or backup. Compare file hashes, archive entries, and symlink targets before treating two trees as duplicates.

Delete only the paths covered by the user’s cleanup request. Verify each path is inside the intended backup or temporary directory and outside active skill roots. Report the paths removed and storage reclaimed. Preserve an unsupported or locally customized active skill while its source is unresolved, even when an upstream project has dropped the name.

## Finish with a readable inventory

Report active skill counts per host, the upstream refs checked, updated and already-current installs, deferred entries and why they were deferred, backups removed, and remaining backup size. Verify the active entries against staged digests and check for broken symlinks. State which source checkouts stayed at an older commit because they contain local edits. Keep any inventory artifact local when it includes usernames, private paths, or skill names the owner has not chosen to publish.

Use the [operator guide](README.md) for a compact diagram and an inventory record format.
