# Design: remote workers in Fabro (prototype)

This is the change on [`rfb/fabro` @ `remote-workers-pull`](https://github.com/rfb/fabro/tree/remote-workers-pull)
that the experiments in this repository run against. It is a prototype for
[discussion #1149](https://github.com/orgs/fabro-sh/discussions/1149). The
names, the API and the configuration are all open to change.

## Starting point

A Fabro server runs each run in a **worker process** it starts itself:
`fabro __run-worker`, through the `WorkerRuntime` trait's local
implementation. The worker already reaches most of what it needs over the
server's HTTP API, with a run-scoped worker token:
- run state and events, through the Petri run store (`HttpRunStore`);
- blobs, artifacts and records;
- controls, over a WebSocket.

The Petri writer lease is already fenced: when the server releases a
worker's lease, that worker's next write fails with `petri_stale_owner`.

What tied the worker to the server's machine:

| Assumption | Where |
|---|---|
| The worker opens the server's SQLite file to read secrets | `load_worker_vault(--storage-dir)` |
| The worker reads the server's settings file for its GitHub integration | `ServerSettingsBuilder::load_default()` |
| The server hands the worker the GitHub App's private key | the worker's environment |
| Liveness is a child process plus a lock file | `LocalWorkerRuntime` |
| Logs come from the child's stderr pipe | `LocalWorkerRuntime` |

The prototype removes the first four for workers on other machines. Logs
stay on the worker's machine.

## Pieces

### 1. Pull worker runtime (server)

`FABRO_WORKER_RUNTIME=pull` swaps `LocalWorkerRuntime` for
`PullWorkerRuntime`. The scheduler, admission, and the handling of a
worker's exit are unchanged.

`WorkerPool` (`lib/apps/fabro-server/src/worker_pool.rs`) is an in-memory
queue of **offers** (run launches no agent has taken yet) and **leases**
(taken launches):

- `start(spec)` queues an offer, and returns a `wait` future that resolves
  when the lease ends.
- `acquire(agent, wait)` long-polls for an offer. It turns the offer into
  a lease held by `agent`, and returns the run id, the mode, the run's
  worker token, and the heartbeat interval (TTL/3).
- `heartbeat(lease)` renews the lease and says whether the server wants
  the worker stopped (cancel, or `force_stop`).
- `finish(lease, code, detail)` ends the lease with the worker's exit.
- A **reaper** ends any lease with no heartbeat for
  `FABRO_WORKER_LEASE_TTL_SECS` (default 30) as an abnormal exit:
  `worker lost: agent X sent no heartbeat for Ns`. The server then does
  what it does for any crashed worker: it fails the run and releases its
  Petri lease. A worker that comes back has its writes refused.

### 2. Worker agent (CLI)

`fabro worker-agent --server URL --dir DIR [--name N] [--capacity C]` is a
hidden command, authenticated as an operator. It loops through these steps:
1. Take up to `C` runs with `acquire` (a 20 s long poll).
2. For each one, start `fabro __run-worker` in its own process group,
   **without `--storage-dir`**. It passes the worker token, and logs to
   `DIR/runs/RUN/worker.log`.
3. Heartbeat every interval:
   - on `stop`, send the worker SIGTERM;
   - on **404** (the lease is gone), SIGKILL it, because its writes are
     already refused and its tokens revoked.
4. Report the worker's exit with `finish`.

A worker with no storage directory gets what it used to read from disk
over the API instead: secrets and the server's GitHub settings
(`GET /runs/{id}/worker-secrets`).

### 3. GitHub tokens minted by the server

Locally, a worker gets the App's private key, and mints its own
installation tokens. Those are already narrow: one repository, `contents:
read` for clones and `contents: write` for pushes, and they're re-minted
near expiry. A remote builder must not hold the key, because whoever has
it can mint tokens for every repository the App can reach, at any time.

- **`GitHubCredentials::Broker`:** a fourth kind of credentials (next to
  App, PAT and installation token). Every place Fabro mints an App token
  calls the broker instead: workspace clones, run branch pushes, the
  `GITHUB_TOKEN` stages receive, pull requests, and the tracker. Callers
  are unchanged; `InstallationTokenSource` keeps its caching, refresh
  near expiry, and single-flight minting.
- **`POST /runs/{id}/github-token`** (worker token): the remote worker's
  broker calls this. The server mints a token only if all of these hold:
  - the run's **pool lease is live**;
  - the owner and repositories are the run's **target** plus its declared
    `additional_repositories`;
  - each permission is at most `contents: write`, `pull_requests: write`,
    or what the run declares in `[run.integrations.github.permissions]`.
- **Revocation:** the server records every token it mints against the
  lease, and **revokes them all** (`DELETE /installation/token`) when the
  lease ends, whether normally, by force stop, or by expiry.
- **No key handout:** `worker-secrets` no longer returns
  `GITHUB_APP_PRIVATE_KEY`.

The result: a builder holds only tokens for its own run, and only while it
heartbeats. Every token is logged on the server with its run, lease,
repositories and permissions.

## API added

| Route | Auth | Purpose |
|---|---|---|
| `POST /api/v1/worker-pool/acquire` `{agent, wait_secs}` | operator | Long-poll for a run: `{assignment: {lease_id, run_id, mode, worker_token, heartbeat_interval_secs} \| null}` |
| `POST /api/v1/worker-pool/leases/{id}/heartbeat` | operator | `{stop}`, or 404 when the lease is gone |
| `POST /api/v1/worker-pool/leases/{id}/exit` `{code, detail}` | operator | End the lease with the worker's exit |
| `GET /api/v1/runs/{id}/worker-secrets` | worker | `{entries, github: {strategy, app_id, slug}}`, without the App key |
| `POST /api/v1/runs/{id}/github-token` `{owner, repositories, permissions}` | worker | `{token, expires_at}`; 403 out of scope, 409 lease ended |

The pool routes answer 409 unless the server runs in pull mode. All five
are in `docs/public/api-reference/fabro-api.yaml`.

## Failure semantics, as tested

| Event | What happens |
|---|---|
| Builder powered off | No heartbeats, so the lease expires after the TTL. The run fails as `worker lost`, its Petri lease is released, and its GitHub tokens are revoked. |
| Builder frozen, then back | Same as above while it's frozen. When it resumes: the worker's next Petri write gets `petri_stale_owner`, its GitHub tokens are dead (401), new ones are refused (409), and the agent's heartbeat gets 404, so it kills the worker. |
| Agent killed, worker left running | Same as above: the orphaned worker is fenced, and exits on its first write. |
| Server cancels a run | The next heartbeat answers `stop`, so the worker gets SIGTERM and exits cleanly. |
| Server restarts | The pool is lost (not handled yet). |

## Files changed in the fork

```
lib/apps/fabro-server/src/worker_pool.rs                  pool, leases, reaper, revocation, PullWorkerRuntime
lib/apps/fabro-server/src/server/handler/worker_pool.rs   the five routes; token scope policy (+ tests)
lib/apps/fabro-server/src/server.rs, worker_runtime.rs    choose the runtime; WorkerRef::Pull
lib/apps/fabro-cli/src/commands/worker_agent.rs           fabro worker-agent
lib/apps/fabro-cli/src/commands/run/{runner,petri_worker,publish}.rs
                                                          worker without storage: secrets, settings, broker
lib/components/fabro-github/src/{lib,token_source}.rs     Broker credentials, token revocation
lib/components/fabro-tracker/src/github.rs                broker path for tracker tokens
lib/foundation/fabro-client/src/client.rs                 client calls for the new routes
docs/public/api-reference/fabro-api.yaml                  the new routes
```

## Open questions

- **Persistence:** should the pool live in the server's database, so it
  survives restarts?
- **Placement:** should runs carry requirements (labels, capacity,
  architecture) that agents match on?
- **Recovery:** should a lost run resume from its last pushed checkpoint
  instead of failing?
- **Other secrets:** model keys could also be brokered or proxied, so
  that builders hold nothing long-lived.
- **Configuration and logs:** pull mode should be a setting rather than
  an environment variable, and worker logs should be shipped to the
  server.
