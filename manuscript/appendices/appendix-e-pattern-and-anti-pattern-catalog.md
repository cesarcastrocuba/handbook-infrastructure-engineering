← [Appendix D — Infrastructure Engineering Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →

<a id="sec_app_e"></a>

# Appendix E — Pattern and Anti-Pattern Catalog

This catalog names the recurring solutions and mistakes of the book. Patterns are approaches that worked for the retailer and that the chapters recommend. Anti-patterns are the Common Pitfalls of the sections, each with the remedy the section gives. Names make them easier to discuss in reviews.

<a id="sec_e_1"></a>

## E.1 Foundation Patterns

<a id="tbl-e-1"></a>



Table E.1: Foundation Patterns

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Toil budget | Engineers busy with repeated manual work | Measure toil and cap it, then automate the largest items first | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-craft">1.1</a> |
| Managed sessions instead of keys | Thousands of SSH keys and shared bastions | Sessions through the provider or short-lived certificates, logged and tied to identity | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-admin-access">2.5</a> |
| Few bases, rebuilt on schedule | Dozens of images patched by hand | A small set of base images, rebuilt and redeployed on a fixed cadence with an emergency path | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-patching-by-rebuilding">3.5</a> |
| MicroVM per untrusted task | Agent or customer code with access to the host | A microVM per task, no metadata endpoint, egress through a gateway | <a href="../chapters/ch04-virtualization-in-practice.md#sec-microvms">4.3</a>, <a href="../chapters/ch04-virtualization-in-practice.md#sec-agent-sandboxes">4.4</a> |



<a id="sec_e_2"></a>

## E.2 Infrastructure as Code Patterns

<a id="tbl-e-2"></a>



Table E.2: Infrastructure as Code Patterns

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Small stacks with remote state | Large stacks that are slow and risky to change | Stacks split by lifecycle and owner, state in a locked remote backend | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-state-drift">5.2</a>, <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-providers-modules">5.4</a> |
| Versioned modules with examples | Copied code that drifts apart | A module library with versions, tested examples and owners | <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-module-interfaces">6.2</a> |
| Account vending from a pull request | New accounts that take weeks | A pipeline that creates, configures and registers accounts from a reviewed request | <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-landing-zone-as-code">6.5</a> |
| One image pipeline for all targets | Server and container images built differently | One pipeline that builds, tests on the real boot path, signs and publishes | <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-image-pipelines">7.3</a>, <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-os-images-as-code">7.4</a> |
| Policy on the plan | Unsafe defaults reaching production | Policies checked on every plan, with recorded exceptions | <a href="../chapters/ch08-testing-infrastructure-code.md#sec-policy-as-code">8.2</a> |
| Rebuild as a routine | Environments nobody can recreate | Environments rebuilt from code on a schedule, timed and recorded | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-rebuilding">9.4</a> |



<a id="sec_e_3"></a>

## E.3 Kubernetes Patterns

<a id="tbl-e-3"></a>



Table E.3: Kubernetes Patterns

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Protected API server | Clients that overload the control plane | Priority and fairness rules, watches instead of repeated lists, limits per client | <a href="../chapters/ch10-kubernetes-internals.md#sec-etcd-api-server">10.2</a> |
| Requests from measurement | Pods that are evicted or waste nodes | Requests set from observed use, limits where they protect neighbours | <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-requests-limits">11.2</a> |
| Redundant scaling path | Autoscaling that stops with one component | Supporting components with several replicas and alerts on stale metrics | <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-peak-autoscaling">11.6</a> |
| Restore into another region | Backups that have never been restored | Regular restores of a cluster and its data into a second region, against a target time | <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-regional-restore">12.6</a>, <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec_12_7">12.7</a> |
| Add-on set per cluster kind | Clusters that differ in small ways | One versioned add-on set per kind, delivered by GitOps | <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-add-ons">13.3</a> |
| Upgrades in rings | Fleets that fall versions behind | Sandbox, non-production, production and edge waves with promotion criteria | <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-fleet-upgrades">13.4</a> |



<a id="sec_e_4"></a>

## E.4 Network Patterns

<a id="tbl-e-4"></a>



Table E.4: Network Patterns

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| MTU known on every path | Large packets lost silently | Path MTU measured on every link and tunnel, ICMP needed for discovery allowed | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-mtu-nat">14.3</a> |
| eBPF data path with rollout per node pool | Slow rule chains and blind spots | An eBPF network plugin moved node pool by node pool, with flow visibility | <a href="../chapters/ch15-linux-and-container-networking.md#sec-ebpf-migration">15.6</a> |
| Network intent in data | Device changes by ticket and by hand | A source of truth, templates and pipelines with tests and waves | <a href="../chapters/ch16-networks-as-code.md#sec-source-of-truth">16.3</a>, <a href="../chapters/ch16-networks-as-code.md#sec_16_7">16.7</a> |
| Automated certificate lifecycle | Certificates that expire in production | ACME or internal authorities with short lifetimes, inventory and alerts | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-certificates-acme">17.4</a>, <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-internal-pki">17.5</a> |
| Traffic classes for critical flows | Payments lost behind bulk traffic | Quality of service classes and shaping at the site edge, tested under load | <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-payments-at-noon">18.6</a> |



<a id="sec_e_5"></a>

## E.5 Diagnosis, AI and Evolution Patterns

<a id="tbl-e-5"></a>



Table E.5: Diagnosis, AI and Evolution Patterns

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Method before tools | Diagnosis by guess and restart | Scope, timeline, layers and hypotheses tested one at a time | <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-method">18.3</a> |
| Collectors as code | Telemetry agents configured by hand | Collector configuration versioned, tested and rolled out like other code | <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-collectors">19.3</a> |
| Agents inside guardrails | Agents that change infrastructure unsafely | Task profiles, forbidden changes enforced by policy, review of destroyed resources | <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-reviewing-agent-changes">20.2</a>, <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-guardrails">20.4</a> |
| Weights from the internal registry | Model servers that depend on a public hub | Model files mirrored, scanned and served from internal storage | <a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-model-storage">21.4</a> |
| Federated identity everywhere | Long-lived keys in pipelines and scripts | Workload identity and federation, with an inventory of the few remaining keys | <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-workload-identity">22.1</a>, <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec_22_7">22.7</a> |
| Upgrades as campaigns | Tool or provider changes stuck halfway | Inventory, automated changes, waves and a closing date | <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-deprecations">23.3</a>, <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-moving-600-modules">23.6</a> |



<a id="sec_e_6"></a>

## E.6 Anti-Patterns in Part I — Foundations

<a id="tbl-e-6"></a>



Table E.6: Anti-patterns from Chapters 1–4

| Anti-pattern | What goes wrong, and the remedy | Section |
|:---|:---|:---|
| Engineering as order taking | Engineers build whatever a ticket asks, one resource at a time. | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-craft">1.1</a> |
| Build and forget | A project builds infrastructure carefully and leaves no patching plan, owner or retirement path. | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-lifecycle">1.2</a> |
| Keys on laptops | Engineers keep long-lived cloud keys in configuration files to save time. | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-toolbox">1.3</a> |
| Code beside clicks | Teams adopt infrastructure code but still fix urgent problems in consoles. | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-working-as-code">1.4</a> |
| On-call without ownership | A central operations team carries the pager for clusters it did not build and cannot change. | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-teams">1.5</a> |
| Tuning by folklore | Engineers copy kernel settings from old forums without measuring. | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-linux">2.1</a> |
| Logs that stay on the box | A server fails and is replaced automatically. | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-processes-services-logs">2.2</a> |
| Data on the root volume | An application writes uploads to its own directory on the root volume. | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-storage">2.3</a> |
| Console automation | A team automates a task by recording clicks in a browser tool. | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-cloud-cli-api">2.4</a> |
| The forever key | An engineer’s public key stays on hundreds of servers years after they leave. | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-admin-access">2.5</a> |
| Latest from anywhere | Teams build from public images tagged “latest”. | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-minimal-images">3.1</a> |
| Mutable by habit | A team moves to an image-based host and then installs tools on it by remounting the root file system. | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-image-based-os">3.2</a> |
| Models in every image | A team builds each model version into its serving image. | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-ai-images">3.3</a> |
| Signatures nobody checks | A team signs every image but no cluster verifies signatures. | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-building-signing">3.4</a> |
| Rebuilt but not redeployed | The pipeline rebuilds images weekly, but services deploy only when their code changes. | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-patching-by-rebuilding">3.5</a> |
| Overcommit by default | A platform runs at four virtual CPUs per core because it always has. | <a href="../chapters/ch04-virtualization-in-practice.md#sec-hypervisors">4.1</a> |
| Migration without the ecosystem | A team converts virtual machines to a new hypervisor and then finds that backup, monitoring and security agents do not support it. | <a href="../chapters/ch04-virtualization-in-practice.md#sec-vm-platforms">4.2</a> |
| Isolation assumed | A team runs untrusted code in ordinary containers and calls it a sandbox. | <a href="../chapters/ch04-virtualization-in-practice.md#sec-microvms">4.3</a> |
| The metadata escape | A sandbox blocks the internet but allows link-local addresses. | <a href="../chapters/ch04-virtualization-in-practice.md#sec-agent-sandboxes">4.4</a> |
| The permanent test | A test environment built for one week is still running a year later, with a public address and an old image. | <a href="../chapters/ch04-virtualization-in-practice.md#sec-test-bench">4.5</a> |



<a id="sec_e_7"></a>

## E.7 Anti-Patterns in Part II — Infrastructure as Code

<a id="tbl-e-7"></a>



Table E.7: Anti-patterns from Chapters 5–9

| Anti-pattern | What goes wrong, and the remedy | Section |
|:---|:---|:---|
| The script that creates twice | A provisioning script fails halfway and is run again. | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-declarative-imperative">5.1</a> |
| State in a shared folder | A team keeps state on a network share without locks. | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-state-drift">5.2</a> |
| A tool per team | Each team picks its favourite tool. | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-tools">5.3</a> |
| The mega-stack | One stack holds the network, clusters and databases of every environment. | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-providers-modules">5.4</a> |
| Unpinned providers | A pipeline picks up a new provider version on a Monday. | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-principles">5.5</a> |
| Everyone owns everything | A monorepo has no code owners. | <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-repository-layouts">6.1</a> |
| The fifty-input module | A module exposes every property of every resource it wraps. | <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-module-interfaces">6.2</a> |
| Branch per environment | A team keeps a branch for test and one for production. | <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-environments">6.3</a> |
| The variable default | An engineer sets a database password as the default value of a variable “just for test”. | <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-secrets">6.4</a> |
| The untested deny | A new organization policy is applied to all units at once. | <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-landing-zone-as-code">6.5</a> |
| Failures nobody reads | Configuration runs report failures by email to a shared mailbox. | <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-configuration-management">7.1</a> |
| The image per app | Each team builds its own server image with its software inside. | <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-golden-images">7.2</a> |
| Published untested | An image goes straight from build to every catalogue. | <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-image-pipelines">7.3</a> |
| Repositories that move | An image definition installs packages from live repositories. | <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-os-images-as-code">7.4</a> |
| Immutable except at 2 am | A team runs immutable servers but fixes an incident by logging in and changing a file. | <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-immutable-servers">7.5</a> |
| The legacy wall | A scanner added to old code reports 2,000 findings and blocks every merge. | <a href="../chapters/ch08-testing-infrastructure-code.md#sec-static-analysis">8.1</a> |
| Policies only in the pipeline | All rules run on plans, none at the provider. | <a href="../chapters/ch08-testing-infrastructure-code.md#sec-policy-as-code">8.2</a> |
| Rename, destroy, recreate | A module author renames a resource for clarity. | <a href="../chapters/ch08-testing-infrastructure-code.md#sec-plan-unit-tests">8.3</a> |
| Tests that leak | Integration tests fail halfway and leave databases running in the test account. | <a href="../chapters/ch08-testing-infrastructure-code.md#sec-integration-tests">8.4</a> |
| Findings without owners | Compliance reports go to a central security inbox. | <a href="../chapters/ch08-testing-infrastructure-code.md#sec-drift-compliance">8.5</a> |
| Reconciling the mistake | An engineer merges a manifest that deletes a namespace by mistake. | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-reconciliation">9.1</a> |
| Repository open to all | The GitOps repository allows any developer to push to the main branch. | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops-tools">9.2</a> |
| Promotion by copy and paste | An engineer copies the test folder to production and misses a file that differed on purpose. | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-promotion">9.3</a> |
| The production dependency | Rebuild code pulls images and modules from production registries. | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-rebuilding">9.4</a> |
| The forgotten pause | An engineer pauses reconciliation during an incident and never resumes it. | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-emergency-changes">9.5</a> |



<a id="sec_e_8"></a>

## E.8 Anti-Patterns in Part III — Kubernetes Inside

<a id="tbl-e-8"></a>



Table E.8: Anti-patterns from Chapters 10–13

| Anti-pattern | What goes wrong, and the remedy | Section |
|:---|:---|:---|
| The frozen cluster | A team runs its own control plane with etcd on one machine. | <a href="../chapters/ch10-kubernetes-internals.md#sec-control-plane">10.1</a> |
| Config maps as file stores | A team stores large files in config maps to avoid a volume. etcd grows, backups slow and API calls lag. | <a href="../chapters/ch10-kubernetes-internals.md#sec-etcd-api-server">10.2</a> |
| Stuck finalizers | A team uninstalls an operator before deleting its custom objects. | <a href="../chapters/ch10-kubernetes-internals.md#sec-scheduler-controllers">10.3</a> |
| No room for the kubelet | Nodes are packed to 100 % of their memory with pods. | <a href="../chapters/ch10-kubernetes-internals.md#sec-nodes-runtime">10.4</a> |
| The upgrade cliff | A team postpones upgrades until the provider forces one. | <a href="../chapters/ch10-kubernetes-internals.md#sec-upgrades">10.5</a> |
| Liveness that checks the database | A liveness probe calls an endpoint that queries the database. | <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-workload-resources">11.1</a> |
| Requests from the template | Every service requests one CPU and two gigabytes because the template did. | <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-requests-limits">11.2</a> |
| All in one zone | A service with six replicas lands entirely in one zone after a node pool scale-up. | <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-placement">11.3</a> |
| The metric that disappears | An autoscaler depends on a custom metric from one adapter pod. | <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-pod-autoscaling">11.4</a> |
| Scaling into a quota | A cluster’s autoscaler requests nodes on a peak morning, and the provider refuses because the regional quota is reached. | <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-node-autoscaling">11.5</a> |
| The deleted claim | A team deletes a namespace it believes is a test. | <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-volumes-csi">12.1</a> |
| The snapshot of a busy database | A team protects a database in a cluster with nightly volume snapshots only. | <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-databases-on-k8s">12.2</a> |
| The backup next to the cluster | Volume snapshots stay in the production account. | <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-backing-up-clusters">12.3</a> |
| The region in the manifest | Manifests point at the primary region’s registry and key service. | <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-restoring-clusters">12.4</a> |
| The drill that changed nothing | A team runs a yearly drill, notes six gaps and files the report. | <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-restore-drills">12.5</a> |
| The orphaned operator | A team installs an operator for a trial and leaves. | <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-operators">13.1</a> |
| The namespace that took the database | A team cleans up a namespace in a cluster that manages cloud resources. | <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-cloud-from-k8s">13.2</a> |
| The add-on that blocked the upgrade | A policy engine two major versions behind does not support the new Kubernetes version. | <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-add-ons">13.3</a> |
| The drain that never finished | A node pool replacement stalls for six hours because one service has one replica and a budget of zero disruptions. | <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-fleet-upgrades">13.4</a> |
| The store that came back old | A store cluster is offline for three weeks during a refit. | <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-fleet-operations">13.5</a> |



<a id="sec_e_9"></a>

## E.9 Anti-Patterns in Part IV — Networks in Practice

<a id="tbl-e-9"></a>



Table E.9: Anti-patterns from Chapters 14–18

| Anti-pattern | What goes wrong, and the remedy | Section |
|:---|:---|:---|
| The forgotten specific route | An engineer adds a /24 route to a test firewall and forgets it. | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-addresses-routes">14.1</a> |
| The idle connection that died | A service keeps database connections open in a pool for an hour. | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-transport">14.2</a> |
| ICMP blocked “for security” | A firewall policy drops all ICMP. | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-mtu-nat">14.3</a> |
| The missing intermediate | A load balancer certificate is updated without its intermediate. | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tls">14.4</a> |
| The leaked default | A new site router announces a default route to the hub. | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-routing-protocols">14.5</a> |
| The wrong namespace | An engineer checks routes on a node to explain a pod’s failure and finds nothing wrong. | <a href="../chapters/ch15-linux-and-container-networking.md#sec-namespaces-interfaces">15.1</a> |
| The full tracking table | A busy node handling many short connections fills its connection tracking table. | <a href="../chapters/ch15-linux-and-container-networking.md#sec-nftables">15.2</a> |
| The rule that never matched | An engineer adds an nftables rule to block a source on a node. | <a href="../chapters/ch15-linux-and-container-networking.md#sec-ebpf-path">15.3</a> |
| Out of pod addresses | A cluster’s per-node ranges are small, and new nodes take the last ranges. | <a href="../chapters/ch15-linux-and-container-networking.md#sec-cni">15.4</a> |
| Policies without enforcement | A team writes network policies on a cluster whose plugin ignores them. | <a href="../chapters/ch15-linux-and-container-networking.md#sec-services-policies">15.5</a> |
| The emergency rule that stayed | During an incident, an engineer opens a firewall rule by hand to all addresses. | <a href="../chapters/ch16-networks-as-code.md#sec-cloud-networks-code">16.1</a> |
| The controller edited by hand | The provider’s engineers make urgent changes in the SD-WAN controller’s interface. | <a href="../chapters/ch16-networks-as-code.md#sec-device-automation">16.2</a> |
| Automation on wrong data | A team generates store configurations from a source of truth loaded from old spreadsheets. | <a href="../chapters/ch16-networks-as-code.md#sec-source-of-truth">16.3</a> |
| Half a change | A script sends 40 command lines to a router, and the session drops after line 22. | <a href="../chapters/ch16-networks-as-code.md#sec-model-driven">16.4</a> |
| The lab that had the wrong model | A change passes in the lab, but some stores run a different router model with another software version. | <a href="../chapters/ch16-networks-as-code.md#sec-testing-network-changes">16.5</a> |
| The one-day record | A team plans a migration and forgets the time to live of a key record is one day. | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-running-dns">17.1</a> |
| Retries everywhere | The client, the gateway and the service mesh each retry three times. | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-proxies">17.2</a> |
| The flapping tunnel | A cloud VPN tunnel renegotiates every 55 minutes because lifetimes differ between ends. | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-vpns">17.3</a> |
| Renewed but not reloaded | An agent renews a certificate on time, but the proxy only reads certificates at start. | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-certificates-acme">17.4</a> |
| The root nobody could find | A ten-year internal root nears expiry. | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-internal-pki">17.5</a> |
| Green dashboards, angry users | Device metrics show healthy links, but customers cannot pay. | <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-monitoring-networks">18.1</a> |
| Capture everything, keep everything | A team mirrors all traffic from a subnet for a month. | <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-flows-capture">18.2</a> |
| The fix that hid the cause | An engineer reboots a store router, and payments recover. | <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-method">18.3</a> |
| The traceroute scare | A traceroute shows 100 % loss at one hop, and a team escalates to the carrier. | <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-network-tools">18.4</a> |
| The rule that was not in effect | A team edits a security rule in code and the change applies. | <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-cloud-troubleshooting">18.5</a> |



<a id="sec_e_10"></a>

## E.10 Anti-Patterns in Part V — Diagnosis, AI and Evolution

<a id="tbl-e-10"></a>



Table E.10: Anti-patterns from Chapters 19–23

| Anti-pattern | What goes wrong, and the remedy | Section |
|:---|:---|:---|
| The cause that was a coincidence | Nodes fail just after a monitoring dashboard is changed, and the team blames the dashboard. | <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-diagnostic-method">19.1</a> |
| The label explosion | A team adds a request identifier as a metric label. | <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-signals">19.2</a> |
| Silence mistaken for calm | A collector configuration change fails on one cluster, and its telemetry stops. | <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-collectors">19.3</a> |
| Five tools, no answer | Metrics are in one tool, logs in another, traces in a third, and each names clusters differently. | <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-monitoring-tools">19.4</a> |
| The confident wrong answer | An assistant reads pod restarts and recommends higher memory limits. | <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-ai-diagnosis">19.5</a> |
| The agent with the engineer’s keys | An engineer runs an agent locally with administrator credentials loaded. | <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-agents-write-iac">20.1</a> |
| Approved without the plan | A reviewer reads a clean diff from an agent and approves. | <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-reviewing-agent-changes">20.2</a> |
| The helpful tag | A resource carries a tag with text telling agents to grant a role. | <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-tool-servers">20.3</a> |
| Protection removed to pass | An agent’s task is to fix a failing plan. | <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-guardrails">20.4</a> |
| Counting pull requests | A team celebrates 500 agent pull requests in a month. | <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-measuring">20.5</a> |
| The driver upgrade that stopped inference | A node image update brings a new kernel, and the accelerator driver fails to load. | <a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-accelerator-nodes">21.1</a> |
| Scaled on CPU | A model deployment autoscales on CPU. | <a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-serving-engines">21.2</a> |
| The sandbox with a way out | A sandbox allows calls to the cloud metadata endpoint. | <a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-agent-sandboxes-k8s">21.3</a> |
| The model from the internet | A serving pod downloads weights from a public hub at start. | <a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-model-storage">21.4</a> |
| Committed to the old model | A team commits to a year of large accelerators for a model. | <a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-accelerator-capacity">21.5</a> |
| One account for all | A cluster uses one cloud identity for every pod. | <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-workload-identity">22.1</a> |
| The secret that could not rotate | A partner key is copied into eight systems. | <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-secrets-managers">22.2</a> |
| Any branch to production | A trust policy checks the repository but not the branch. | <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-pipeline-identity">22.3</a> |
| Audit mode forever | A team deploys admission rules in audit mode to avoid breaking teams. | <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-hardening">22.4</a> |
| The two-month freeze | A peak-season freeze blocks all changes, including patches. | <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-patching">22.5</a> |
| The rename that recreated the database | An engineer renames a database resource for clarity. | <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-refactoring">23.1</a> |
| Versions that differ by laptop | Engineers run several tool versions locally. | <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-tool-licence-changes">23.2</a> |
| The provider jump | A team stays on an old provider major version for two years. | <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-deprecations">23.3</a> |
| Deleted on a guess | A server with no traffic for 30 days is deleted. | <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-retiring">23.4</a> |
| Twelve versions of one module | A network module is used at twelve versions across sixty repositories. | <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-codebase-health">23.5</a> |

---

← [Appendix D — Infrastructure Engineering Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →
