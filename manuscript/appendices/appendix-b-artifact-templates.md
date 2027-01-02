← [Appendix A — Worked Engineering Cases on the Reference Scenario](appendix-a-worked-solution-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →

<a id="sec_app_b"></a>

# Appendix B — Infrastructure Engineering Artifact Templates

These templates turn the practices of the chapters into records that can be reviewed, versioned and found again. Each is short on purpose: one to three pages. Keep them in the repository they describe, with an owner and a review date. Fields marked as required are the minimum for a review (<a href="appendix-d-review-checklist.md#sec_app_d">Appendix D</a>).

<a id="tbl-b-1"></a>



Table B.1: Artifacts of infrastructure engineering

| Artifact | Purpose | Main chapters |
|:---|:---|:---|
| Module README | How to use, change and upgrade a module | 5, 6, 23 |
| Image specification | What a base image contains and how it is rebuilt | 3, 7 |
| Account request | The data a vending pipeline needs | 6 |
| Cluster add-on record | The standard add-on set of a cluster kind | 13 |
| Upgrade plan | Rings, criteria and rollback for a fleet upgrade | 10, 13 |
| Restore runbook | Order, timings and checks of a restore | 12 |
| Network change request | Intent, tests and waves of a network change | 16 |
| Troubleshooting record | Symptom, scope, tests and cause of a fault | 18, 19 |
| Agent task profile | What an agent may do in a repository | 20 |
| Machine identity record | Owner, rights and rotation of a non-human identity | 22 |



<a id="sec_b_1"></a>

## B.1 Module README

<a id="tbl-b-2"></a>



Table B.2: Template for a module README

| Field | Content |
|:---|:---|
| Name and owner (required) | Module name, owning team, contact |
| Purpose (required) | What the module creates and the reference design it follows |
| Inputs and outputs (required) | Variables with defaults; outputs other modules use |
| Defaults that matter | Exposure, encryption, deletion protection, sizes |
| Versions | Supported major versions; tool and provider constraints |
| Examples | A tested example per common use |
| Upgrade notes | Breaking changes and moved resources per version |
| Tests | What the pipeline tests and where |



<a id="sec_b_2"></a>

## B.2 Image Specification

<a id="tbl-b-3"></a>



Table B.3: Template for an image specification

| Field | Content |
|:---|:---|
| Image and owner (required) | Name, kind (server or container base), owning team |
| Contents (required) | Base, packages, agents, users, trust stores |
| Hardening (required) | Baseline followed, recorded exceptions |
| Build and signing | Pipeline, provenance, signature, software bill of materials |
| Rebuild cadence (required) | Scheduled rebuild, emergency path, redeploy window |
| Tests | Start-up, boot on the real provisioning path, function tests |
| Consumers | Teams and systems that use the image |
| Retirement | When and how old versions are withdrawn |



<a id="sec_b_3"></a>

## B.3 Account Request

<a id="tbl-b-4"></a>



Table B.4: Template for an account request

| Field | Content |
|:---|:---|
| Owner and cost centre (required) | Accountable person and budget code |
| Purpose and environment (required) | Solution, environment, organizational unit |
| Data classification (required) | Highest data class the account will hold |
| Network size | Address range size from the address plan |
| Budget and alerts | Monthly budget and alert thresholds |
| Approvals | Manager and cloud foundation approval |
| Expiry | Review or deletion date for temporary accounts |



<a id="sec_b_4"></a>

## B.4 Cluster Add-on Record

<a id="tbl-b-5"></a>



Table B.5: Template for a cluster add-on record

| Field | Content |
|:---|:---|
| Cluster kind and version (required) | Regional, dedicated or edge; Kubernetes version |
| Add-ons (required) | Name, version and owner of each add-on |
| Install order | Layers: network, storage, security, observability, delivery |
| Compatibility | Supported Kubernetes versions per add-on |
| Configuration source | Git path for the set and its overlays |
| Review date | Next review of versions and owners |



<a id="sec_b_5"></a>

## B.5 Upgrade Plan

<a id="tbl-b-6"></a>



Table B.6: Template for an upgrade plan

| Field | Content |
|:---|:---|
| Scope (required) | Clusters, node pools or stacks, and target versions |
| Preparation | Deprecated API scan, add-on updates, blocking workloads |
| Rings (required) | Order of rings and soak period for each |
| Promotion criteria (required) | Signals that allow the next ring |
| Windows | Allowed times, freezes, store hours |
| Rollback | What can be rolled back and the rebuild path where it cannot |
| Evidence | Where results and timings are recorded |



<a id="sec_b_6"></a>

## B.6 Restore Runbook

<a id="tbl-b-7"></a>



Table B.7: Template for a restore runbook

| Field | Content |
|:---|:---|
| Scope and objectives (required) | What is restored; recovery point and time objectives |
| Prerequisites | Backups, keys, registries and quotas in the target region |
| Order (required) | Cluster, add-ons, secrets, data, workloads, traffic |
| Steps and owners | Each step with its owner and expected time |
| Verification (required) | Data checks and business tests |
| Last drill | Date, timings and open findings |



<a id="sec_b_7"></a>

## B.7 Network Change Request

<a id="tbl-b-8"></a>



Table B.8: Template for a network change request

| Field             | Content                                         |
|:------------------|:------------------------------------------------|
| Intent (required) | What changes and why, in data or template terms |
| Scope             | Sites, devices and paths affected               |
| Tests (required)  | Data checks, model analysis, lab results        |
| Waves (required)  | Pilot sites, waves and health checks            |
| Rollback          | How the previous configuration is reapplied     |
| Verification      | Checks after each wave                          |



<a id="sec_b_8"></a>

## B.8 Troubleshooting Record

<a id="tbl-b-9"></a>



Table B.9: Template for a troubleshooting record

| Field | Content |
|:---|:---|
| Symptom (required) | What fails, for whom, since when |
| Scope | What fails and what works; time pattern |
| Change timeline | Changes in the window |
| Layers and components checked | With evidence for each |
| Hypotheses and tests (required) | Each hypothesis and the test that confirmed or rejected it |
| Cause and fix (required) | Verified cause and the fix applied |
| Prevention | New checks, alerts or rules |



<a id="sec_b_9"></a>

## B.9 Agent Task Profile

<a id="tbl-b-10"></a>



Table B.10: Template for an agent task profile

| Field | Content |
|:---|:---|
| Repository and owner (required) | Where the agent works and who owns the profile |
| Allowed tasks (required) | Task types, such as version upgrades or drift fixes |
| Forbidden changes (required) | Protection flags, identity, exposure, state settings |
| Tools | Tool servers and their modes |
| Limits | Pull request size, rate, environments |
| Review rules | Required reviewers; second review for destroyed resources |
| Stop procedure | How to stop the agent and revoke its tokens |



<a id="sec_b_10"></a>

## B.10 Machine Identity Record

<a id="tbl-b-11"></a>



Table B.11: Template for a machine identity record

| Field | Content |
|:---|:---|
| Identity (required) | Role, service account or key, and where it is used |
| Owner (required) | Team and contact |
| Rights | Roles and resources, with templates used |
| Credential type (required) | Federated, workload identity, or stored secret |
| Rotation | Schedule and last rotation, for stored secrets |
| Last use | Date and source from audit logs |
| Review | Next review date |

---

← [Appendix A — Worked Engineering Cases on the Reference Scenario](appendix-a-worked-solution-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →
