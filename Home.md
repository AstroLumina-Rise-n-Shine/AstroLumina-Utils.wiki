# AstroLumina-Utils — Wiki

Operational helper repository for the AstroLumina workspace: small,
interactive operator scripts that act across the sibling repositories in a
local workspace clone.

[← Back to the organization](https://github.com/AstroLumina-Rise-n-Shine)

## Status

> ⚠️ **The scripts are being moved into this repository by a separate
> pull request** (from the workspace-level `bringup.sh` and
> `clean_branches.sh`). Until that PR merges, the workspace root holds the
> scripts and this repository is essentially empty. The pages below
> describe the *target* state including workspace-root detection and
> `.github` inclusion; re-verify after the merge.

## What lives here

| Page | Script | Purpose |
| --- | --- | --- |
| [Scripts](Scripts) | `bringup.sh` | One-environment-at-a-time interactive bring-up: Terraform VMs → Ansible RKE2 → ArgoCD → (staging/production) monitoring |
| [Scripts](Scripts) | `clean_branches.sh` | Walk every git repo in the workspace, sync `main`, and offer to delete merged-away (`[gone]`) local branches |

Both scripts are **deliberately interactive**: they refuse to run when
stdin is not a TTY, because a non-interactive run has nobody able to
answer the confirmation prompts — and with the defaults, a stray Enter
would delete branches or apply cluster changes.

## Side-by-side layout

The scripts assume sibling repositories checked out directly under the
workspace root:

```
/workspace-root/
  AstroLumina-Utils/          <- this repo (holds the scripts after the PR)
  AstroLumina-Terraform/      <- bringup.sh uses this
  AstroLumina-Ansible/        <- bringup.sh uses this
  AstroLumina-ArgoCD/         <- bringup.sh uses this
  AstroLumina-Monitoring/     <- bringup.sh uses this
  ... every other repo, plus the hidden .github/ repo
```

`clean_branches.sh` walks **all** of them (including the hidden
`.github`); `bringup.sh` works with the four source repos listed above.

## Rule of engagement

- Run them manually, from a real terminal, watching each step.
- Never schedule them, pipe them, or hold/paste the Enter key — every
  Enter confirms another step.
- Nothing here merges PRs, pushes, or touches Terraform state.

See [Scripts](Scripts) for details, flows and safety notes.
