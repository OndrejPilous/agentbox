# agentbox — Lima sandbox for AI coding agents

`agentbox` runs AI coding agents (GitHub Copilot CLI, Claude Code, OpenCode, Pi) inside a
[Lima](https://lima-vm.io) VM. The agents can run any command, install packages, use Docker,
or break the VM. They cannot read your home directory, SSH keys, cloud credentials, or other
projects.

```bash
cd ~/Code/my-project      # top level of a clean git repo
agentbox copilot          # or: claude / opencode / pi / any command
agentbox                  # plain shell in the VM
agentbox --mount claude   # live project mount instead of a git clone (also for non-git dirs)
```

- **Isolation:** a full VM with its own kernel, no home mount and no host Docker socket. Docker runs rootless
  inside the VM, so agents get Docker without access to the host's.
- **A fresh VM every run:** each run is cloned from a prebuilt base image and deleted on exit. Nothing on the VM disk
  survives into the next run.
- **Only commits cross (clone mode, the default):** the VM gets its own git clone of your repo. Its commits come back
  as branches you review and merge; nothing from the VM is checked out or run on the host until you do.
- **Only listed credentials:** the VM sees no host environment except the `KEY=value` lines you put in an env file.

See [Security model and known gaps](#security-model-and-known-gaps) for what is *not* covered.

## Quick start

Requirements:

- Linux host with KVM (`/dev/kvm`, your user in the `kvm` group)
- Lima ≥ 2.0 (`limactl`), QEMU; `qemu-img` to shrink the base image

```bash
git clone <this repo> && cd agentbox
ln -s "$PWD/agentbox" ~/.local/bin/agentbox     # optional: put it on your PATH

# API keys / tokens for the agents: plain KEY=value lines, no quotes / export
mkdir -p ~/.config/agentbox
install -m 600 /dev/null ~/.config/agentbox/env
$EDITOR ~/.config/agentbox/env
#   ANTHROPIC_API_KEY=sk-ant-...
#   COPILOT_GITHUB_TOKEN=github_pat_...   (fine-grained PAT with "Copilot Requests")

cd ~/Code/my-project
agentbox claude
```

The first run builds the base image (`agentbox-base`), which takes about 6 minutes. Later runs clone it and reach the
prompt in about 15 seconds.

Instead of tokens, you can `/login` interactively in Copilot or Pi; the login is saved in the shared config dir and
persists. In Claude and OpenCode a `/login` is lost with the VM, so use the env file for them.

## Daily workflow

1. In a clean repo (everything committed or stashed), run `agentbox <agent>`. All local branches are pushed into the
   VM and your current branch is checked out there.
2. The agent works and commits in the VM.
3. To look at its work while it runs, from another host terminal in the project dir:

   ```bash
   agentbox fetch                       # VM branches → remote-tracking branches agentbox-<id>/<branch>
   git log -p main..agentbox-<id>/main  # review, then merge manually
   agentbox push feature-x              # send host branches into the VM (no force)
   ```

4. When you exit the agent, its branches are fetched. Commits that no host branch contains are saved as
   `saved/agentbox/<branch>`, and the VM is deleted. If the VM has uncommitted changes, you are asked first.
5. Review and merge:

   ```bash
   git log -p main..saved/agentbox/<branch>
   git merge saved/agentbox/<branch>    # or cherry-pick; delete the branch when done
   ```

Ignored files (`.env`, `node_modules`) are not copied in. If the agent needs one:
`limactl copy .env agent-my-repo-3fa9c1:$PWD/`.

Use `--mount` instead for directories that aren't git repos, or when you need uncommitted or ignored files. It is
less safe and slower; see [Mount mode](#mount-mode---mount).

## Configuration

Everything lives in `~/.config/agentbox/`:

```
~/.config/agentbox/
├── env                  KEY=value credentials, passed as env vars    (not mounted)
├── agent-vm.yaml        optional override of the repo's VM template   (not mounted)
├── tmux.conf            optional override of the repo's tmux.conf     (not mounted)
├── copilot/   ──▶ ~/.copilot          in the VM ┐
├── claude/    ──▶ ~/.claude           in the VM │ shared agent config:
├── opencode/  ──▶ ~/.config/opencode  in the VM │ mounted read-write into every VM
└── pi/        ──▶ ~/.pi               in the VM ┘
```

### Agent config

Each agent's dir is linked to its **default** location in the VM, so the agents need no flags or env vars.
Instructions, skills, agents, plugins, settings and MCP servers go there. `agentbox` always creates and mounts all
four dirs; an agent you don't install just gets an empty dir.

These dirs are separate from your host's own `~/.copilot`, `~/.claude`, etc.; nothing is copied from them. To reuse
your host setup, copy what you want, but not credential files:

```bash
cp ~/.claude/CLAUDE.md ~/.config/agentbox/claude/
cp -r ~/.claude/skills ~/.config/agentbox/claude/
```

The agents can edit their own config, and the edits go straight to the host and are shared by **all** VMs, including
later ones. Track the dir in git to see what they change:

```bash
git init ~/.config/agentbox
printf '%s\n' env pi/agent/auth.json >>~/.config/agentbox/.gitignore
```

Some state lives on the VM disk instead and is lost with each VM:

| Agent | VM-local (deleted on exit) | Why |
|---|---|---|
| Copilot | `session-store.db`, `session-state/`, `logs/` → links to `~/.local/state/copilot/` | SQLite in WAL mode does not work on the 9p mount ("file is not a database") |
| Claude | `~/.claude.json` (includes `/login`) | lives in `$HOME`, outside `~/.claude` |
| OpenCode | `~/.local/share/opencode` (DB, auth, sessions) | outside the linked config dir |

So Copilot session history (resume) does not carry over between runs. The Copilot links are created *inside* the
shared host dir and point to a guest path; on the host they show up as broken links, which is expected.

### Credentials

- `agentbox` starts `limactl shell` with an empty environment (`env -i`). It adds only `HOME`, `PATH`, `TERM`, and the
  `KEY=value` lines from `~/.config/agentbox/env`. Any other host variable (AWS, Azure, etc.) never reaches the VM.
- The env file itself is never mounted.
- Use another key set for one run with `AGENTBOX_ENV=/path/to/other.env agentbox ...`.

### VM template and tmux

`agent-vm.yaml` (the VM image) and `tmux.conf` in this repo are opinionated defaults. To change one, copy it to
`~/.config/agentbox/` and edit the copy; `agentbox` then uses it instead of the repo file, so `git pull` never
conflicts. Your copy doesn't get later changes to the default; diff it against the repo file after a pull.

```bash
cp agent-vm.yaml tmux.conf ~/.config/agentbox/   # in the repo clone; copy only what you change
agentbox base                                    # after any change to agent-vm.yaml
```

In `agent-vm.yaml`:

- VM size: `cpus`, `memory`, `disk` at the top (default 6 CPUs / 12 GiB / 60 GiB). Nested-VM size: the
  `override.yaml` line in the last provision script (4 CPUs / 6 GiB).
- Toolchains: the `apt-get install` list (drop .NET / JDK / Go to make the base smaller). The default has git,
  build-essential, ripgrep, jq, tmux, Node, Python, Go, OpenJDK 25 + Maven, .NET 10, uv/uvx, and QEMU + Lima +
  shellcheck (for nested VMs).
- Agent CLIs: the `npm install -g` line.
- Lima version for nested VMs: the release URL (keep it at your host's `limactl --version`).
- Anything else to preinstall: add it to the first provision script, before the `touch /var/lib/agentbox/installed`
  line. It runs once, when the base is built.

`tmux.conf` applies on the next run, no rebuild. Its prefix is `C-a`, not tmux's default `C-b`.

## Commands

| Command | What it does |
|---|---|
| `agentbox [command...]` | New VM with a git clone of the repo (clone mode); runs the command (default: a shell); deleted on exit |
| `agentbox --mount [command...]` | New VM with `$PWD` mounted read-write; deleted on exit |
| `agentbox base` | Build or rebuild the base image (after editing `agent-vm.yaml`, or to update the tools and agent CLIs) |
| `agentbox ls` | List agentbox VMs: name, status, owner (`alive`/`orphan`), mode, remote, project dir |
| `agentbox fetch [--vm NAME]` | Clone mode: fetch the VM's branches to `agentbox-<id>/<branch>` |
| `agentbox push [--vm NAME] <branch>...` | Clone mode: push host branches into the VM |
| `agentbox attach [--vm NAME] [command...]` | Run a command in an existing VM of this project dir; adopts an orphan |
| `agentbox -h` / `--help` | Show help |

- `agentbox` exits with the exit code of the command, e.g. `agentbox sh -c 'exit 3'` returns 3.
- `--mount` and the subcommands are only recognized as the first argument, so `agentbox ls` lists VMs instead of
  running `ls` in a VM. Use `agentbox sh -c 'ls ...'` for that.
- `--vm NAME` picks a VM when several run for the same directory; without it they are listed and the command fails.
- You can run several VMs for the same project at once. Each reserves 6 CPUs and 12 GiB RAM by default.
- Ctrl-C during the session goes to the VM. The VM is deleted once the command or shell has returned, or when
  `agentbox` gets `INT`, `TERM` or `HUP` (e.g. the terminal window is closed).
- `limactl shell <vm>` gives a raw shell in a running VM, without the env file.

## Security model and known gaps

The setup provides:

- **Isolation:** VM isolation, with no home mount and no host Docker socket.
- **A fresh VM every run:** nothing on the VM disk survives into the next VM.
- **A narrow project channel (clone mode):** only commits cross, and nothing from the VM is checked out or run on the
  host until you merge it.
- **Credentials:** only explicitly listed credentials reach the VM.

What crosses the VM boundary:

| Channel | Direction | Persistent across VMs? |
|---|---|---|
| VM disk | — | **No** (deleted on exit; fresh copy of the base each time) |
| Commits (clone mode) | host → VM on start and `push`, VM → host on `fetch` and exit | Only commits; you review and merge manually |
| Ignored files (`.env`, `node_modules`) | never (clone mode) | Copy in by hand with `limactl copy` if needed |
| Project dir (`--mount`) | two-way, live | **Yes**, see the mount warning |
| `~/.config/agentbox/<agent>` | two-way, live | **Yes** |
| `~/.config/agentbox/env` | host → VM env only | — |
| tmux.conf | host → VM copy | — |

Known gaps:

- **Shared agent config:** `~/.config/agentbox/<agent>` is writable and shared by all VMs. A VM can plant a hook, MCP
  server or instruction that later VMs run. Tracking `~/.config/agentbox` in git makes such changes visible.
- **`--mount`:** the project dir, including `.git` (hooks, config), is writable; see the mount warning. Commit or push
  before you run an agent.
- **Supply chain:** the base inherits whatever `agent-vm.yaml` downloads at build time (npm and apt packages).
- **Network:** egress is unrestricted. An agent can send anything it can read (project files, injected keys) over the
  network.
- **Concurrent sessions:** concurrent writes to the same shared config file use last-writer-wins.
- **Nested VMs:** changes to `agentbox` made in a VM come home as commits and then run on the host, outside the
  sandbox. Review them before you merge.

Possible future steps are in [IDEAS.md](IDEAS.md).

## Reference

### How it works

```
Host                                             Lima VM "agent-<project>-<id>"
────                                             ──────────────────────────────
project repo (clone mode)   ── git over ssh ───▶  own git clone, same path, on the VM disk
$PWD (--mount only)         ── 9p mount, rw ──▶  same path
~/.config/agentbox/copilot  ── 9p mount, rw ──▶  same path ◀── ~/.copilot (symlink)
~/.config/agentbox/claude   ── 9p mount, rw ──▶  same path ◀── ~/.claude
~/.config/agentbox/opencode ── 9p mount, rw ──▶  same path ◀── ~/.config/opencode
~/.config/agentbox/pi       ── 9p mount, rw ──▶  same path ◀── ~/.pi
~/.config/agentbox/env      ── only KEY=value vars, as env of each run (file NOT mounted)
tmux.conf                   ── copied each run ──▶ ~/.tmux.conf
everything else in ~        ── not visible
```

```
agentbox [--mount] [command...]
  1. offer to clean up orphaned VMs (see below)
  2. clone mode: check the repo
  3. build the base image if it's missing; warn if it's stale
  4. limactl clone agentbox-base agent-<project>-<6 hex>    (~1.4 s)
  5. boot it                                                (~10 s)
  6. clone mode: push your branches in, check out your current branch
  7. run the command (default: a shell) in the project dir
  8. on exit: clone mode brings commits home, then the VM is deleted
```

- `agentbox` passes `--mount-only` to `limactl clone`. This replaces the Lima default of mounting your whole home
  directory read-only. Each mount appears at the same path inside the VM as on the host.
- VM names are `agent-<project>-<6 hex>`, with the project name cut to 20 chars (Lima's socket paths have a length
  limit).
- `limactl shell --preserve-env` forwards the allow-listed environment into the VM.
- Whole config directories are linked, not single files. When a CLI saves a file by writing a temp file and renaming
  it, the rename happens inside the host dir, so nothing breaks the link.

### Clone mode (default)

The project is **not** mounted. The VM gets its own git clone on its disk, at the same path as on the host: fast,
no 9p, SQLite WAL and file watchers work.

- On start, all **local branches** are pushed into the VM over ssh (Lima's `ssh.config`), your current branch is
  checked out, and `user.name`/`user.email` are copied. Tags, stashes, and ignored files stay on the host.
- Each VM gets its own host remote, `agentbox-<id>` (the `<id>` is the 6 hex chars of the VM name). It is removed when
  the VM is deleted.
- The worktree must be clean: no tracked changes and no untracked, non-ignored files. Otherwise `agentbox` prints
  `git status --short` and stops. There is no override flag.
- Other refusals (each is a one-line `agentbox: ...` error):

  | Situation | Error |
  |---|---|
  | not in a git repo | `not a git repo; use --mount` |
  | not at the repo's top level | `not the top level of a git repo` |
  | `.git` is a file (worktree, submodule) | `.git is a file (worktree/submodule); not supported in clone mode` |
  | repo uses alternates | `repos using alternates are not supported in clone mode` |
  | shallow clone | `shallow repos are not supported in clone mode` |
  | no commits yet | `the repo has no commits; commit first or use --mount` |
  | detached HEAD | `detached HEAD; check out a branch first` |

- Host-side git runs with hooks disabled and the `ext::` transport blocked. Fetch only receives objects and refs;
  nothing from the VM is checked out or run on the host. Note that git's tag auto-following can also fetch tags the
  VM created on fetched commits.
- `fetch` and `push` work only on live clone-mode VMs started from the same directory.
- Pushing the branch that is checked out in the VM is refused by git. Push another branch, then check it out or merge
  it in the VM.
- Plain git (`git fetch agentbox-<id>`, `git pull` with an `agentbox-<id>/<branch>` upstream) also works if your
  `~/.ssh/config` has `Include ~/.lima/*/ssh.config`, which defines the `lima-<vm>` hosts in the remote URLs.
  `fetch`/`push` don't need it: they pass Lima's ssh config themselves, and also disable hooks and block `ext::`.

**On exit:**

1. The VM's branches are fetched. If the fetch fails, the VM and its remote are kept (it becomes an orphan).
2. If the VM clone has uncommitted changes (including untracked files), they are listed (first 20) and you are asked
   `Delete <name> anyway? [y/N]`. Anything but `y` keeps the VM and remote; to keep the changes, run
   `agentbox attach`, commit them in the VM, and exit. With no terminal (e.g. the window was closed) the VM is always
   kept. Ignored files in the VM (build output, `node_modules`) are deleted without asking.
3. Fetched branches that no host branch contains are saved as `saved/agentbox/<branch>` (`saved/agentbox-2/<branch>`,
   `saved/agentbox-3/<branch>`, ... if the name is taken), and printed.
4. The VM is deleted with `limactl delete -f`, then the `agentbox-<id>` remote is removed.

### Mount mode (`--mount`)

`agentbox --mount [command...]` mounts `$PWD` read-write into the VM instead of cloning it. There are no repo checks,
no remote, and the VM is deleted on exit without asking. The agent edits your real working tree, so review its
changes with `git diff` or `git status` as usual. Every run prints this warning:

```
agentbox: --mount: project dir is a live 2-way 9p mount.
  - slow file I/O (installs, builds, git on big repos), no SQLite WAL, flaky file watchers
  - the VM can plant things your host or the next VM will run: .git/hooks, .git/config,
    node_modules, .envrc, .vscode/, build scripts. Review before running anything on the host.
  Prefer the default clone mode for untrusted work.
```

### Base image (`agentbox-base`)

All VMs are cloned from a stopped Lima instance named `agentbox-base`.

- `agentbox base` builds or rebuilds it from `agent-vm.yaml` (or your copy). The build goes into
  `agentbox-base-new`. It is provisioned, checked, cleaned up (apt lists and caches, npm and Go caches, journal,
  `fstrim`), stopped, and its disk is repacked and compressed with `qemu-img convert -c`. Only then does it replace
  the old base. If the build fails, the old base is kept.
- The base disk is about 3 GiB. On ext4 `~/.lima` has no copy-on-write, so each VM starts as a full copy of it and
  grows as the VM writes. Running VMs are unaffected by a rebuild.
- **Never start `agentbox-base`** (`limactl start`/`shell`). It is only a clone source; anything that changes its disk
  is copied into every later VM. To change it, edit `agent-vm.yaml` and run `agentbox base`.
- At start, `agentbox` warns (but doesn't rebuild) if `agent-vm.yaml` changed since the base was built, or the base is
  older than 7 days.
- The agent CLIs are installed when the base is built. Run `agentbox base` to update them; `npm update -g` inside a VM
  is lost on exit.
- Lima runs the template's `provision:` scripts on **every boot**, so each clone reruns them. They must be idempotent
  and fast when there is nothing to do: the install step exits early once `/var/lib/agentbox/installed` exists, and
  the config-link step runs every time. The install step writes that marker only when everything in it succeeded;
  `agentbox base` fails if it is missing.
- The `configDir` template parameter carries the host path of `~/.config/agentbox` into the provisioning script.

### Orphans

A VM becomes an **orphan** when its `agentbox` process is gone without deleting it: it was killed (`kill -9`, crash),
or the VM was kept on exit (failed fetch, declined prompt, no terminal).

- Every `agentbox` start lists orphans and asks `Clean up N orphaned VM(s)? [Y/n]`. With no terminal it leaves them.
- Cleanup runs the exit flow in each VM's project dir: clone-mode VMs are started if needed, fetched, and their
  unmerged branches are saved. If the project dir is gone or no longer a git repo, the VM is kept and listed again on
  every start until you delete it by hand. Declined orphans are also listed again.
- To throw a VM away by hand: `limactl delete -f <name>` (and `git remote remove agentbox-<id>` in clone mode).
- The owner check looks for `agentbox` in the command line of the PID recorded in the VM's `agentbox.meta`. If that
  PID is reused by another process whose command line contains `agentbox`, the VM counts as `alive` until that
  process exits.

### Attaching to a VM

`agentbox attach` runs a command (default: a shell) in an existing VM started from the current directory, in any
mode, with the same environment as a normal run. It skips the orphan prompt, the repo checks and the base checks.

- **Owner alive:** you get a second shell in the running VM. Exiting it leaves the VM alone; it is deleted when its
  original `agentbox` exits.
- **Orphan:** `attach` adopts it: starts it if needed and becomes its owner, so on exit the normal exit flow runs.
  This is the way to rescue an orphan's uncommitted work: `agentbox attach`, commit in the VM, exit. The commits are
  saved as `saved/agentbox/<branch>`.

### Docker

Docker runs **rootless inside the VM**, using Lima's `template:docker`. Images and containers are lost with the VM.
While a VM runs, Lima forwards its Docker socket to `~/.lima/<vm name>/sock/docker.sock` on the host.

### Nested VMs (developing agentbox in agentbox)

The base has QEMU, Lima and shellcheck, and the VM user is in the `kvm` group. With nested KVM on the host
(`cat /sys/module/kvm_intel/parameters/nested` → `Y`), an agent can run `agentbox` itself inside its VM. The inner
`agentbox` uses the VM's own `~/.lima` and `~/.config/agentbox`, so it cannot see or delete host VMs or touch host
agent config. `~/.lima/_config/override.yaml` caps inner VMs at 4 CPUs and 6 GiB and gives them the guest home
`/home/<user>.nested` (Lima rejects mounts at its reserved guest home, which would otherwise be this VM's own home).
Inner VMs boot slower, and an inner `agentbox base` downloads and provisions everything again.

### Files

| File | Purpose |
|---|---|
| `agentbox` | The host wrapper script |
| `agent-vm.yaml` | Default Lima template for the base image: `template:docker` (Ubuntu + rootless Docker), toolchains, agent CLIs, config links |
| `tmux.conf` | Default tmux configuration, copied to `~/.tmux.conf` in the VM on each run |
| `IDEAS.md` | Possible future steps (not planned yet) |
