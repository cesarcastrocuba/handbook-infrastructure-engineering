← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Infrastructure Engineering Artifact Templates](appendix-b-artifact-templates.md) →

<a id="sec_app_a"></a>

# Appendix A — Worked Engineering Cases on the Reference Scenario

The chapters develop the reference retailer’s infrastructure one change at a time. This appendix assembles those steps. <a href="#sec_a_1">A.1</a> describes the teams. <a href="#sec_a_2">A.2</a> shows the infrastructure before and after the three years of the cases. A.3 groups the failures, A.4 lists the canonical facts and A.5 indexes the cases by chapter.

All figures are illustrative. They describe a fictitious company and are not benchmarks.

<a id="sec_a_1"></a>

## A.1 The Teams

**Context.** The reference retailer is the fictitious, mid-size omnichannel retailer of the companion series. In year 0 its infrastructure staff worked in three groups, servers, network and cloud, and took requests by ticket. In year 1 they became five product teams and a server operations team, about 48 engineers in all, as <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-foundations">Chapter 1</a> describes.

<a id="tbl-a-1"></a>



Table A.1: Teams in the cases

| Team | Engineers | Responsible for | Appears above all in |
|:---|:---|:---|:---|
| Cloud foundation | 8 | Landing zones, account vending, infrastructure modules, identity in code | Chapters <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-iac-foundations">5</a>, <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-modules-environments">6</a>, <a href="../chapters/ch08-testing-infrastructure-code.md#sec-testing-iac">8</a>, <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">22</a> and <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-evolving-infrastructure-code">23</a> |
| Kubernetes platform | 6 | Shared clusters, GitOps, add-ons, sandbox service | Chapters <a href="../chapters/ch04-virtualization-in-practice.md#sec-virtualization">4</a>, <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops">9</a>–13 and 20 |
| Network | 12 | Hubs, store networks, DNS, tunnels; certificate automation with the platform team | Chapters <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a>–<a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-network-troubleshooting">18</a> |
| Store and edge | 10 | Store clusters, store servers, edge images | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-foundations">Chapter 1</a>; store waves with the Kubernetes platform team (<a href="../chapters/ch13-extending-and-operating-clusters.md#sec-extending-clusters">Chapter 13</a>) |
| Observability and tooling | 6 | Collectors, images, pipelines, diagnosis tools; certificate renewal, first automated in year 1 and completed with the network team in <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">Chapter 17</a> | Chapters <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-base-images">3</a>, <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-config-images">7</a> and <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-diagnosing-infrastructure">19</a> |
| Server operations | 6 | Data centre and colocation servers, virtualization | Chapters <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-linux-cloud-admin">2</a>, <a href="../chapters/ch04-virtualization-in-practice.md#sec-virtualization">4</a> and <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-config-images">7</a> |



<a id="sec_a_2"></a>

## A.2 The Infrastructure before and after

<a id="tbl-a-2"></a>



Table A.2: The retailer’s infrastructure in year 0–1 and in year 3

| Aspect | Year 0–1 | Year 3 |
|:---|:---|:---|
| Cloud resources from code | About 60 % | About 97 %, from about 600 modules |
| Administrative access | Four bastions, about 2,300 SSH keys | Managed sessions and 8-hour SSH certificates; bastions retired in month 16 |
| Base images | 41 container and 17 server images | 6 container bases and 4 server images, rebuilt weekly |
| Account vending | Two to three weeks, four tickets | From a pull request: within an hour for non-production, within a day for production after security review |
| Test environment rebuild | About two days, 14 manual steps (month 14) | Two hours, no manual steps, every month |
| Cluster upgrades | Two minor versions behind; about 400 engineer-hours | 228 clusters in ten weeks; about 60 engineer-hours |
| Store network changes | Six working days by ticket | One working day by pull request |
| Certificates | About 35 % renewed by hand; two expiry outages | About 4 % by hand (appliances); no expiry outages |
| Long-lived cloud keys | 380 | 6, each with an owner and a rotation date |
| Infrastructure change failure rate | About 14 % | About 5 % |



