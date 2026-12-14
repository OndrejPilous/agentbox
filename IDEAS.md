# Ideas (not planned yet)

## Read-only shared agent config with a merge on exit

`~/.config/agentbox/<agent>` is writable and shared by all VMs. That is a persistence channel: a VM can plant a hook,
MCP server or instruction that later VMs run. A possible fix:

- Mount the config dirs read-only and copy them onto the VM disk when the VM starts.
- When the VM exits, diff the VM copy against the host and show the changes (for example with `git diff --no-index`).
- Ask whether to merge the changes back, so agents keep improving their config, but only with your review.

## Auth-token proxy

VM-local logins (`~/.claude.json`, OpenCode auth) are lost with each ephemeral VM. A host proxy could add the real
tokens to outgoing requests, so the VM only sees placeholders. That fixes both persistence and secret exposure.

## Smaller or cheaper VM disks

- Put agentbox's own `LIMA_HOME` (e.g. `~/.lima-agentbox`) on a reflink filesystem (XFS/btrfs LV or loop file).
  `limactl clone` then uses copy-on-write: instant clones that start at about 0 bytes. This needs a one-time `sudo` setup.
- Move heavy toolchains (.NET, JDK+Maven, Go) out of the base and install them on demand, or as layers.

## Warm VM pool

Keep one or two pre-booted clones of the base ready, so starting a VM skips the boot. This adds complexity
(pool management, staleness, RAM use).

## Network egress allow-list

Restrict VM egress to an allow-list through a host proxy.
