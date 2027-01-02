← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →

<a id="sec_app_f"></a>

# Appendix F — Decision Catalog

This catalog lists the recurring decisions from the Decision & Trade-off callouts of each chapter, with the options that the chapter compares. It is a starting point for a decision record. Find the decision, then read the options and their consequences in the cited section. Record the choice with its reasons, the source of its numbers and the event that would reopen it.

**Using the catalog.** Go through one part of the book per engineering review. Mark the decisions that a team has already taken by default, because a tool, a template or a provider chose for it. These are the interesting ones.

**Which decisions are hard to reverse.** Most choices here can be changed within weeks. A few cannot. They concern state layout and backends, address ranges of networks and clusters, the network plugin, and the certificate authorities that partners trust. Spend the time on these.

**Which decisions expire.** Choices of tools and products are valid for a year or two. Decisions on repository layout, identity models and rollout rings are valid for several years. Write the expiry into the record.

<a id="sec_f_1"></a>

## F.1 Chapter 1: Infrastructure Engineering Foundations

<a id="tbl-f-1"></a>



Table F.1: Decisions from Chapter 1

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how much of engineers’ time may go to toil. | No limit, measured only; A budget, such as half of the time; A strict target below a fifth | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-craft">1.1</a> |
| Decide how resources created by hand are brought under control. | Import into code; Rebuild from code and switch; Document as an exception | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-lifecycle">1.2</a> |
| Decide where engineers run their tools. | Managed laptops with pinned tools; Development containers on laptops; Hosted remote environments | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-toolbox">1.3</a> |
| Decide how production changes are applied. | Engineers apply from workstations; Pipelines apply after approval; Reconciliation from Git | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-working-as-code">1.4</a> |
| Decide how infrastructure teams are organized. | One central infrastructure team; Teams by product; Embedded engineers in delivery teams | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-teams">1.5</a> |



<a id="sec_f_2"></a>

## F.2 Chapter 2: Linux and Cloud Administration

<a id="tbl-f-2"></a>



Table F.2: Decisions from Chapter 2

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how many Linux distributions the estate supports. | One distribution; Two distributions; Several distributions | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-linux">2.1</a> |
| Decide where scheduled jobs run. | Timers on individual servers; A central scheduler; Platform jobs in Kubernetes | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-processes-services-logs">2.2</a> |
| Decide how servers get more storage. | Resize the cloud volume; Logical volume management; Move data to managed storage | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-storage">2.3</a> |
| Decide how engineers automate beyond infrastructure code. | Shell scripts with the command line; Programs with an SDK; Infrastructure code modules | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-cloud-cli-api">2.4</a> |
| Decide how administrators reach servers. | Bastion with individual keys; SSH certificates from single sign-on; Managed sessions without inbound ports | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-admin-access">2.5</a> |



<a id="sec_f_3"></a>

## F.3 Chapter 3: Base Images for Servers and Containers

<a id="tbl-f-3"></a>



Table F.3: Decisions from Chapter 3

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where container base images come from. | Public images pinned by digest; A hardened catalogue mirrored internally; Owned images built in house | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-minimal-images">3.1</a> |
| Decide which hosts become image-based. | None yet; Kubernetes nodes and edge devices; All hosts | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-image-based-os">3.2</a> |
| Decide where model files live at run time. | Inside the image; Downloaded at start from a registry; Mounted from shared storage | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-ai-images">3.3</a> |
| Decide how clusters treat unsigned images. | Allow and report; Block in production, report elsewhere; Block everywhere | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-building-signing">3.4</a> |
| Decide how quickly workloads must take new base images. | Within a month; Within 14 days; Within 72 hours for critical flaws | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-patching-by-rebuilding">3.5</a> |



<a id="sec_f_4"></a>

## F.4 Chapter 4: Virtualization in Practice

<a id="tbl-f-4"></a>