<a id="sec_a_3"></a>

## A.3 The Failures Together

<a id="tbl-a-3"></a>



Table A.3: The failures of the worked examples by group (chapter numbers in brackets)

| Group | Failures | Lesson |
|:---|:---|:---|
| Changes without a full test path | Image tests used a pre-configured network (7); template passed the lab but not an older router (16); new node image with a leaking agent (19) | Test on the real provisioning path and every model in the field, then roll out in rings |
| Hidden dependencies | Add-ons pulled from the production registry (9); secrets key held in one region (12); a monitoring agent’s own filter rules (15); a quarterly job on a forgotten server (22); an old runner pool (23) | Inventory what systems really use, and rehearse in other regions and on fresh builds |
| Limits and capacity | API server flooded by list requests (10); store disks full of old images (13); backup link MTU below the tunnel setting (14); fibre filled by a camera upload (18) | Measure saturation and limits, and protect critical traffic and controllers |
| Single points in automation | One metrics adapter replica froze autoscaling (11); concurrent runs read the same free range (6); removing a hand-set value believed to be the default lengthened DNS times to live (5) | Run supporting components redundantly and make shared resources atomic |
| Agents and defaults | Sandbox reached the metadata endpoint (4); a module option defaulted to public (8); an agent removed deletion protection (20); weights downloaded from a public hub at start (21) | Block by policy what must never happen, and keep agents and defaults inside guardrails |
| People and process | A change whose rollback nobody on call could run broke registry access (1); an operating system update stopped the session agent on 60 servers (2); a rebuilt image without a shell (3); a pinned intermediate certificate at a partner (17) | Keep break-glass paths tested, add start-up tests and tell partners before rotations |



<a id="sec_a_4"></a>

## A.4 Canonical Facts

<a id="tbl-a-4"></a>



Table A.4: Canonical facts of the reference scenario in this book

