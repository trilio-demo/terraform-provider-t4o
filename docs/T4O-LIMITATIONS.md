# T4O / WLM — Limitations & Behaviors surfaced by the Terraform provider

Findings from end-to-end testing of the `terraform-provider-t4o` against a **live, licensed
Trilio for OpenStack 6.2** cloud (Kolla Ansible, WLM `6.2.0.3`). Testing was run by the
autonomous E2E harness in [`../test/e2e`](../test/e2e) (fresh clone → admin stack → tenant
stack → update / inline-schedule / import → teardown), across several iterations.

Each item is labelled by **where the limitation actually lives**:
- **[PROVIDER]** — a provider defect (all listed here are already **fixed**).
- **[WLM]** — a T4O/WLM API behavior or business rule (not a provider bug).
- **[DEPLOY]** — a deployment/overlay (Kolla) issue.
- **[OPEN]** — a known provider gap still to fix.

---

## 1. Scope & method

- **Provider validated (control plane):** `t4o_backup_target` (NFS **and** S3), `t4o_workload_policy`
  (advanced scheduler), `t4o_workload` (single + multi-instance, policy-driven); admin/tenant
  multi-tenant split; create, idempotency (`plan` = no changes), in-place update, `terraform import`
  (target + policy), destroy. All green; bugs found along the way are fixed (§2, PRs #1–#5).
- **Environments tested:**
  - Kolla Ansible **2024.1 / Caracal** (Ubuntu 22.04) — initial bring-up.
  - Kolla Ansible **2025.2 / Flamingo** (Ubuntu 24.04), WLM `6.2.0-stable-1-2025.2` — the
    **Trilio-supported** Kolla target; the lab was rebuilt to this and the full control-plane
    re-validated (runs `test/e2e/results/20260623-*`). This is the current reference environment.
  - Single-node AIO, NFS backup target + MinIO (S3), Barbican enabled, valid ENTERPRISE license.
- **Method:** autonomous E2E harness in [`../test/e2e`](../test/e2e) — fresh clone → admin → tenant
  → update/import/etc → teardown, across several iterations, self-healing real provider bugs.
- **Not yet tested / out of scope:** see §5.

---

## 2. [PROVIDER] Defects found & fixed

All surfaced only against the **live** API (not visible in unit tests / `validate`), and all
are on the same theme: **WLM's response shape doesn't match the request, so the read/round-trip
corrupted Terraform state.** Fixed across PRs #1–#3 (merged to `main`).

| # | Defect | Fix |
|---|--------|-----|
| 1 | Policy POST `500 "argument of type 'NoneType' is not iterable"` — provider sent legacy `jobschedule` payload, not the 6.2 advanced-scheduler `field_values` (8 keys) | Build correct `field_values`; `display_name`/`display_description`; `"policy"` response wrapper |
| 2 | Policy response `metadata` came back as `[]` not `{}` → decode failure | Decode `metadata` loosely |
| 3 | Workload `policy_id` ignored — WLM reads it from `metadata["policy_id"]`, not a top-level field | Mirror `policy_id` into request `metadata` |
| 4 | Create rejected WLM's async **`202 Accepted`** | Accept `202` on create |
| 5 | "Inconsistent result after apply" — `backup_target_id`/`instance_ids` clobbered with empty API data | Preserve config values; resolve instance id from `id` **or** `instance-id` |
| 6 | Perpetual diff on policy-driven workloads — policy schedule written into `jobschedule` state | Only refresh `jobschedule` when an inline schedule is configured |
| 7 | `instance_ids` **ordering** — WLM doesn't preserve instance order → inconsistent result / perpetual diff | Reorder API set to the configured order, append new ids |
| 8 | `UpdateWorkload` rejected `202` (empty body) | Accept `200/201/202`; re-read on empty body |

**Takeaway:** the provider is now validated for create / idempotency / update / destroy of
target + policy + workload (single and multi-VM). The remaining items below are **not** provider
bugs.

---

## 3. [WLM] T4O behaviors & limitations (relevant to "backup-as-code")

### 3.1 A policy in use cannot be updated
Updating a `t4o_workload_policy` that is **assigned to a workload** returns
`500 "Can not delete/update policy … It's assigned to workloads."` The provider produces the
correct **in-place** plan and request; WLM refuses it.
**Implication:** changing a backup schedule "as code" on a live policy isn't possible —
you must detach workloads first, edit the policy, then re-attach. A noticeable friction for
fleet-wide schedule changes.

### 3.2 Workload create may **mandate** a policy (inline schedule rejected)
On the tested deployment, creating a workload with an **inline `jobschedule`** (no `policy_id`)
returned `500 "Please provide policy id from available policies: […]"`. The provider sent the
inline schedule correctly; WLM enforces that every workload reference a policy.
**Implication:** the `jobschedule`-on-workload path may be unusable depending on WLM config.
**TODO: confirm** whether this is per-deployment configurable or universal in 6.2.

### 3.3 Keystone **trust** prerequisite for workload create
Workload create makes a Keystone trust and validates the auth user holds **every** role in
WLM's `trustee_role` config (stock default `_member_, creator`). Missing a role →
`500 "Invalid roles ['creator']"`. `creator` exists only where **Barbican** is deployed;
secure-RBAC clouds use `member` not `_member_`.
**Implication:** each backup user must be pre-granted the trustee roles; the role set must match
the cloud. The admin stack handles this via `modules/t4o-tenant-grants`.

### 3.4 Custom RBAC: plain `member` is denied
T4O's custom policy (`workload:workload_create → rule:backup_admin`) **denies plain `member`
users**; workloads need the `backup_admin` role (`restore_only` for read+restore). Backup target
and policy **creation are admin-only**.
**Note:** the tested lab runs the **default permissive** policy, so this was not exercised here —
a hardened multi-tenant cloud needs the custom `policy.yaml` deployed (still **to test**).
**Also:** the shipped custom `policy.yaml` has **no rules for `backup_target`/`workload_policy`
actions** → they fall to `default: "!"` (denied for all). Gap in the TVO policy draft.

### 3.5 API is asynchronous — `202 Accepted`
Create / update / delete of workloads return **`202`** (often with an empty body); WLM applies
them asynchronously (`status: creating`). Clients must treat `202` as success and re-read.

### 3.6 WLM catalog endpoint is **templated**
The Keystone catalog stores the WLM URL as `…:8781/v1/$(tenant_id)s` — the literal placeholder is
**not** substituted. Clients must substitute the project id (the provider discovers + substitutes;
raw `curl` against the catalog URL returns `400`).

### 3.7 Default backup target cannot be deleted
`DELETE` of the `is_default=true` backup target returns `500 "Default Backup target cannot be
deleted"`. Never target it for deletion.

### 3.8 Orphaned resources in deleted projects are hard to remove
A workload created server-side whose project is later deleted becomes an orphan that the normal
(project-scoped) API can't reach (`all_workloads` admin list returned 0), and the policy it
references can't be deleted (`409 "assigned to workloads"`). Cleanup needs an admin/DB-level
delete (`workloadmgr workload-delete --database_only` inside the WLM container).
**Mitigation:** the harness teardown now deletes workloads **before** destroying their projects.

### 3.9 `terraform import` is partial
Import of `t4o_backup_target` / `t4o_workload_policy` **succeeds** (no crash), but a subsequent
`plan` shows a diff: WLM does not echo `jobschedule`/`field_values`/`backup_target_id` the way it
accepts them, so imported state can't round-trip those fields. Documented gap, not a crash.

### 3.10 `instance_ids` ordering is not preserved
WLM returns workload instances in a different order than submitted. The provider now reorders to
the configured order (fix #7), but consumers reading WLM directly should not assume order.

### 3.11 S3 targets require a Barbican `secret_ref` (and `type = s3`)
The live WLM 6.2 API accepts only `type` ∈ {`nfs`, `s3`} (the `amazon_s3` / `other_s3_compatible`
labels are Horizon/migration aliases, **not** API values). An S3 target additionally requires
`s3_bucket` **and** a `secret_ref` — a Barbican secret href whose JSON payload carries the
credentials (`VAULT_S3_ACCESS_KEY_ID`, `VAULT_S3_SECRET_ACCESS_KEY`, `VAULT_S3_BUCKET`,
`VAULT_STORAGE_S3_EXPORT`, optional `VAULT_S3_ENDPOINT_URL`/`VAULT_S3_REGION_NAME`/`VAULT_S3_SSL`).
WLM validates the secret URL is reachable at create time.
**Provider status:** SUPPORTED. The provider exposes `secret_ref` and passes `type` through; the
admin example creates the Barbican secret via `openstack_keymanager_secret_v1`. Validated
end-to-end against MinIO (PR #5) — two round-trip bugs were found and fixed in the process:
`btToModel` clobbered the S3 endpoint/bucket on refresh (WLM returns the export in
`filesystem_export` and never echoes the s3 fields), and the Barbican secret needed
`payload_content_type = "text/plain"` (octet-stream doesn't round-trip in terraform-provider-openstack).
AWS S3 and Object-Lock (immutable) S3 remain untested.

### 3.12 License gate
With no accepted license, **every** workload create returns `500 "License not found…"`. A valid,
unexpired license is a hard prerequisite for any backup operation.

---

## 4. [DEPLOY] `wlm-cron` deployment fragility
`triliovault_wlm_cron` was found `Exited(1)` (crash-loop, `MissingRequiredSource:
/etc/triliovault-wlm/triliovault-wlm.conf`) on **two independent clouds**. Root cause: its
writable layer is corrupted (a prior `set_configs` deleted the image-default conf) and
**`docker restart` reuses the bad layer** — only a **recreate** (fresh container / kolla
redeploy) fixes it. `wlm-cron` is the one WLM service started by a bespoke `run_once` task
(`start_wlm_cron_service.yml`) instead of the standard handler, so it **doesn't self-heal** like
the others. Symptom: workload create/delete return `500 "Not able to connect with wlm-cron"`.
This is a **deployment/runtime condition, not the provider** — noted here only because it surfaced
as `500`s during provider operations. Worked around by recreating the container; a more robust
deploy would manage `wlm-cron` via the same `recreate_or_restart_container` handler as the other
WLM services. (Observed in our lab; not a product conclusion.)

---

## 5. [OPEN] Provider gaps + not-yet-tested

**Provider items to fix/improve:**
- `data.t4o_backup_targets` returned items with an **empty `name`** (WLM omits it on list). A
  `ResolvedName()` fallback (name → display_name → metadata) was added; Phase 2I confirms which
  field WLM actually uses and finalizes the fix.
- `data.t4o_license` / `data.t4o_quota` → endpoints returned `404` (paths TBD).
- **No `snapshot` / `restore` resources** — on-demand snapshot/restore are imperative jobs, out of
  the current MVP scope (a `t4o_snapshot` resource is feasible; restore is a poor Terraform fit).

**Not yet tested (test matrix gaps):**
- **S3 backup target** — validated against MinIO (2 bugs found+fixed, PR #5). AWS S3 and Object-Lock/immutable S3 still untested.
- **Data path (backup + restore *execution*)** — VALIDATED end-to-end (datapath-lab run 020340):
  snapshot + restore complete on NFS **and** real Wasabi immutable (Object-Lock) S3, via password
  and trust-scoped tokens. Snapshot/restore are imperative WLM jobs (not Terraform resources), so
  they're outside the provider, but we exercised them to confirm the stack works. The earlier
  Keystone trust-token 403 was **deploy-state rot** (unhealthy DMS↔RabbitMQ + malformed trusts),
  cleared by the backend repair — not a product defect and not a static config issue. Latent risk
  noted internally (`contego.py` token-from-token path) but it is not deterministic.
- **Workload → backup target binding (FIXED in provider):** WLM 6.2 ignores `backup_target_id` and
  binds via `backup_target_types`; a workload set with `backup_target_id` previously landed on the
  default target silently. The provider now resolves `backup_target_id` → the target's
  `backup_target_types[].name` and sends `backup_target_types` (types.go, `bindBackupTargetType`).
- **Custom-RBAC multi-tenant** — needs the custom `policy.yaml` deployed (verify `backup_admin`
  works, `member` denied).
- **Non-Kolla / internal-endpoint clouds** — e.g. RHOSO-style with `internal` interface + region;
  validates `endpoint_type`/`region` handling.
- **Update of an *unassigned* policy** (the in-use case is blocked — §3.1) and **`backup_target`
  update**.
- **`terraform import` of a workload** (only target + policy imported so far).
- **Policy reassignment** (add/remove `assigned_projects`).
- **Error UX** — bad creds / missing trust role should yield clear messages.

---

*Generated from the E2E test runs in `test/e2e/results/`. Update as new runs surface findings.*
