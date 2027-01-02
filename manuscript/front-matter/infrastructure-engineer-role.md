← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Infrastructure Engineering Foundations](../chapters/ch01-infrastructure-engineering-foundations.md) →

<a id="sec_the_infrastructure_engineer_role"></a>

# The Infrastructure Engineer Role

Infrastructure engineers are often described by their tools: a cloud provider, an infrastructure code tool, a cluster distribution, a router brand. The tools change every few years. The work stays: building infrastructure from code, keeping it current, and finding and fixing faults. It also means making the next change easier than the last.

This section describes what the role builds, how it works with others and what it takes. It does not describe a job title. Platform engineers, cloud engineers, systems administrators, network engineers and site reliability engineers all carry parts of it. In small organizations one team carries all of it; in large ones, product teams share it, as <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-foundations">Chapter 1</a> describes.

<a id="B_sec_responsibilities_and_ac_a736152e9d"></a>

## Responsibilities and Accountabilities

<div class="rc2-list-group">

1.  **Administration and images.** Administer Linux and cloud estates, build base images and run virtualization and sandboxes (Chapters <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-foundations">1</a>–<a href="../chapters/ch04-virtualization-in-practice.md#sec-virtualization">4</a>).
2.  **Infrastructure as code.** Describe, test and deliver infrastructure from code, with modules, environments, configuration management and GitOps (Chapters <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-iac-foundations">5</a>–<a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops">9</a>).
3.  **Clusters.** Run Kubernetes clusters and fleets: workloads, autoscaling, storage, restores, add-ons and upgrades (Chapters <a href="../chapters/ch10-kubernetes-internals.md#sec-k8s-internals">10</a>–<a href="../chapters/ch13-extending-and-operating-clusters.md#sec-extending-clusters">13</a>).
4.  **Networks.** Engineer and troubleshoot networks: protocols, container networking, networks as code, DNS, proxies, tunnels and certificates (Chapters <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a>–<a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-network-troubleshooting">18</a>).
5.  **Diagnosis and AI.** Diagnose infrastructure, use assistants and agents safely and provide infrastructure for models and agents (Chapters <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-diagnosing-infrastructure">19</a>–<a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-self-hosted-ai-infrastructure">21</a>).
6.  **Security and evolution.** Make identity, secrets, hardening and patching real, and keep the codebase current (Chapters <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">22</a> and <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-evolving-infrastructure-code">23</a>).

</div>

The infrastructure engineer is accountable for infrastructure that matches its code, can be rebuilt, and changes only through reviewed pipelines. The cloud and network architect is accountable for the design decisions. Security is accountable for the acceptance of risks. Service owners are accountable for their services. None of these can be delegated to a tool or to an agent.

<a id="B_sec_what_the_role_decides_a_52b6d0b998"></a>

## What the Role Decides and What It Does Not

<a id="tbl-0-7"></a>



Table 0.7: What the infrastructure engineer decides, and with whom

| Question | The infrastructure engineer | Others |
|:---|:---|:---|
| How is a module, stack or pipeline written and tested? | Decides | Architects review against the design |
| Which tool versions, providers and add-ons run? | Decides within the approved tools | Enterprise approves tools and licences |
| How are clusters upgraded and in which rings? | Decides and runs | Service owners agree windows |
| How is a network change tested and rolled out? | Decides and runs | Network architect sets the design; security approves exposure |
| Which rights do pipelines, workloads and agents get? | Implements least privilege from templates | Security approves templates and exceptions |
| Which compute, storage and network design does a solution use? | Advises from operations | The cloud and network architect decides |
| Which provider and landing zone design? | Builds them in code | The enterprise strategy decides |



<a id="B_sec_working_with_other_peop_8c03910514"></a>

## Working with Other People

<a id="tbl-0-8"></a>



Table 0.8: Typical allocation of activities (R responsible, A accountable, C consulted, I informed)

| Activity | Infrastructure engineer | Architects | Service teams | Security |
|:---|:---|:---|:---|:---|
| Modules, stacks and pipelines | A/R | C | C | C |
| Base images and patching | A/R | I | C | C |
| Cluster operations and upgrades | A/R | I | C | I |
| Network changes and troubleshooting | A/R | C | I | C |
| Restore drills | R | C | A | C |
| Identity and secrets implementation | R | C | C | A |
| Agents in infrastructure pipelines | R | C | I | A |



**Service teams** use the clusters, networks and pipelines. They need fast, predictable changes and clear answers when something fails. The engineer gives them standard paths and removes tickets wherever code can replace them.

**Cloud and network architects**, described in the *Cloud and Network Architecture Handbook*, design solutions. Engineers return what designs miss in practice: limits, upgrade pain and operating cost.

**Security engineers**, described in the *Security Architecture Handbook* and the *Secure Software Delivery Handbook*, set controls. Engineers turn them into images, policies, identities and pipelines that enforce them by default.

**Cloud strategists**, described in the *Enterprise Cloud Strategy Handbook*, set providers, landing zones and standards. Engineers build them and report what the standards did not foresee.

**Providers and service partners** run parts of the estate, such as managed services or store networks. Engineers drive them through code and APIs and keep the intent in their own repositories.

<a id="B_sec_competencies_and_career_2ede6254e2"></a>

## Competencies and Career Paths

- **Linux and networks.** Reading processes, logs, routes and packets without a graphical tool.
- **Code.** Writing infrastructure code, scripts and tests that others can review and reuse.
- **Systems thinking.** Seeing how a change in one module, image or route spreads through the estate.
- **Diagnosis.** Following a method under pressure and proving causes before fixing.
- **Automation judgement.** Knowing what to automate first, and when a pipeline or a person is the safer path.
- **Security habits.** No standing keys, least privilege and patching as routine.
- **Writing.** Runbooks, module documentation and incident records that the next engineer, or an agent, can follow.

<a id="tbl-0-9"></a>



Table 0.9: Paths into the role

| Origin | Brings | Usually needs to develop |
|:---|:---|:---|
| Systems administration | Linux, troubleshooting, operations | Code, reviews, pipelines |
| Network engineering | Protocols, devices, troubleshooting | Automation, cloud networks, Kubernetes |
| Software development | Code, tests, version control | Operating systems, networks, failure modes |
| Site reliability engineering | Operations, observability, incidents | Infrastructure code at scale, networks |
| Cloud support or consulting | Breadth of services | Depth in Linux, networks and code |



<a id="B_sec_anti_patterns_manuscrip_620f4a5980"></a>

## Anti-Patterns

- **The console hero.** Fixes production by hand and never writes the change back to code.
- **The tool collector.** Adds a new tool for every problem and leaves the old ones running.
- **The upgrade avoider.** Postpones upgrades until a provider forces a cliff.
- **The ticket machine.** Answers requests one ticket at a time instead of building self-service.
- **The keyholder.** Keeps long-lived keys “just in case” on laptops and runners.
- **The restart artist.** Restarts systems until faults go away and records no cause.
- **The unattended agent.** Lets an agent apply changes that no person reviewed.

The role is rewarding because its results are visible every day: a faster change, a quieter on-call, a clean restore. It is demanding for the same reason.

---

← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Infrastructure Engineering Foundations](../chapters/ch01-infrastructure-engineering-foundations.md) →