Table F.4: Decisions from Chapter 4

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how to give engineers virtualization in the cloud. | Nested virtualization on ordinary instances; Bare-metal instances; Managed sandbox services | <a href="../chapters/ch04-virtualization-in-practice.md#sec-hypervisors">4.1</a> |
| Decide how on-premises virtual machines are managed. | Through the platform console; Through infrastructure code and templates; On Kubernetes with a virtualization add-on | <a href="../chapters/ch04-virtualization-in-practice.md#sec-vm-platforms">4.2</a> |
| Decide how to isolate untrusted code. | Hardened containers; Sandboxed container runtime; MicroVM per task | <a href="../chapters/ch04-virtualization-in-practice.md#sec-microvms">4.3</a> |
| Decide where agent sandboxes run. | A managed sandbox service; MicroVMs on own bare-metal or nested hosts; Sandboxed runtime on existing clusters | <a href="../chapters/ch04-virtualization-in-practice.md#sec-agent-sandboxes">4.4</a> |
| Decide where engineers test risky infrastructure changes. | Shared test environments; Personal sandbox accounts; Ephemeral environments per change | <a href="../chapters/ch04-virtualization-in-practice.md#sec-test-bench">4.5</a> |



<a id="sec_f_5"></a>

## F.5 Chapter 5: Infrastructure as Code Foundations

<a id="tbl-f-5"></a>



Table F.5: Decisions from Chapter 5

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide which style each kind of work uses. | Declarative files; General-purpose language programs; Imperative scripts | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-declarative-imperative">5.1</a> |
| Decide where infrastructure state lives. | Object storage with locks; A managed state service; Provider-managed state | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-state-drift">5.2</a> |
| Decide the default infrastructure code tool. | A multi-provider declarative tool; A provider-native tool; A programming-language tool | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-tools">5.3</a> |
| Decide how to divide infrastructure code into stacks. | By environment only; By layer and environment; By solution, layer and environment | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-providers-modules">5.4</a> |
| Decide how strictly versions are pinned. | Pin major versions only; Pin exact versions with lock files; Pin exact versions and mirror providers | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-principles">5.5</a> |



<a id="sec_f_6"></a>

## F.6 Chapter 6: Modules, Environments and Repositories

<a id="tbl-f-6"></a>



Table F.6: Decisions from Chapter 6

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how infrastructure code is split across repositories. | One monorepo with code owners; One repository per layer and solution; Hybrid with a shared module library | <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-repository-layouts">6.1</a> |
| Decide how modules are referenced. | By branch; By version tag; From a private registry with version constraints | <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-module-interfaces">6.2</a> |
| Decide how many environments a solution needs. | Two: non-production and production; Three: development, test and production; Three plus ephemeral environments | <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-environments">6.3</a> |
| Decide how infrastructure code handles secrets. | References to a secrets manager; Encrypted files in the repository; Generated by the managed service | <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-secrets">6.4</a> |
| Decide how new accounts are created. | By ticket to the cloud team; Vending from a form; Vending from a pull request | <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-landing-zone-as-code">6.5</a> |



<a id="sec_f_7"></a>

## F.7 Chapter 7: Configuration Management and Image Pipelines

<a id="tbl-f-7"></a>



Table F.7: Decisions from Chapter 7

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how long-lived servers are kept configured. | Manual changes with checklists; Configuration management on a schedule; Replace with images on change | <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-configuration-management">7.1</a> |
| Decide how much goes into a golden image. | Base and hardening only; Base, hardening and common agents; Full application in the image | <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-golden-images">7.2</a> |
| Decide how image versions reach production. | Latest image always; Channels with timed promotion; Pinned versions per service | <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-image-pipelines">7.3</a> |
| Decide how operating system images are defined. | Machine image builder templates; Bootable container definitions; Distribution installer files | <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-os-images-as-code">7.4</a> |
| Decide how cloud servers outside Kubernetes are updated. | Patch in place with configuration management; Rolling replacement from new images; Move to containers or managed services | <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-immutable-servers">7.5</a> |



<a id="sec_f_8"></a>

## F.8 Chapter 8: Testing Infrastructure Code

<a id="tbl-f-8"></a>



