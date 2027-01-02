← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →

<a id="sec_app_d"></a>

# Appendix D — Infrastructure Engineering Review Checklist

This appendix turns the review checks of the chapters into one checklist. It serves three kinds of review: of a new module, image or pipeline, of a change to running infrastructure, and of a codebase or cluster fleet over time. D.1 decides how deep a review should be. The sections after it collect the checks of each part of the book. The last section lists the sentences at which an experienced reviewer asks again.

**How to use it.** Choose the parts that fit the occasion. Ask for evidence, not confirmation: a plan output, a test run, a drift report, a restore record, a packet capture, a policy in code. Tick a check only when the evidence exists. Close with at most five findings, each with a reason, an owner and a date.

**Who reviews.** Someone who did not write it. A platform engineer reviews clusters, a network engineer reviews network changes, a security engineer reviews identity and secrets, and an owner of the module library reviews modules. Enterprise choices, such as providers, landing zones and tiers, are reviewed with the checklists of the *Enterprise Cloud Strategy Handbook*; solution designs with those of the *Cloud and Network Architecture Handbook*.

<a id="sec_d_1"></a>

## D.1 Occasion and Depth

<a id="tbl-d-1"></a>



Table D.1: Occasion and depth of a review

| Occasion | Parts | Duration |
|:---|:---|:---|
| New module, image or pipeline before first use | D.2 and D.3 | Half a day with the owning team |
| New cluster kind or add-on set | D.4 | Half a day with the platform team |
| Cluster or provider upgrade | D.4 (Chapters <a href="../chapters/ch10-kubernetes-internals.md#sec-k8s-internals">10</a> and <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-extending-clusters">13</a>) | Two hours per ring |
| New network path, template or certificate authority | D.5 | Half a day with the network lead |
| After a significant incident | D.6 (<a href="../chapters/ch19-diagnosing-infrastructure.md#sec-diagnosing-infrastructure">Chapter 19</a>), then the affected part | Two hours |
| Agent access to infrastructure | D.6 (Chapters <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">20</a> and <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">22</a>) | Half a day with security |
| Yearly review of the codebase and fleet | D.3, D.4, then the weakest part | One day |



<a id="sec_d_2"></a>

## D.2 Part I: Foundations

**<a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-foundations">Chapter 1</a>: Infrastructure Engineering Foundations.**

<a id="tbl-d-2"></a>



Table D.2: Review checks from Chapter 1

| Check | Done |
|:---|:---|
| Every shared infrastructure component has an owner, users and a backlog. | □ |
| Toil is measured and capped, and the largest sources are automated first. | □ |
| Standard requests go through self-service; tickets are for exceptions. | □ |
| Every resource has a lifecycle state and a link to its source code. | □ |
| Engineers use pinned tools, ideally in development containers shared with pipelines. | □ |
| No long-lived cloud keys are stored on workstations. | □ |
| Production changes are applied by pipelines after review. | □ |
| Each product has a responsibility table for build, run and repair. | □ |



**<a href="../chapters/ch02-linux-and-cloud-administration.md#sec-linux-cloud-admin">Chapter 2</a>: Linux and Cloud Administration.**

<a id="tbl-d-3"></a>



Table D.3: Review checks from Chapter 2

| Check | Done |
|:---|:---|
| Servers run supported distributions from a short approved list. | □ |
| Data and logs live on separate volumes from the operating system. | □ |
| Services are supervised by the init system with restart policies in code. | □ |
| Logs from every server and container go to a central platform. | □ |
| Clocks are synchronized and their offset is monitored. | □ |
| Automation uses APIs, command lines or SDKs with retries, not consoles. | □ |
| No long-lived cloud keys or SSH keys are stored on workstations or servers. | □ |
| Administrative access uses identity, short-lived credentials and recorded sessions, with a tested break-glass path. | □ |



**<a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-base-images">Chapter 3</a>: Base Images for Servers and Containers.**

<a id="tbl-d-4"></a>



Table D.4: Review checks from Chapter 3

| Check | Done |
|:---|:---|
| A short list of owned base images covers containers and servers. | □ |
| Base images are minimal, and production images contain no build tools. | □ |
| Kubernetes nodes and edge devices use image-based or container-optimized hosts where possible. | □ |
| GPU driver and runtime versions are pinned and tested together. | □ |
| Models load from a registry or storage, not from images. | □ |
| Images are built by pipelines, signed and published with provenance and bills of materials. | □ |
| Clusters verify signatures at admission, at least in production. | □ |
| Base images are rebuilt on a schedule, and running image age is measured against a window. | □ |



**<a href="../chapters/ch04-virtualization-in-practice.md#sec-virtualization">Chapter 4</a>: Virtualization in Practice.**

<a id="tbl-d-5"></a>



Table D.5: Review checks from Chapter 4

| Check | Done |
|:---|:---|
| Hypervisors and virtualization platforms are patched as quickly as any internet-facing system. | □ |
| Overcommit ratios are set from measured ready time and memory pressure. | □ |
| On-premises virtual machines are created through code and templates. | □ |
| Backup, monitoring and security tools are tested before any platform change. | □ |
| Untrusted code runs in microVMs or sandboxed runtimes, not ordinary containers. | □ |
| Agent sandboxes deny network by default, block metadata endpoints and use task-scoped tokens. | □ |
| Sandboxes are destroyed after each task and never reused. | □ |
| Engineers have budgeted test environments built from production code, with automatic clean-up. | □ |



<a id="sec_d_3"></a>

## D.3 Part II: Infrastructure as Code

**<a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-iac-foundations">Chapter 5</a>: Infrastructure as Code Foundations.**

<a id="tbl-d-6"></a>



Table D.6: Review checks from Chapter 5

| Check | Done |
|:---|:---|
| Long-lived resources are defined in declarative code. | □ |
| Scripts are idempotent and used for real sequences only. | □ |
| State lives in a remote, locked, encrypted backend readable by few. | □ |
| Nightly plans detect drift and report it to owners. | □ |
| One default tool is chosen, with its licence and stewardship reviewed. | □ |
| Stacks are small enough to plan quickly and limit blast radius. | □ |
| Tool, provider and module versions are pinned with lock files. | □ |
| Imported resources keep all properties until plans show no changes. | □ |



**<a href="../chapters/ch06-modules-environments-and-repositories.md#sec-modules-environments">Chapter 6</a>: Modules, Environments and Repositories.**

<a id="tbl-d-7"></a>



Table D.7: Review checks from Chapter 6

| Check | Done |
|:---|:---|
| Repository layout follows ownership, with code owners on shared paths. | □ |
| Modules have small, typed, validated interfaces with secure defaults. | □ |
| Modules are versioned, tested and owned, and users upgrade deliberately. | □ |
| Environments differ only in declared values, and the same commit is promoted through them. | □ |
| No secret values appear in code, variable defaults or logs. | □ |
| Secret scanning runs on commits and pull requests, and leaks are rotated first. | □ |
| The landing zone, guardrails and baselines are code applied by pipeline. | □ |
| New accounts are vended from reviewed requests, and baselines reach existing accounts too. | □ |



**<a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-config-images">Chapter 7</a>: Configuration Management and Image Pipelines.**

<a id="tbl-d-8"></a>



Table D.8: Review checks from Chapter 7

| Check | Done |
|:---|:---|
| Long-lived servers are configured by a tool, and failed runs alert the owning team. | □ |
| Inventories come from platform APIs, not hand-kept lists. | □ |
| A few golden images, hardened at build time, cover the server estate. | □ |
| Images are built from code, boot-tested on every target platform and scanned. | □ |
| Images move through channels, and previous versions remain for rollback. | □ |
| Package repositories are snapshotted so builds are reproducible. | □ |
| Stateless server groups are replaced from new images instead of being patched. | □ |
| Exceptions to immutability are listed, owned and reviewed each quarter. | □ |



**<a href="../chapters/ch08-testing-infrastructure-code.md#sec-testing-iac">Chapter 8</a>: Testing Infrastructure Code.**

<a id="tbl-d-9"></a>



Table D.9: Review checks from Chapter 8

| Check | Done |
|:---|:---|
| Every infrastructure pull request runs formatting, validation, linting and security scanning. | □ |
| New scanner findings block merges; old findings have a reduction plan. | □ |
| Critical rules are enforced on plans and at the provider, with detective rules behind them. | □ |
| Policies have their own tests and run in shadow mode before enforcement. | □ |
| Shared modules have plan tests, including tests for destructive changes and upgrades. | □ |
| Foundation modules run integration tests in ephemeral environments that clean up after themselves. | □ |
| Nightly plans, compliance rules and synthetic checks run against the live estate. | □ |
| Findings go to owning teams, and repeated findings become policies or module defaults. | □ |



**<a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops">Chapter 9</a>: GitOps for Infrastructure.**

<a id="tbl-d-10"></a>



Table D.10: Review checks from Chapter 9

| Check | Done |
|:---|:---|
| Desired state lives in Git, and agents reconcile it continuously. | □ |
| Agents run per cluster with least-privilege credentials; repositories are protected. | □ |
| Rendered manifests are shown in pull requests before merge. | □ |
| Promotion moves versions between environment folders through automated pull requests with checks. | □ |
| Critical objects are protected from accidental pruning. | □ |
| Test environments are rebuilt from code on a schedule, and manual steps are tracked to zero. | □ |
| Rebuilds use only code, images and backups from the vault. | □ |
| Emergency changes have a fast-track path and a break-glass path, and all end back in Git. | □ |



<a id="sec_d_4"></a>

## D.4 Part III: Kubernetes Inside

**<a href="../chapters/ch10-kubernetes-internals.md#sec-k8s-internals">Chapter 10</a>: Kubernetes Internals.**

<a id="tbl-d-11"></a>



Table D.11: Review checks from Chapter 10

| Check | Done |
|:---|:---|
| Control plane metrics, events and audit logs go to the central platform. | □ |
| etcd runs with quorum across zones, or the control plane is managed. | □ |
| Fairness rules give critical controllers priority over tools and reporting. | □ |
| New controllers and tools are reviewed for how they read the API. | □ |
| Large data stays out of config maps; events and old objects are cleaned. | □ |
| Nodes reserve resources for the system, kubelet and runtime. | □ |
| Broken nodes are cordoned, drained and replaced, not repaired by hand. | □ |
| Clusters are upgraded on a schedule, after scanning for deprecated APIs and rehearsing. | □ |



**<a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-workloads-scheduling">Chapter 11</a>: Workloads, Scheduling and Autoscaling.**

<a id="tbl-d-12"></a>



Table D.12: Review checks from Chapter 11

| Check | Done |
|:---|:---|
| Workloads use the resource that fits: deployments, StatefulSets, DaemonSets or jobs. | □ |
| Readiness and liveness probes are set, and liveness checks stay local. | □ |
| Every namespace has default requests and limits, and quotas for shared clusters. | □ |
| Requests are set from measured use and reviewed. | □ |
| Replicas spread across zones by default; special nodes are tainted. | □ |
| Autoscalers have realistic maximums and a fallback metric. | □ |
| Metrics adapters run with several replicas and disruption budgets. | □ |
| Node headroom and quotas are planned before known peaks. | □ |



**<a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-k8s-storage-backup">Chapter 12</a>: Storage, Backup and Restore on Kubernetes.**

<a id="tbl-d-13"></a>



Table D.13: Review checks from Chapter 12

| Check | Done |
|:---|:---|
| Every stateful workload is listed, with what can be rebuilt and what must be restored. | □ |
| Storage classes keep important volumes after claims are deleted. | □ |
| Databases use their own backup methods with logs, not snapshots alone. | □ |
| Backups go to a vault in another account and region, immutable for a set period. | □ |
| Keys and secrets needed in a restore are available in the recovery region. | □ |
| The restore order is written and automated: cluster, add-ons, secrets, data, workloads. | □ |
| Partial restores are drilled monthly; full cluster restores quarterly. | □ |
| Drill timings are compared with recovery objectives, and findings have owners. | □ |



**<a href="../chapters/ch13-extending-and-operating-clusters.md#sec-extending-clusters">Chapter 13</a>: Extending and Operating Clusters.**

<a id="tbl-d-14"></a>



Table D.14: Review checks from Chapter 13

| Check | Done |
|:---|:---|
| Every operator and add-on has an owner, a pinned version and a review date. | □ |
| Cloud resources have one owner each: a pipeline or a controller. | □ |
| Controllers that create cloud resources have narrow rights and deletion protection. | □ |
| Each cluster kind runs a standard add-on set from Git. | □ |
| Upgrades run through a pipeline in rings with health criteria. | □ |
| Services that block drains are reported and fixed before upgrades. | □ |
| The fleet inventory is generated from clusters, with versions and owners. | □ |
| Edge clusters update in waves with a fallback and a catch-up path. | □ |



<a id="sec_d_5"></a>

## D.5 Part IV: Networks in Practice

**<a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">Chapter 14</a>: TCP/IP for Infrastructure Engineers.**

<a id="tbl-d-15"></a>



Table D.15: Review checks from Chapter 14

| Check | Done |
|:---|:---|
| The address plan avoids overlaps, and routes are summarized at boundaries. | □ |
| Every route table is managed as code and reviewed for unexpected specific routes. | □ |
| Idle timeouts of pools, load balancers, firewalls and NAT are known and aligned. | □ |
| ICMP messages needed for path MTU discovery are allowed. | □ |
| TCP segment sizes are clamped on tunnels for the smallest path, including backups. | □ |
| NAT port use is monitored on busy gateways. | □ |
| Certificate chains are complete and tested with strict clients. | □ |
| BGP peers have filters, prefix limits and fast failure detection on critical links. | □ |



**<a href="../chapters/ch15-linux-and-container-networking.md#sec-linux-container-networking">Chapter 15</a>: Linux and Container Networking.**

<a id="tbl-d-16"></a>



Table D.16: Review checks from Chapter 15

| Check | Done |
|:---|:---|
| Engineers can inspect pod and node namespaces with a ready debug image. | □ |
| Interface MTUs match the overlay and tunnel overhead. | □ |
| Host firewall rules are built into images or configuration, in one syntax. | □ |
| Connection tracking use is monitored on busy nodes. | □ |
| Node kernels are uniform and meet the plugin’s eBPF requirements. | □ |
| The network plugin was chosen deliberately and is upgraded through rings. | □ |
| Pod address ranges are sized for the largest expected cluster. | □ |
| Network policies are enforced, observed with flow records and tested. | □ |



**<a href="../chapters/ch16-networks-as-code.md#sec-networks-as-code">Chapter 16</a>: Networks as Code.**

<a id="tbl-d-17"></a>



Table D.17: Review checks from Chapter 16

| Check | Done |
|:---|:---|
| Cloud networks, routes and firewall rules are in code with owners. | □ |
| Address ranges are allocated from one system by pipelines. | □ |
| Device configurations are generated from a source of truth and templates. | □ |
| Controllers are driven from code, and changes made in their interfaces raise alerts. | □ |
| The source of truth is measured for accuracy and changed through reviewed requests. | □ |
| Model-driven interfaces and streaming telemetry are used where devices support them. | □ |
| Network changes pass data checks, model analysis and labs before production. | □ |
| Changes to many sites roll out in waves with health checks. | □ |



**<a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">Chapter 17</a>: DNS, Proxies, VPNs and Certificates in Practice.**

<a id="tbl-d-18"></a>



Table D.18: Review checks from Chapter 17

| Check | Done |
|:---|:---|
| DNS zones and records are in code, with redundancy and monitoring. | □ |
| Time to live values allow planned failovers. | □ |
| Proxy and load balancer configuration is in code and validated before reload. | □ |
| Health checks test application health, and retries happen at one layer. | □ |
| Tunnels use agreed profiles, redundant endpoints and alerts on flaps. | □ |
| Every certificate is in an inventory with an owner and expiry probes. | □ |
| Public and internal certificates renew automatically, and services reload them. | □ |
| The internal root is offline in hardware, with trust distribution and rotation planned. | □ |



**<a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-network-troubleshooting">Chapter 18</a>: Network Monitoring and Troubleshooting.**

<a id="tbl-d-19"></a>



Table D.19: Review checks from Chapter 18

| Check | Done |
|:---|:---|
| Device metrics are collected at intervals short enough to see saturation. | □ |
| Synthetic tests run from sites along business paths, with baselines. | □ |
| Flow records are exported from routers, firewalls, clouds and clusters. | □ |
| Engineers can capture packets remotely, with limits on access and retention. | □ |
| Troubleshooting follows a method and records evidence. | □ |
| Engineers know the standard tools and their pitfalls. | □ |
| Cloud quotas and limits are monitored like capacity. | □ |
| Effective routes and rules are checked, not only code. | □ |



<a id="sec_d_6"></a>

## D.6 Part V: Diagnosis, AI and Evolution

**<a href="../chapters/ch19-diagnosing-infrastructure.md#sec-diagnosing-infrastructure">Chapter 19</a>: Diagnosing Infrastructure.**

<a id="tbl-d-20"></a>



Table D.20: Review checks from Chapter 19

| Check | Done |
|:---|:---|
| Incidents start with a generated change timeline. | □ |
| Resources are checked for utilization, saturation and errors; services for the golden signals. | □ |
| Agents on nodes are included in component checks. | □ |
| Metrics, logs, events and traces share common attributes. | □ |
| Collectors are standard, managed as code and alert on missing data. | □ |
| Monitoring tools accept open protocols, so they can be replaced. | □ |
| AI assistants have read-only access and must show evidence. | □ |
| New node images soak on canary pools before wide rollout. | □ |



**<a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">Chapter 20</a>: AI-Assisted Infrastructure Engineering.**

<a id="tbl-d-21"></a>



Table D.21: Review checks from Chapter 20

| Check | Done |
|:---|:---|
| Agents take well-defined tasks whose results pipelines can check. | □ |
| Agents run in sandboxes without production credentials. | □ |
| Repositories have agent instructions with commands, conventions and forbidden changes. | □ |
| Agent pull requests are small and show plan summaries first. | □ |
| Policies block agent changes to protection, identity and exposure. | □ |
| Tool servers run read-only with their own identities and audit logs. | □ |
| A tested switch stops all agents and revokes their tokens. | □ |
| Merged work, review effort, policy blocks and incidents are reported monthly. | □ |



**<a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-self-hosted-ai-infrastructure">Chapter 21</a>: Infrastructure for Self-Hosted Models and Agents.**

<a id="tbl-d-22"></a>



Table D.22: Review checks from Chapter 21

| Check | Done |
|:---|:---|
| Accelerator nodes are tainted, labelled and built from tested driver combinations. | □ |
| Accelerators are shared only with the isolation each workload needs. | □ |
| Serving engines are benchmarked with real prompts and run behind the model gateway. | □ |
| Model services scale on queue and token metrics, with request limits. | □ |
| Agents run code in sandboxes with no metadata access and task-scoped tokens. | □ |
| Approved weights are registered with licences and checksums and stored regionally. | □ |
| Weights reach nodes through caches, not internet downloads. | □ |
| Accelerator capacity is forecast, mixed by type and reviewed quarterly. | □ |



**<a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">Chapter 22</a>: Identity, Secrets and Hardening in Practice.**

<a id="tbl-d-23"></a>



Table D.23: Review checks from Chapter 22

| Check | Done |
|:---|:---|
| Workloads use workload identity with one identity per workload. | □ |
| Pipelines use federated tokens with trust conditions on branch and environment. | □ |
| Plan roles are read-only; apply roles are limited to protected branches. | □ |
| Secrets live in a manager, are delivered at runtime and rotate without downtime. | □ |
| A machine identity inventory shows owners, rights and last use. | □ |
| Hosts and clusters follow baselines built into images and checked in pipelines. | □ |
| Admission rules enforce pod security and signed images. | □ |
| Patching is by scheduled rebuild, with an emergency path that has been rehearsed. | □ |



**<a href="../chapters/ch23-evolving-infrastructure-code.md#sec-evolving-infrastructure-code">Chapter 23</a>: Evolving Infrastructure Code.**

<a id="tbl-d-24"></a>



Table D.24: Review checks from Chapter 23

| Check | Done |
|:---|:---|
| Refactorings use moved blocks or scripted state moves, with plans showing no changes. | □ |
| Refactoring and behaviour changes go in separate pull requests. | □ |
| Tool choice is recorded and reviewed yearly, including licence terms. | □ |
| Tool and provider versions are pinned in code and runner images. | □ |
| Automated update requests are merged by owners on a schedule. | □ |
| Deprecation warnings are collected and owned. | □ |
| Unused infrastructure is isolated, confirmed and removed through code, with records. | □ |
| Codebase health indicators are reviewed quarterly with agreed capacity. | □ |



<a id="sec_d_7"></a>

## D.7 Sentences That Call for a Second Question

<a id="tbl-d-25"></a>



Table D.25: Sentences that call for a second question

| Sentence heard | Second question |
|:---|:---|
| “It is all in code.” | Which resources were created by hand, and when did the drift report last run? |
| “The plan looks fine.” | Which resources does it destroy or replace, and who read that part? |
| “We can rebuild it from code.” | When was it last rebuilt, how long did it take, and what was done by hand? |
| “The images are patched.” | When was each running image last rebuilt and redeployed? |
| “The backups run every night.” | When was the last restore into another region, and how long did it take? |
| “The upgrade went fine in test.” | Do test clusters run the same add-ons, images and node kinds as production? |
| “The network is up.” | Up for which traffic, at which packet size, measured from where? |
| “Certificates renew automatically.” | Which ones do not, and who has pinned an intermediate certificate? |
| “The agent only opens pull requests.” | Which tokens does it hold, and which changes are blocked whatever the review says? |
| “There are no long-lived keys.” | What does the audit log say about keys used in the last 90 days? |

---

← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →
