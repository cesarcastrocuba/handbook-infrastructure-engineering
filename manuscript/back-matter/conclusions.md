← [23. Evolving Infrastructure Code](../chapters/ch23-evolving-infrastructure-code.md) · [Contents](../../README.md) · [Appendix A — Worked Engineering Cases on the Reference Scenario](../appendices/appendix-a-worked-solution-cases.md) →

<a id="sec_conclusions"></a>

# Conclusions

This handbook has followed infrastructure from the first administrator session to the retirement of old code. Its chapters describe many tools and techniques, but a few principles recur in all of them.

<a id="B_sec_principles_manuscript_b_a699c999e1"></a>

## Principles

1.  **Code is the source of truth.** Infrastructure, configuration, networks and clusters are described in code. Hand changes are written back or removed (Chapters <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-iac-foundations">5</a>, <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops">9</a> and <a href="../chapters/ch16-networks-as-code.md#sec-networks-as-code">16</a>).
2.  **The pipeline is the only writer.** People and agents propose changes; reviewed pipelines with short-lived credentials apply them (Chapters <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-modules-environments">6</a>, <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">20</a> and <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">22</a>).
3.  **Rebuild rather than repair.** Servers, nodes and images are replaced from code, and patching means rebuilding (Chapters <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-base-images">3</a>, <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-config-images">7</a> and <a href="../chapters/ch10-kubernetes-internals.md#sec-k8s-internals">10</a>).
4.  **Test before production.** Plans, policies, labs and rings catch changes before they reach production (Chapters <a href="../chapters/ch08-testing-infrastructure-code.md#sec-testing-iac">8</a>, <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-extending-clusters">13</a> and <a href="../chapters/ch16-networks-as-code.md#sec-networks-as-code">16</a>).
5.  **Know the machine underneath.** Kernels, namespaces, control planes and packets explain most faults that tools hide (Chapters <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-linux-cloud-admin">2</a>, <a href="../chapters/ch10-kubernetes-internals.md#sec-k8s-internals">10</a>, <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a> and <a href="../chapters/ch15-linux-and-container-networking.md#sec-linux-container-networking">15</a>).
6.  **Restores are proved, not assumed.** Backups count only after a restore into a fresh cluster in another region (<a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-k8s-storage-backup">Chapter 12</a>).
7.  **Measure the signals that matter.** Utilization, saturation, errors and user-facing tests, with common context and alerts on missing data (Chapters <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-network-troubleshooting">18</a> and <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-diagnosing-infrastructure">19</a>).
8.  **Find the cause before the fix.** A method, a change timeline and comparisons find causes; restarts only hide them (Chapters <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-network-troubleshooting">18</a> and <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-diagnosing-infrastructure">19</a>).
9.  **Agents work inside guardrails.** Agents run in sandboxes, read through audited tools and never hold apply rights (Chapters <a href="../chapters/ch04-virtualization-in-practice.md#sec-virtualization">4</a>, <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">20</a> and <a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-self-hosted-ai-infrastructure">21</a>).
10. **No standing keys.** Workloads, pipelines and people use federated, short-lived credentials; secrets that remain live in a manager (<a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">Chapter 22</a>).
11. **Small, steady upgrades.** Tools, providers, clusters and certificates are kept current in small steps, before a deadline forces a cliff (Chapters <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-extending-clusters">13</a>, <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">17</a> and <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-evolving-infrastructure-code">23</a>).

<a id="B_sec_what_the_reference_reta_8fe2994034"></a>

## What the Reference Retailer Learned

The retailer’s infrastructure group appeared in every chapter. In year 1 about 40 % of its cloud resources had been made by hand. Changes went through tickets, and toil took about 55 % of engineers’ time. Its first test environment rebuild took two days and fourteen manual steps. A monthly failover test showed that large files could not cross the stores’ backup links. A reporting tool slowed a production API server for an hour. An autoscaler froze for 35 minutes on the busiest morning of the month. Each failure led to a rule.

By year 3 about 97 % of resources came from about 600 modules in code. The test environment was rebuilt every month in two hours. All 228 clusters were upgraded in ten weeks. Store network changes took a working day instead of six. Expired certificates caused no outages, no human access keys remained, and an agent drafted most of the module changes for a new tool version. None of this came from one project. It came from small changes that were tested, measured and kept.

<a id="B_sec_where_to_go_next_manusc_216014c89f"></a>

## Where to Go Next

Readers who set the enterprise direction for providers, landing zones and standards continue with the *Enterprise Cloud Strategy Handbook*. Readers who design the infrastructure of solutions continue with the *Cloud and Network Architecture Handbook*. The *Secure Software Delivery Handbook* goes deeper on the security of pipelines and infrastructure code. The security, data and AI books cover the controls, stores and models that run on this infrastructure.

---

← [23. Evolving Infrastructure Code](../chapters/ch23-evolving-infrastructure-code.md) · [Contents](../../README.md) · [Appendix A — Worked Engineering Cases on the Reference Scenario](../appendices/appendix-a-worked-solution-cases.md) →