Table F.8: Decisions from Chapter 8

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how a new scanner is introduced. | Block all findings at once; Block new findings, report old ones; Report only | <a href="../chapters/ch08-testing-infrastructure-code.md#sec-static-analysis">8.1</a> |
| Decide where a rule is enforced. | Pipeline plan checks; Provider organization policies; Both, plus detective rules | <a href="../chapters/ch08-testing-infrastructure-code.md#sec-policy-as-code">8.2</a> |
| Decide how much testing a module release needs. | Static checks only; Static checks and plan tests; Plan, integration and upgrade tests | <a href="../chapters/ch08-testing-infrastructure-code.md#sec-plan-unit-tests">8.3</a> |
| Decide when integration tests run. | On every pull request; Nightly; Before releases only | <a href="../chapters/ch08-testing-infrastructure-code.md#sec-integration-tests">8.4</a> |
| Decide how compliance findings are handled. | Central team fixes them; Owners fix them with deadlines; Automatic remediation for known cases | <a href="../chapters/ch08-testing-infrastructure-code.md#sec-drift-compliance">8.5</a> |



<a id="sec_f_9"></a>

## F.9 Chapter 9: GitOps for Infrastructure

<a id="tbl-f-9"></a>



Table F.9: Decisions from Chapter 9

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how changes reach clusters. | Push from pipelines; Pull by agents in each cluster; Hybrid: pipelines render, agents apply | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-reconciliation">9.1</a> |
| Decide how GitOps agents are deployed. | One central agent for all clusters; One agent per cluster; Agents per cluster with central visibility | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops-tools">9.2</a> |
| Decide how changes move to production. | Manual edits by engineers; Automated promotion pull requests; Progressive delivery with automated analysis | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-promotion">9.3</a> |
| Decide how often environments are rebuilt. | Never, rebuild only when needed; Test environments monthly; Test environments weekly and production layers yearly | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-rebuilding">9.4</a> |
| Decide how emergency changes are made. | Fast-track pull requests only; Break-glass with agent pause; Both, with reviews of every use | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-emergency-changes">9.5</a> |



<a id="sec_f_10"></a>

## F.10 Chapter 10: Kubernetes Internals

<a id="tbl-f-10"></a>



Table F.10: Decisions from Chapter 10

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide who runs the control plane. | Managed service; Self-managed on virtual machines; Hosted control planes for many clusters | <a href="../chapters/ch10-kubernetes-internals.md#sec-control-plane">10.1</a> |
| Decide how heavy API clients are controlled. | No controls; Fairness rules for known tools; Fairness rules and review of every new controller | <a href="../chapters/ch10-kubernetes-internals.md#sec-etcd-api-server">10.2</a> |
| Decide how cluster events are kept. | Default expiry only; Exported to the log platform; Exported and alerted on key reasons | <a href="../chapters/ch10-kubernetes-internals.md#sec-scheduler-controllers">10.3</a> |
| Decide how broken nodes are handled. | Repair in place; Cordon, drain and replace; Automatic repair by the platform | <a href="../chapters/ch10-kubernetes-internals.md#sec-nodes-runtime">10.4</a> |
| Decide how often clusters are upgraded. | When forced by end of support; Every second minor version; Every minor version | <a href="../chapters/ch10-kubernetes-internals.md#sec-upgrades">10.5</a> |



<a id="sec_f_11"></a>

## F.11 Chapter 11: Workloads, Scheduling and Autoscaling

<a id="tbl-f-11"></a>



Table F.11: Decisions from Chapter 11

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where stateful software runs. | Managed services outside the cluster; StatefulSets with operators; Virtual machines | <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-workload-resources">11.1</a> |
| Decide how CPU limits are set. | No CPU limits, requests only; CPU limits above requests; CPU limits equal to requests | <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-requests-limits">11.2</a> |
| Decide how replicas are spread across zones. | No rule; Preferred spread; Required spread | <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-placement">11.3</a> |
| Decide what signal drives a service’s scaling. | CPU utilization; Requests per second or latency; Queue depth or lag | <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-pod-autoscaling">11.4</a> |
| Decide how much node headroom to keep. | None; A small fixed share; Raised before known peaks | <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-node-autoscaling">11.5</a> |



<a id="sec_f_12"></a>

## F.12 Chapter 12: Storage, Backup and Restore on Kubernetes

<a id="tbl-f-12"></a>



Table F.12: Decisions from Chapter 12

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where cluster volumes are replicated. | Zonal volumes only; Regional replicated volumes; Replication by the application | <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-volumes-csi">12.1</a> |
| Decide where a production database runs. | Managed database service; Database operator in a cluster; Virtual machines | <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-databases-on-k8s">12.2</a> |
| Decide how often cluster data is backed up. | Daily; Hourly or continuous; Continuous log archiving | <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-backing-up-clusters">12.3</a> |
| Decide how regional restores of clusters are prepared. | Restore when needed; Documented and drilled restore; Warm standby cluster | <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-restoring-clusters">12.4</a> |
| Decide how often full cluster restores are drilled. | Yearly; Quarterly; Monthly, automated | <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-restore-drills">12.5</a> |



<a id="sec_f_13"></a>

## F.13 Chapter 13: Extending and Operating Clusters

<a id="tbl-f-13"></a>



Table F.13: Decisions from Chapter 13

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide when to adopt an operator. | Never; use managed services; Well-supported operators for real needs; Operators for everything, including own | <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-operators">13.1</a> |
| Decide how cloud resources for teams are created. | Infrastructure code pipelines; Cluster controllers with compositions; Both, by resource type | <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-cloud-from-k8s">13.2</a> |
| Decide how add-on versions are managed. | Per cluster; One set per cluster kind and version; Provider-managed add-ons where offered | <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-add-ons">13.3</a> |
| Decide how long each ring soaks. | Hours; One to two days; A week or more | <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-fleet-upgrades">13.4</a> |
| Decide how edge clusters are updated. | By hand on site; Pull-based fleet updates in waves; Replace whole devices with new images | <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-fleet-operations">13.5</a> |



<a id="sec_f_14"></a>

## F.14 Chapter 14: TCP/IP for Infrastructure Engineers

<a id="tbl-f-14"></a>



Table F.14: Decisions from Chapter 14

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where IPv6 is used. | IPv4 only; Dual stack at the edge; IPv6 inside clusters and networks | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-addresses-routes">14.1</a> |
| Decide what clients use at the public edge. | HTTP/1.1 and HTTP/2 over TCP; HTTP/3 over QUIC with TCP fallback; QUIC only | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-transport">14.2</a> |
| Decide how packet size is handled on tunnels. | Rely on path MTU discovery; Clamp TCP MSS on tunnel edges; Lower MTU on interfaces | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-mtu-nat">14.3</a> |
| Decide where TLS terminates for internal services. | At the gateway only; At the gateway and again at each service; Mutual TLS by a mesh | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tls">14.4</a> |
| Decide how failures on interconnects are detected. | Default protocol timers; Fast failure detection; Active-active paths with load sharing | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-routing-protocols">14.5</a> |



<a id="sec_f_15"></a>

## F.15 Chapter 15: Linux and Container Networking

<a id="tbl-f-15"></a>



Table F.15: Decisions from Chapter 15

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how pod traffic crosses nodes. | Overlay; Native routing in the cloud network; Non-routed pod ranges with translation at nodes | <a href="../chapters/ch15-linux-and-container-networking.md#sec-namespaces-interfaces">15.1</a> |
| Decide how host firewall rules are managed. | By hand on hosts; In configuration management; Baked into images | <a href="../chapters/ch15-linux-and-container-networking.md#sec-nftables">15.2</a> |
| Decide where node packet handling runs. | Netfilter rules only; eBPF for pod traffic, nftables for the host; eBPF for everything | <a href="../chapters/ch15-linux-and-container-networking.md#sec-ebpf-path">15.3</a> |
| Decide which network plugin new clusters use. | Provider default; eBPF plugin with policy and flow visibility; Overlay plugin | <a href="../chapters/ch15-linux-and-container-networking.md#sec-cni">15.4</a> |
| Decide how services are implemented on nodes. | kube-proxy with netfilter rules; kube-proxy with nftables or IPVS; eBPF replacement for kube-proxy | <a href="../chapters/ch15-linux-and-container-networking.md#sec-services-policies">15.5</a> |



