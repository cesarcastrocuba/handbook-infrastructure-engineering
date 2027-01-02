← [Appendix B — Infrastructure Engineering Artifact Templates](appendix-b-artifact-templates.md) · [Contents](../../README.md) · [Appendix D — Infrastructure Engineering Review Checklist](appendix-d-review-checklist.md) →

<a id="sec_app_c"></a>

# Appendix C — Reference Models and Viewpoints

This appendix collects the models that the chapters use, in compact form. Each model is a way of looking at infrastructure that has proved useful in engineering decisions. None is a standard. Adapt the names to the enterprise, but keep the distinctions, because each distinction prevents a known mistake.

<a id="sec_c_1"></a>

## C.1 A Metamodel for Infrastructure as Code

<a id="tbl-c-1"></a>



Table C.1: Metamodel for infrastructure as code

| Element | Definition | Related to |
|:---|:---|:---|
| Module | A reusable piece of infrastructure code with a version | Stacks, owners, tests |
| Stack | Infrastructure code applied together, with its own state | Modules, environment, pipeline |
| State | The record linking code to real resources | Stack, backend, locks |
| Environment | A set of stacks for one stage, such as test or production | Accounts, promotion |
| Pipeline | The automated path that plans and applies changes | Identity, policies, approvals |
| Policy | A rule checked on plans, organizations or admission | Pipeline, exceptions |
| Image | A built server or container base | Pipeline, signature, consumers |
| Desired state | What Git says should run | Agents, drift reports |



<a id="sec_c_2"></a>

## C.2 Layers of a Cluster

<a id="tbl-c-2"></a>



Table C.2: Layers of a Kubernetes cluster and where the book covers them

| Layer | Contents | Chapter |
|:---|:---|:---|
| Control plane | API server, etcd, scheduler, controllers | <a href="../chapters/ch10-kubernetes-internals.md#sec-k8s-internals">10</a> |
| Nodes | Kubelet, runtime, kernel, agents | <a href="../chapters/ch10-kubernetes-internals.md#sec-k8s-internals">10</a>, <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-diagnosing-infrastructure">19</a> |
| Networking | Network plugin, DNS, gateway, policies | <a href="../chapters/ch15-linux-and-container-networking.md#sec-linux-container-networking">15</a>, <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">17</a> |
| Storage | Drivers, storage classes, snapshots | <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-k8s-storage-backup">12</a> |
| Security | Admission, certificates, secrets | <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-extending-clusters">13</a>, <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">22</a> |
| Observability | Collectors, metrics, events | <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-diagnosing-infrastructure">19</a> |
| Delivery | GitOps agent, autoscalers | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops">9</a>, <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-workloads-scheduling">11</a> |



<a id="sec_c_3"></a>

## C.3 The Change Path

<a id="tbl-c-3"></a>



Table C.3: Stages of an infrastructure change

| Stage | Checks | Chapter |
|:---|:---|:---|
| Write | Agent instructions, module standards | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-iac-foundations">5</a>, <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">20</a> |
| Pull request | Format, lint, security scan, secret scan | <a href="../chapters/ch08-testing-infrastructure-code.md#sec-testing-iac">8</a> |
| Plan | Plan summary, plan policies, destroyed resources | <a href="../chapters/ch08-testing-infrastructure-code.md#sec-testing-iac">8</a>, <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">20</a> |
| Review | Code owners, second review where needed | <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-modules-environments">6</a>, <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">20</a> |
| Apply | Federated identity, protected branches | <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">22</a> |
| Rings | Sandbox, non-production, production, edge waves | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops">9</a>, <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-extending-clusters">13</a>, <a href="../chapters/ch16-networks-as-code.md#sec-networks-as-code">16</a> |
| Verify | Drift, health checks, post-change tests | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops">9</a>, <a href="../chapters/ch16-networks-as-code.md#sec-networks-as-code">16</a> |



<a id="sec_c_4"></a>

## C.4 The Network Stack in Practice

<a id="tbl-c-4"></a>



Table C.4: Layers of the network stack and what to check at each

| Layer | What to check | Chapter |
|:---|:---|:---|
| Link and tunnel | Errors, MTU, tunnel state | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a>, <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">17</a> |
| IP and routing | Addresses, routes, BGP sessions | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a> |
| Transport | Loss, retransmissions, timeouts, NAT ports | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a> |
| Node and container | Namespaces, filter rules, eBPF programs | <a href="../chapters/ch15-linux-and-container-networking.md#sec-linux-container-networking">15</a> |
| Names and certificates | DNS answers, time to live, chains | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">17</a> |
| Application path | Proxies, health checks, retries | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">17</a> |



<a id="sec_c_5"></a>

## C.5 Seams with the Sibling Books

<a id="tbl-c-5"></a>



Table C.5: Where the three books of the series meet

| Topic | Enterprise Cloud Strategy Handbook | Cloud and Network Architecture Handbook | This book |
|:---|:---|:---|:---|
| Providers and placement | Chooses providers, sets placement rules | Applies them per component | Builds accounts and resources |
| Landing zones | Designs the hierarchy and guardrails | Designs within them, asks for exceptions | Builds them as code, vends accounts |
| Networks | Sets hubs, interconnects, addressing standards | Designs the solution’s networks and paths | Configures, automates and troubleshoots them |
| Kubernetes | Sets the platform direction | Designs clusters and their use | Builds, upgrades and operates clusters |
| Images | Sets the base image policy | Chooses runtimes per workload | Builds, signs and rebuilds images |
| Resilience | Sets tiers and the vault | Designs and tests recovery per solution | Automates backups, restores and rebuilds |
| AI | Sets model access and accelerator strategy | Designs model infrastructure and sandboxes | Runs serving, sandboxes and agents in pipelines |
| Security | Organization identity and guardrails | Roles, exposure, keys and agent actions | Workload identity, secrets, hardening and policy as code |

---

← [Appendix B — Infrastructure Engineering Artifact Templates](appendix-b-artifact-templates.md) · [Contents](../../README.md) · [Appendix D — Infrastructure Engineering Review Checklist](appendix-d-review-checklist.md) →