| Fact | Value | Chapters |
|:---|:---|:---|
| Infrastructure group | About 48 engineers in five product teams and server operations | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-foundations">1</a> |
| Toil | About 55 % of time in year 1; about 30 % in year 3, capped at half | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-foundations">1</a> |
| Cloud resources from code | About 90 % at the end of year 2; about 97 % in year 3 | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-iac-foundations">5</a> |
| Module library | About 600 modules; about 70 used by more than five teams | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-iac-foundations">5</a>, <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-evolving-infrastructure-code">23</a> |
| Accounts | 31 hand-built in year 0; 42 at the end of wave 1 (year 0); 88 in May 2027; about 120 by year 3 | <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-modules-environments">6</a> |
| Data centre servers | About 1,190 (980 virtual machines and 210 physical); data centre closed in month 30 | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-linux-cloud-admin">2</a>, <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-evolving-infrastructure-code">23</a> |
| Base images | 6 container bases and 4 server images rebuilt weekly, 48-hour emergency path | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-base-images">3</a>, <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-config-images">7</a>, <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">22</a> |
| Sandbox service | MicroVM per task, start in about 1.5 seconds; about 4,000 sandboxes a working day in year 3 | <a href="../chapters/ch04-virtualization-in-practice.md#sec-virtualization">4</a> |
| Clusters | Four shared and two dedicated (<a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops">Chapter 9</a>); two sandbox clusters for upgrade tests (<a href="../chapters/ch13-extending-and-operating-clusters.md#sec-extending-clusters">Chapter 13</a>); 220 store clusters of one node, two in the 12 largest stores | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops">9</a>, <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-extending-clusters">13</a> |
| Shared clusters | About 180 services from nine of the 14 delivery teams in year 2 | <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-workloads-scheduling">11</a> |
| Restore drills | Regional restore 7 h 10 min in month 22; 2 h 40 min in month 25, against 4 hours | <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-k8s-storage-backup">12</a> |
| Store network | One /22 per store; fibre or broadband with 5G backup, IPsec to two colocation hubs; 40 stores in year 1, all by the end of year 2 | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a>, <a href="../chapters/ch16-networks-as-code.md#sec-networks-as-code">16</a> |
| Certificates | About 1,650 in month 30; internal lifetime 90 days; mesh workload certificates 24 hours | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">17</a> |
| Agents in pipelines | About 1,100 pull requests in six months, about 78 % merged without major rework | <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">20</a> |
| Self-hosted translation model | About 1.8 million texts a month; cost about 45 % of the catalogue model | <a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-self-hosted-ai-infrastructure">21</a> |
| Long-lived keys | 380 in year 1; none for people by month 6; 6 machine keys in year 3 | <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">22</a> |



<a id="sec_a_5"></a>

## A.5 Index of Cases by Chapter

<a id="tbl-a-5"></a>



Table A.5: Worked examples and their failures by chapter

| Chapter | Worked example | Failure |
|:---|:---|:---|
| <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-foundations">1</a> | The infrastructure team of the retailer | A store network change cut edge clusters off their registry in the 12 pilot stores |
| <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-linux-cloud-admin">2</a> | Replacing SSH keys with managed sessions | A session agent broke on 60 servers after an operating system update |
| <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-base-images">3</a> | Rebuilding the container base images weekly | A rebuilt image without a shell stopped a nightly report |
| <a href="../chapters/ch04-virtualization-in-practice.md#sec-virtualization">4</a> | A microVM sandbox for coding agents | A security test reached the metadata endpoint from a sandbox |
| <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-iac-foundations">5</a> | From click operations to code | Removing a hand-set value raised 220 DNS times to live to an hour |
| <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-modules-environments">6</a> | Vending a new account from a pull request | Two concurrent runs gave accounts overlapping address ranges |
| <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-config-images">7</a> | One pipeline for server and container images | New colocation servers booted without hostname or network |
| <a href="../chapters/ch08-testing-infrastructure-code.md#sec-testing-iac">8</a> | A policy that stopped a public bucket | A module option defaulted to public storage in 12 stacks |
| <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops">9</a> | Rebuilding the test environment in two hours | Two add-ons pulled images from the production registry |
| <a href="../chapters/ch10-kubernetes-internals.md#sec-k8s-internals">10</a> | Diagnosing a slow API server | A reporting tool listed every pod every 30 seconds |
| <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-workloads-scheduling">11</a> | Peak day autoscaling that did not scale | The single metrics adapter replica froze scaling for 35 minutes |
| <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-k8s-storage-backup">12</a> | Restoring a cluster into another region | Secrets could not be decrypted in the second region |
| <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-extending-clusters">13</a> | Upgrading the fleet in one quarter | Three stores failed with disks full of old images |
| <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a> | The packets that were too large | Blocked ICMP hid a smaller MTU on the backup links |
| <a href="../chapters/ch15-linux-and-container-networking.md#sec-linux-container-networking">15</a> | Moving clusters to an eBPF network plugin | A monitoring agent’s own rules intercepted pod traffic |
| <a href="../chapters/ch16-networks-as-code.md#sec-networks-as-code">16</a> | Store network changes through pull requests | Payment latency rose on an older router model |
| <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">17</a> | Certificates that renew themselves | A partner had pinned the old intermediate certificate |
| <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-network-troubleshooting">18</a> | The store that lost its payments at noon | A camera upload filled the link; payments sat in the default class |
| <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-diagnosing-infrastructure">19</a> | A node pool that kept restarting | A security agent in a new node image leaked kernel memory |
| <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">20</a> | An agent in the infrastructure pipeline | An agent removed deletion protection and a queue was replaced |
| <a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-self-hosted-ai-infrastructure">21</a> | Serving an open-weight model in the retailer’s cloud | Weights downloaded from a public hub at each start |
| <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">22</a> | Removing 380 long-lived keys | A disabled key stopped a quarterly supplier job |
| <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-evolving-infrastructure-code">23</a> | Moving 600 modules to a new tool version | An old runner pool could not read the new state |

---

← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Infrastructure Engineering Artifact Templates](appendix-b-artifact-templates.md) →