<a id="sec_f_16"></a>

## F.16 Chapter 16: Networks as Code

<a id="tbl-f-16"></a>



Table F.16: Decisions from Chapter 16

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide who changes cloud network rules. | Only the network team; Application teams in their spokes, with policy checks; Self-service through a platform API | <a href="../chapters/ch16-networks-as-code.md#sec-cloud-networks-code">16.1</a> |
| Decide how store and branch devices are configured. | By hand on each device; Through a controller’s interface; Through code that drives the controller or devices | <a href="../chapters/ch16-networks-as-code.md#sec-device-automation">16.2</a> |
| Decide how changes to the source of truth are made. | Web interface by engineers; Reviewed requests for production data; Generated from higher-level intent | <a href="../chapters/ch16-networks-as-code.md#sec-source-of-truth">16.3</a> |
| Decide how device state is collected. | Polling with standard protocols; Streaming telemetry; Controller APIs | <a href="../chapters/ch16-networks-as-code.md#sec-model-driven">16.4</a> |
| Decide how far network changes are tested before production. | Review only; Data checks and model analysis; Model analysis, labs and waves | <a href="../chapters/ch16-networks-as-code.md#sec-testing-network-changes">16.5</a> |



<a id="sec_f_17"></a>

## F.17 Chapter 17: DNS, Proxies, VPNs and Certificates in Practice

<a id="tbl-f-17"></a>



Table F.17: Decisions from Chapter 17

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where internal DNS runs. | Cloud resolvers and private zones; Own DNS servers everywhere; Both, with forwarding rules | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-running-dns">17.1</a> |
| Decide what health checks test. | Port open; Application health endpoint; Endpoint including key dependencies | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-proxies">17.2</a> |
| Decide how tunnel keys are managed. | Pre-shared keys; Certificates from an internal authority; Managed overlay with automatic keys | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-vpns">17.3</a> |
| Decide how public certificates are obtained. | Bought and installed by hand; ACME from a public authority; Managed certificates from the cloud or edge provider | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-certificates-acme">17.4</a> |
| Decide where internal certificates come from. | Self-signed per service; Internal authority with automation; Managed private authority from a provider | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-internal-pki">17.5</a> |



<a id="sec_f_18"></a>

## F.18 Chapter 18: Network Monitoring and Troubleshooting

<a id="tbl-f-18"></a>



Table F.18: Decisions from Chapter 18

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how sites are monitored. | Device metrics by polling; Device metrics and synthetic tests; Streaming telemetry, flows and synthetic tests | <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-monitoring-networks">18.1</a> |
| Decide how long flow records are kept. | Days; Weeks to months; A year or more, for selected flows | <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-flows-capture">18.2</a> |
| Decide when to restore service before finding the cause. | Always restore first; Capture evidence, then restore; Investigate live | <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-method">18.3</a> |
| Decide how remote sites are diagnosed. | Engineers on site; Remote access to devices; Remote capture and probes built in | <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-network-tools">18.4</a> |
| Decide what cloud network data is collected by default. | Nothing until needed; Flow logs for hubs and critical spokes; Flow logs everywhere with long retention | <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-cloud-troubleshooting">18.5</a> |



<a id="sec_f_19"></a>

## F.19 Chapter 19: Diagnosing Infrastructure

<a id="tbl-f-19"></a>



Table F.19: Decisions from Chapter 19

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how changes are tracked for diagnosis. | Ask around in the incident; Change logs from pipelines; Generated timelines from pipelines, audit logs and providers | <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-diagnostic-method">19.1</a> |
| Decide how long infrastructure telemetry is kept. | Days; Weeks for detail, a year for aggregates; Long retention of everything | <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-signals">19.2</a> |
| Decide how telemetry is collected. | Each tool’s own agent; One collector standard, as code; Provider-managed collection | <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-collectors">19.3</a> |
| Decide where infrastructure telemetry is stored. | Open-source stack run by the platform team; Commercial platform; Cloud provider services | <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-monitoring-tools">19.4</a> |
| Decide what AI assistants may do during incidents. | Nothing; engineers only; Read-only diagnosis with evidence; Run approved runbook actions with approval | <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-ai-diagnosis">19.5</a> |



