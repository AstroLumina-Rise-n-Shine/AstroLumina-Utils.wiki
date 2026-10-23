# Scripts

Operational scripts in AstroLumina-Utils.

[← Wiki Home](Home)

> ⚠️ **Pending PR:** `bringup.sh` and `clean_branches.sh` are being moved
> from the workspace root into this repository by a separate pull request.
> This page documents the moved/target behavior (workspace-root detection,
> `.github` inclusion, `--dry-run`, `fetch.prune=true`); verify against the
> merged code after the PR lands.

---

## bringup.sh — interactive bring-up, one environment at a time

### What it does

Brings up **one** AstroLumina environment (`development` | `staging` |
`production`):

- **Phase 0 — Preflight:** checks the four source repos (branch +
  uncommitted changes, read-only) and reads `K8S_CP_CONN` for the chosen
  environment from Doppler.
- **Phase 1 — Terraform:** builds the 3 VMs via
  `AstroLumina-Terraform/tf.sh` (apply, waits for SSH on every node,
  tailnet DNS sync).
- **Phase 2 — Ansible:** provisions RKE2 with
  `playbooks/full_rke2_config.yml`.
- **Phase 3 — ArgoCD:** kubectl bootstrap (namespace + cluster RBAC),
  Helm install of ArgoCD, admin password from Doppler, Traefik
  IngressRoute, Doppler operator + token secret, GHCR pull secret,
  ApplicationSets — **no sync happens here**.
- **Phase 4 — Monitoring (staging/production only; skipped on
  development):** local-path-provisioner, kube-prometheus-stack, Traefik
  basicAuth + routes, ServiceMonitors, standalone prometheus-adapter,
  Grafana dashboards; production only: the traefik-dashboard basicAuth
  Secret.
- **Phase 5 — You:** open the ArgoCD UI and sync *this* environment's
  applications manually. The script never presses SYNC for you.

### Workspace-root detection (after the move PR)

The script must know where the sibling repos live regardless of whether
you call it from the workspace root or from inside `AstroLumina-Utils`:

```mermaid
flowchart LR
    A["bringup.sh called<br/>(as /workspace/bringup.sh or<br/>/workspace/AstroLumina-Utils/bringup.sh)"] --> B{"Script dir name ==<br/>AstroLumina-Utils?"}
    B -- "yes" --> C["WORKSPACE_ROOT =<br/>parent of the script dir"]
    B -- "no" --> D["WORKSPACE_ROOT =<br/>the script dir itself"]
    C --> E["Repo dirs:<br/>WORKSPACE_ROOT/AstroLumina-{Terraform,Ansible,ArgoCD,Monitoring}"]
    D --> E
```

- `WORKSPACE_ROOT` defaults to the **parent** of the script directory
  when the script lives in `AstroLumina-Utils`, otherwise to the script
  directory itself.
- If any of the four source repo directories is missing, the script exits
  with an error before doing anything.

### Interactive design

- Usage: `./bringup.sh [development|staging|production]` — with no
  argument it asks (`development` is the default).
- **One environment at a time**: the chosen environment also selects the
  Doppler config (`dev` / `stg` / `prd`), the cluster connection, and the
  secrets created in that environment's namespaces.
- **Every command is printed first and runs only after you press Enter**
  (the `gate`/`step` helpers). Nothing executes without your consent; the
  trap ties any failure to the offending step and command.
- **Do not run unattended**: needs a TTY (exits when stdin is not a
  terminal); press Enter exactly once per step — do not hold or paste
  Enter, buffered keystrokes would silently confirm the following steps.
- Secrets are read from Doppler into variables and never echoed; values
  are pre-escaped before reaching the remote shell.

### Safety notes

- The source repos must be on up-to-date `main` (the script warns, not
  enforces, when a working tree is dirty/off-main).
- Monitoring (Phase 4) intentionally finishes before the first ArgoCD
  sync: the API HPAs scale on `api_requests_per_minute`, which only
  exists once prometheus-adapter is running — syncing earlier would leave
  HPAs at `ScalingActive=False` (harmless but a dirty first snapshot).
- Development deliberately runs ArgoCD alone (no monitoring stack).
- Re-run safe by design: the documented deviations (streamed `kubectl
  apply -f -`, `helm upgrade --install`, idempotent repo adds) all exist
  so a failed step can be re-run with the same command.

---

## clean_branches.sh — workspace branch cleanup

### What it does

Walks every git repository in the workspace, switches it to its default
branch, fetches with prune, fast-forwards, and offers to delete local
branches whose upstream is gone (`[gone]` tracking state — typically
branches removed after PR merges).

### Workspace-root selection and hidden repos

After the move PR the scan covers **every** repo — including the hidden
`.github` repository:

```mermaid
flowchart TD
    A["clean_branches.sh [--dry-run]"] --> B{"stdin is a TTY?"}
    B -- "no" --> X["exit 1 — refuse to run<br/>(unreadable stdin would<br/>silently hit the Yes default)"]
    B -- "yes" --> C{"Script dir ==<br/>AstroLumina-Utils?"}
    C -- "yes" --> D["WORKSPACE_ROOT =<br/>parent of script dir"]
    C -- "no" --> E["WORKSPACE_ROOT =<br/>script dir itself"]
    D --> F["Repos: WORKSPACE_ROOT/*/ plus<br/>WORKSPACE_ROOT/.[!.]*/ (includes .github)"]
    E --> F
    F --> G["Skip dirs without .git"]
    G --> H["For each repo: sync main,<br/>prune-fetched, offer deletion.<br/>--dry-run: print the action,<br/>change nothing"]
```

`git -C "<dir>" config fetch.prune true` is set before fetching so
pruning is guaranteed per repo, not left to local config luck.

### Per-repo flow

```mermaid
flowchart TD
    R[Next repo] --> R1{"git checkout main<br/>(or master) succeeds?"}
    R1 -- "no" --> S1["'cannot switch to main/master,<br/>skipping repo' — never touch a<br/>working tree we cannot safely leave"]
    R1 -- "yes" --> R2["git config fetch.prune true<br/>+ git fetch --prune"]
    R2 --> S2["'fetch failed, skipping repo'"]
    R2 --> R3{"git pull --ff-only succeeds?"}
    R3 -- "no" --> R4["Continue — not fatal:<br/>cleanup still works off fetched refs"]
    R3 -- "yes" --> R5["for-each-ref: local branches<br/>whose upstream is '[gone]'"]
    R4 --> R5
    R5 --> R6{"Any gone branches?"}
    R6 -- "none" --> R7["'no stale branches' — next repo"]
    R6 -- "yes" --> R8["For each branch (never the<br/>checked-out one, never main/master):<br/>'Delete local branch X? [Y/n]'"]
    R8 --> R9{"Answer enters the default:<br/>YES — Enter deletes."}
    R9 -- "yes" --> R10["git branch -D X"]
    R9 -- "n typed" --> R11["keep the branch"]
    R10 --> R12[Next repo]
    R11 --> R12
    R7 --> R12
```

### Key behaviors

- **Default branch sync first:** `checkout main` → `fetch --prune` →
  `pull --ff-only`. A checkout failure (dirty tree, no `main`/`master`)
  skips the repo; a failed fast-forward does not block the stale-branch
  scan.
- **`--dry-run`** (added by the pending PR): lists every would-be action
  — per-repo path, branch, fetch config, pull from/to, gone branches and
  the branch deletions — **without changing anything**, so you can verify
  before the interactive run.
- **`.github` inclusion:** the hidden organization repo is scanned like
  every other sibling (`.[!.]*` glob), so stale branches there get the
  same cleanup.
- **`fetch.prune=true`** is configured on every repo before the fetch,
  making pruning deterministic.
- **TTY guard + confirmation prompt stay in place:** the script refuses
  to run without a terminal, and each deletion is confirmed (default
  answer **Yes** — a plain Enter deletes; type `n` to keep).

### Safety notes

- Protected branches (`main`, `master`) and the currently checked-out
  branch are never offered for deletion.
- Graceful failure per repo by design: a fetch failure or non-ff pull
  never aborts the whole workspace pass.
- Run it inside a real terminal only; never pipe/script it.

---

## Validation (in the pending PR)

- `bash -n` on both scripts
- `shellcheck` where available
- `clean_branches.sh --dry-run` exercised under a PTY
