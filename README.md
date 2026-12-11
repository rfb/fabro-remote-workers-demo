# Fabro remote workers: a local-VM experiment

[Fabro](https://github.com/fabro-sh/fabro) runs every workflow run's worker
on the same machine as its server. We wanted a different shape of software
factory:
- **a small coordinator** (for example in the cloud) that owns the runs;
- **builders anywhere else** (Spot VMs, developer machines) that do the work,
  join and leave at will, and can vanish without warning.

This repository tests that end to end on local VMs, against a prototype of
remote workers in our Fabro fork:

- **Fabro fork:** [`rfb/fabro` @ `remote-workers-pull`](https://github.com/rfb/fabro/tree/remote-workers-pull)
  ([diff against upstream](https://github.com/fabro-sh/fabro/compare/main...rfb:fabro:remote-workers-pull))
- **Upstream discussion:** [fabro-sh/fabro discussion #1149](https://github.com/orgs/fabro-sh/discussions/1149)
- **How the prototype works:** [docs/design.md](docs/design.md)

It is a prototype for discussion, not a production feature.

## What we wanted to know

1. **Can builders share nothing with the coordinator but its API and Git?**
   That means no shared disk, no server storage, and no server settings
   file.
2. **What happens when a builder disappears, or comes back after the
   coordinator gave up on it?** Each run must be built once, with no
   duplicates, and a builder that returns must not be able to write.
3. **Can builders clone and push to GitHub without holding the GitHub
   App's private key?** Whoever holds that key can mint a token for every
   repository the App is installed on, at any time.

## Outcome

All three hold in the prototype. We ran these tests on 2026-12-11. The
setup was one coordinator VM and three builder VMs, plus a Git host VM; the
builders were Debian 13 under libvirt, with Docker on the builders.

| Test | Result |
|---|---|
| 10 tasks, 3 builder VMs, Git folder target | 10/10 built, 0 duplicates |
| 10 tasks against a private GitHub repo, GitHub App credentials | 10/10 built, 0 duplicates. Each run cloned the repo into a container on its builder; Fabro pushed the result on the run's branch. The coordinator minted 2 tokens per run (`contents: read` and `contents: write`, one repo) and revoked every one when its run ended. |
| A builder VM powered off mid-build (`virsh destroy`, like a Spot reclaim) | The coordinator declared the worker lost 12-15 s after its last heartbeat (the lease TTL). The other builders carried on, and a retry built the task elsewhere. |
| A builder frozen past its lease, then resumed (a zombie) | On resuming, its agent found its lease gone and killed the worker. Its first write had already been refused (`lease moved to another owner; this handle is stale`). Nothing reached Git. |
| A compromised builder, holding its worker's credentials | See below |
| Cancel a run through the API | Reached the remote worker, which stopped cleanly |

The compromised-builder test is `sim/c2-gh-attack`. It plays an attacker on
a builder VM who steals its worker's token from the worker process:

| As the attacker | Result |
|---|---|
| Ask the coordinator for a token for the run's repo, lease live | 200; the token works on GitHub |
| Ask for a token for another repo of the same owner | 403: `The run may not reach OWNER/not-this-run.` |
| Ask for `administration: write` or `workflows: write` | 403 |
| After the lease expired: use the stolen GitHub token | **401**: revoked |
| After the lease expired: ask for a new token | 409: `The run's worker lease has ended` |

A builder only ever holds tokens for its run's repository, with its run's
permissions, for as long as its lease is live (at most 1 hour). It loses
them as soon as it stops heartbeating.

Fabro itself needed three changes for this:
- a **pull worker runtime** and worker agent;
- **worker secrets and settings over the API**;
- a **GitHub token broker** on the server.

See [docs/design.md](docs/design.md).

## How it works

```
 your machine ── sim/* scripts (SSH out; no ports opened on the host)
  │  └─ fabro CLI: submits runs to the coordinator
  │
  ├─ fsim-origin   Git host for folder targets; serves the Fabro binary
  │
  ├─ fsim-coord    Fabro server, FABRO_WORKER_RUNTIME=pull
  │                - starts no workers: queues each run's launch
  │                - the only holder of server storage, secrets, the App key
  │                - mints GitHub tokens for workers, scoped to their run
  │
  ├─ fsim-a1 ┐     worker agents: `fabro worker-agent --server COORD`
  ├─ fsim-a2 │     - long-poll the coordinator for runs
  └─ fsim-a3 ┘     - run `fabro __run-worker` locally (Docker for GitHub runs)
                   - heartbeat a lease; report the worker's exit
                         │
                         └──► GitHub: clone and push with tokens from fsim-coord
```

**A run's life:**
1. You submit a run to the coordinator.
2. Its scheduler hands the launch to the worker pool.
3. An agent takes it, getting the run id and a worker token scoped to that
   run. The run is now leased to that agent.
4. The agent starts the worker. The worker does everything over the API:
   - run state and events, through Fabro's Petri store (already fenced:
     writes from a released owner are refused);
   - blobs, artifacts and controls;
   - secrets and GitHub tokens, which are new.
5. The agent heartbeats every TTL/3, and reports the exit when the worker
   ends. If the heartbeats stop for a whole TTL, the run fails as
   `worker lost`, and the server revokes the lease's GitHub tokens.

**The workflow is a stand-in for real work.** The ten tasks in `tasks/`
are independent pieces a planner might produce. Each has a `Work-seconds`,
and building one means sleeping that long and writing `results/NN.txt`.
Every stage is a script, so no model credentials are needed.

## Run it yourself

### Prerequisites

- **Linux host with libvirt and KVM:**
  - `virsh`, `virt-install` and `xorriso`;
  - your user in the `libvirt` group;
  - the `default` NAT network.

  The scripts use `qemu:///system` and never need sudo: libvirt creates a
  storage pool you own under `/var/lib/libvirt/images/fabro-sim`.
- **Resources:** about 8 GB of free RAM and 15 GB of disk for five VMs
  (1.5 GB each). The first run downloads the Debian 13 cloud image.
- **Rust** (stable, via [rustup](https://rustup.rs)), to build the fork.
- **For the GitHub tests:**
  - the [GitHub CLI](https://cli.github.com) (`gh`), logged in;
  - a GitHub App you control, with **Contents: read and write**. Pull
    requests also need **Pull requests: write**, but the test doesn't
    open any.

### 1. Build the fork

Check the fork out next to this repository; the scripts look for
`../fabro`. Then build it:

```sh
git clone -b remote-workers-pull https://github.com/rfb/fabro.git
git clone https://github.com/rfb/fabro-remote-workers-demo.git
(cd fabro && cargo build -p fabro-cli --bin fabro)
cd fabro-remote-workers-demo
```

Elsewhere, set `FABRO_SRC=/path/to/fabro` or
`C2_FABRO_BIN=/path/to/fabro-binary`. The build takes a while; the VMs
need only the one binary, and `sim/c2-up` strips it before copying.

### 2. Bring up the coordinator and three builders

```sh
sim/c2-up 3      # origin, coordinator, 3 agent VMs: about 4 minutes
```

Builders that join later get the same treatment: `sim/c2-up 5` adds
`fsim-a4` and `fsim-a5`. The lease TTL is 15 s; set `LEASE_TTL` before the
first `sim/c2-up` to change it.

### 3. Build with a folder target (no GitHub needed)

```sh
sim/c2-submit    # 10 runs, one per task, submitted on the coordinator
sim/c2-status    # runs, results on the Git host, duplicates, agent states
```

Each machine has its own clone at `/home/sim/factory`. That path is the run
target, and results are published to `fsim-origin`.

### 4. Build against GitHub, with App tokens minted by the coordinator

Create the target repository: the tasks and workflows, private by default.

```sh
sim/c2-gh-seed YOUR-NAME/fabro-remote-workers-target
export C2_GH_REPO=YOUR-NAME/fabro-remote-workers-target
```

Next, install your GitHub App on that repository. In GitHub, go to
**Settings → Developer settings → GitHub Apps → your App → Install App**
(for an App already installed: **Settings → Applications → Configure**).

Give the coordinator the App. The key goes into the coordinator's secrets,
and nowhere else.

```sh
sim/c2-github app APP_ID APP_SLUG path/to/app-private-key.pem
```

Then build:

```sh
sim/c2-gh-submit # 10 runs against $C2_GH_REPO@main, from your machine
sim/c2-gh-status # status, the result on each run branch, duplicates,
                 # and every GitHub token minted, refused and revoked
```

`sim/c2-gh-submit` runs on your machine, as a developer would submit work.
The Fabro CLI resolves the branch with your local Git credentials. The
workers clone and push with the coordinator's tokens. Each run's result
lands on its branch, `fabro/run/<RUN_ID>`.

**No App?** `sim/c2-github token < token-file` uses a personal access
token instead. That works, but every worker receives the token itself,
which is the problem the App path solves.

### 5. Break things

| Scenario | How |
|---|---|
| A lost builder (Spot reclaim) | Mid-run: `virsh -c qemu:///system destroy fsim-a1`. The run fails as `worker lost` after the TTL. Bring the VM back with `virsh -c qemu:///system start fsim-a1`, and build the task again with `sim/c2-retry RUN_ID`. |
| A zombie builder | `virsh -c qemu:///system suspend fsim-a2`, wait longer than the TTL, then `resume`. The agent's next heartbeat gets 404, and it kills its worker. |
| A compromised builder | `sim/c2-gh-attack [NN]`: the attack table above, on whichever agent takes task NN. Needs the App setup. |
| Watch an agent | `sim/ssh fsim-a1`, then `journalctl -fu fabro-agent`; worker logs are in `~/agents/fsim-a1/runs/RUN_ID/worker.log`. |
| Watch the coordinator | `sim/ssh fsim-coord`, then `journalctl -fu fabro-server` |

### 6. Clean up

```sh
sim/c2-github clear   # remove GitHub credentials from the coordinator
sim/down              # delete the VMs (keeps the Debian image; --all removes it)
```

Then uninstall the App from the target repository, or delete the repository.

### Single host, no VMs

`c2/` runs the same pull model as processes on one machine: one server and
N agents with separate homes. It's quicker for working on the Fabro side,
but it proves nothing about separate machines.

```sh
c2/up 3 && c2/submit && c2/status && c2/down
```

## What this does not cover yet

- **Recovering a lost run:** it fails, and `fabro retry` starts it from
  scratch. The lost run's last checkpoint is already on its branch on
  GitHub, so a resume is possible but not built.
- **Server restarts:** the worker pool is in memory, so a restart forgets
  queued and leased runs.
- **Other secrets:** remote workers still receive every other secret the
  server holds, such as model API keys. The GitHub broker pattern could
  cover those too.
- **Writes outside run state:** only run state is fenced. Platform records
  and artifacts accept writes from any holder of the run's worker token
  while it's valid.
- **Pushes to protected branches:** GitHub tokens can't be limited to
  branches. A live builder's `contents: write` token could push to `main`,
  so protect it with a ruleset.
- **Configuration:** set by environment variables
  (`FABRO_WORKER_RUNTIME=pull`, `FABRO_WORKER_LEASE_TTL_SECS`), not
  settings.
- **Real agent stages:** builders would need model credentials.
- **Autoscaling:** builders are started by hand.

## Experiment 1: federated Fabro servers coordinating through Git

Before changing Fabro, we tried an approach that uses stock Fabro:
- every builder runs **its own** Fabro server;
- builders coordinate only through Git: a builder claims a task by
  creating a branch `claims/task-NN` atomically, renews only its own
  claims, and takes over an expired claim with `--force-with-lease`.

The scripts are `sim/up`, `sim/start`, `sim/status` and `sim/preempt`. The
workflow is `.fabro/workflows/build-task`, with its claim script in
`.fabro/workflows/shared/claim`.

Result on 2026-12-10, with Fabro 0.423: 4 builders built 10 tasks, 10/10
with 0 duplicates. One builder was preempted mid-task, and another took
over its task after the claim expired (3 minutes). It works, but each
builder is a whole Fabro server with its own credentials, and nothing
central sees the runs. That's why we moved to the pull model above.

To rerun it:

```sh
sim/up 4 && sim/start
sim/preempt fsim-b2
sim/status
```

`FABRO_BIN` selects the binary; by default it's the fork's. These scripts
haven't been rerun with the fork.

## Repository layout

```
tasks/                  ten independent tasks (Status, Work-seconds)
.fabro/workflows/
  build-gh/             one task, GitHub target, Docker sandbox (pull model)
  build-one/            one task, folder target, publishes to the Git host
  build-task/, shared/  experiment 1: claim, build, release
sim/
  config                settings and helpers shared by every script
  c2-up, c2-submit, c2-status            pull model on VMs, folder target
  c2-gh-seed, c2-github, c2-gh-submit,   ... against GitHub
  c2-gh-status, c2-gh-attack, c2-retry
  up, start, stop, status, preempt, revive, tune, logs, seed, builder-loop
                        experiment 1
  ssh, down             shared
c2/                     pull model as processes on one host
docs/design.md          the Fabro changes: runtime, API, fencing, tokens
```

## Notes and gotchas

- **Boot loop:** Debian's cloud image boot-loops under libvirt without a
  video device. `sim/up` adds `--video virtio`.
- **Version:** Fabro 0.442's `stdin_source="graph.goal"` delivers an empty
  string, so the workflows pass `{{ goal }}` in the script line instead.
- **Folder targets:** Fabro checks a folder target's path on the server
  that admits the run. That's why every VM has its clone at the same path.
- **GitHub targets:** these need a provider that clones (here `docker`, as
  the `docker-scm` environment `sim/c2-up` creates), not `local`.