<a id="sec_f_20"></a>

## F.20 Chapter 20: AI-Assisted Infrastructure Engineering

<a id="tbl-f-20"></a>



Table F.20: Decisions from Chapter 20

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide which infrastructure tasks agents may take. | Suggestions only, in editors; Routine changes as pull requests; Broad tasks including new modules | <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-agents-write-iac">20.1</a> |
| Decide how agent pull requests are reviewed. | Same as human changes; Plan-first review with agent-specific policies; Two reviewers for every agent change | <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-reviewing-agent-changes">20.2</a> |
| Decide what tool servers may do. | Read documentation and code only; Read-only access to clouds and clusters; Write access through approved operations | <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-tool-servers">20.3</a> |
| Decide how agents are stopped in an emergency. | Disable each integration by hand; One switch that revokes agent tokens; Automatic stop on unusual behaviour | <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-guardrails">20.4</a> |
| Decide how agent use expands. | By enthusiasm; By measured task types; Through formal approvals per use | <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-measuring">20.5</a> |



<a id="sec_f_21"></a>

## F.21 Chapter 21: Infrastructure for Self-Hosted Models and Agents

<a id="tbl-f-21"></a>



Table F.21: Decisions from Chapter 21

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how accelerators are shared. | One workload per device; Hardware partitions; Time slicing and queues | <a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-accelerator-nodes">21.1</a> |
| Decide how open-weight models are served. | Cloud catalogue only; Self-hosted on own clusters; Managed serving of open models | <a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-serving-engines">21.2</a> |
| Decide where agents run code. | Standard containers; Sandboxed runtime classes; MicroVM per session | <a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-agent-sandboxes-k8s">21.3</a> |
| Decide how weights reach serving nodes. | Download at every start; Regional storage with node caches; Weights baked into images | <a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-model-storage">21.4</a> |
| Decide how accelerator capacity for serving is bought. | On-demand only; Committed for the base, on-demand for peaks; Reserved blocks for events | <a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-accelerator-capacity">21.5</a> |



<a id="sec_f_22"></a>

## F.22 Chapter 22: Identity, Secrets and Hardening in Practice

<a id="tbl-f-22"></a>



Table F.22: Decisions from Chapter 22

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how workloads authenticate to cloud services. | Stored access keys; Workload identity federation; Workload identity with a cross-platform framework | <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-workload-identity">22.1</a> |
| Decide how databases get credentials. | Static passwords in the manager; Rotated passwords with two versions; Dynamic credentials per workload | <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-secrets-managers">22.2</a> |
| Decide how pipelines reach cloud accounts. | Stored keys in pipeline settings; Federated tokens with trust conditions; Federated tokens with separate plan and apply roles | <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-pipeline-identity">22.3</a> |
| Decide how hardening exceptions are handled. | Informal agreement; Recorded exceptions with owners and expiry; Exceptions only through security approval | <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-hardening">22.4</a> |
| Decide how servers are patched. | In place by hand; In place by configuration management; By rebuild and replacement | <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-patching">22.5</a> |



<a id="sec_f_23"></a>

## F.23 Chapter 23: Evolving Infrastructure Code

<a id="tbl-f-23"></a>



Table F.23: Decisions from Chapter 23

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how state moves are done. | State commands by hand; Moved blocks in code; Scripted moves across many stacks | <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-refactoring">23.1</a> |
| Decide how the infrastructure tool is reviewed. | Never, once chosen; Yearly review with a decision record; Continuous dual-tool compatibility | <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-tool-licence-changes">23.2</a> |
| Decide how version updates are merged. | By hand when needed; Automated requests, merged by owners weekly; Auto-merge for minor updates with tests | <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-deprecations">23.3</a> |
| Decide how unused resources are removed. | Delete when found; Isolate, wait, then delete; Owner-confirmed retirement with records | <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-retiring">23.4</a> |
| Decide how much capacity goes to codebase health. | Only when something breaks; A fixed share of each quarter; Dedicated health sprints | <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-codebase-health">23.5</a> |

---

← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →
