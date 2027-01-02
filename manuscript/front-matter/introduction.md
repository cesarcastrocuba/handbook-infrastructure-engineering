← [Document Control](document-control.md) · [Contents](../../README.md) · [The Infrastructure Engineer Role](infrastructure-engineer-role.md) →

<a id="sec_introduction"></a>

# Introduction

<a id="B_sec_purpose_manuscript_fron_1248837e54"></a>

## Purpose

This handbook is a practitioner reference for building and running infrastructure as code: servers and images, clusters, networks and the pipelines that change them. Enterprise strategy decides providers, landing zones and standards. Solution architecture decides what each system needs. Engineers then have to build it, keep it current and repair it when it breaks.

The decisions in this book are engineering decisions. How are administrators given access without keys on laptops? How are images rebuilt and patched? How are modules, environments and repositories laid out? How is a change to a store network tested before it reaches 220 stores? Why does the API server slow down, and why did autoscaling not scale? How do packets get lost in a tunnel? What may an agent change in an infrastructure repository? This book gives each of these decisions a method, a vocabulary and a worked example.

<a id="B_sec_objectives_manuscript_f_303ac823e6"></a>

## Objectives

The handbook aims to help infrastructure, platform and network engineers:

<div class="rc2-list-group">

1.  Administer Linux and cloud estates, build base images and run virtualization and sandboxes.
2.  Describe infrastructure as code with modules, environments, configuration management, tests and GitOps.
3.  Understand Kubernetes from the inside and run workloads, storage, add-ons and fleets.
4.  Engineer networks: protocols, Linux and container networking, networks as code, DNS, proxies, VPNs and certificates.
5.  Diagnose infrastructure, use AI assistants and agents safely, host models, harden systems and keep the codebase current.

</div>

<a id="B_sec_scope_manuscript_front__4f6f16a613"></a>

## Scope

**In scope.** Linux and cloud administration, base images, virtualization and microVMs. Infrastructure as code, modules, environments and repositories, landing zones as code, configuration management and image pipelines, testing and policy as code, GitOps. Kubernetes internals, workloads and autoscaling, storage, backup and restore, operators, add-ons and fleet upgrades. TCP/IP, Linux and container networking, eBPF, networks as code, DNS, proxies, VPNs, certificates, network monitoring and troubleshooting. Diagnosis and telemetry collection, AI-assisted engineering, infrastructure for self-hosted models and agents, identity, secrets, hardening and patching, and the evolution of infrastructure code.

**Out of scope.** Provider selection, contracts, landing zone design and enterprise standards, which the *Enterprise Cloud Strategy Handbook* covers. The infrastructure design of solutions, which the *Cloud and Network Architecture Handbook* covers. Security architecture and controls in depth, which the *Security Architecture Handbook* describes, with [Chapter 12](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture) on cloud security. The security of infrastructure code and pipelines, which the *Secure Software Delivery Handbook* covers in [Chapter 16](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch16-infrastructure-as-code-security.md#sec-iac-security) and [Chapter 15](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd). Internal developer platforms, daily operations and site reliability practice in depth belong to a later series on platforms. Product manuals are also excluded, since they age faster than a book. Windows Server administration in depth is out of scope: Windows servers appear where they share access, images and patching with Linux (Chapters <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-linux-cloud-admin">2</a> and <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-config-images">7</a>).

<a id="B_sec_infrastructure_engineer_8fc58e9f5a"></a>

## Infrastructure Engineering and the Five Series

This handbook is the third book of the cloud and infrastructure series. The architecture trilogy decides what an organization builds. The security trilogy protects it. The AI trilogy covers software that contains models or is written with them. The data trilogy covers the data that all of them depend on. This series covers the ground they all run on, with the same descent from the enterprise through the solution to the code.

<a id="tbl-0-3"></a>



Table 0.3: The three books of the cloud and infrastructure series

|  | Enterprise cloud strategy | Cloud and network architecture | Infrastructure engineering (this book) |
|:---|:---|:---|:---|
| Question | From whom, where and under which rules does the enterprise run its technology? | Which compute, storage and networks meet one solution’s needs? | How are servers, clusters and networks built and run as code? |
| Time horizon | Years | Months to years | Days to months |
| Typical artifacts | Strategy, placement policy, provider contracts, landing zone design, exit plans | Solution infrastructure designs, network designs, recovery designs | Modules, pipelines, cluster configuration, runbooks |
| Primary readers | Cloud strategists, enterprise architects, infrastructure and network leaders | Cloud, network and solution architects | Platform, cloud, systems and network engineers |



The books meet at seams. The *Enterprise Cloud Strategy Handbook* sets the providers, the landing zone design, the network standards and the image policy. The *Cloud and Network Architecture Handbook* applies them to each solution. This book builds both in code and keeps them running. <a href="../appendices/appendix-c-reference-models-and-viewpoints.md#sec_app_c">Appendix C</a> lists the seams.

The series also goes deeper than the earlier books. The *Solutions Architecture Handbook* gives infrastructure one chapter, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12), and the *Secure Software Delivery Handbook* treats infrastructure code from the security side in [Chapter 16](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch16-infrastructure-as-code-security.md#sec-iac-security). This book treats each engineering topic in a chapter of its own and links back to them.

<a id="B_sec_audience_and_prerequisi_3d2fd5ef43"></a>

## Audience and Prerequisites

The primary readers are platform engineers, cloud engineers, systems administrators and network engineers. Site reliability engineers use the parts on Kubernetes and diagnosis. Security engineers use the chapters on images, policy and identity. AI platform engineers use the chapters on agents and self-hosted models.

<a id="tbl-0-4"></a>



Table 0.4: The handbook as a reference for each role and reader

| Profile | What they use the handbook for | Start with |
|:---|:---|:---|
| Cloud engineer | Administration, infrastructure code, landing zones as code | The role; Chapters <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-foundations">1</a>, <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-linux-cloud-admin">2</a>, <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-iac-foundations">5</a> and <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-modules-environments">6</a> |
| Systems administrator | Linux, images, virtualization, configuration management | Chapters <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-linux-cloud-admin">2</a>–<a href="../chapters/ch04-virtualization-in-practice.md#sec-virtualization">4</a> and <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-config-images">7</a> |
| Platform engineer | Kubernetes, GitOps, add-ons, fleets | Chapters <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops">9</a>–<a href="../chapters/ch13-extending-and-operating-clusters.md#sec-extending-clusters">13</a> |
| Network engineer | Protocols, container networking, networks as code, troubleshooting | Chapters <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a>–<a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-network-troubleshooting">18</a> |
| Site reliability engineer | Autoscaling, restores, diagnosis | Chapters <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-workloads-scheduling">11</a>, <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-k8s-storage-backup">12</a> and <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-diagnosing-infrastructure">19</a> |
| Security engineer | Images, policy as code, identity, hardening | Chapters <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-base-images">3</a>, <a href="../chapters/ch08-testing-infrastructure-code.md#sec-testing-iac">8</a> and <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">22</a> |
| AI platform engineer | Agents in pipelines, sandboxes, model serving | Chapters <a href="../chapters/ch04-virtualization-in-practice.md#sec-virtualization">4</a>, <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">20</a> and <a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-self-hosted-ai-infrastructure">21</a> |
| Engineering lead | Teams, repositories, codebase health | Chapters <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-foundations">1</a>, <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-modules-environments">6</a> and <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-evolving-infrastructure-code">23</a> |



Readers should be able to use a Linux shell and a version control system, and should have worked with at least one cloud provider. No vendor, provider or industry is assumed. Special terms are explained where they first appear and listed in the glossary (<a href="../appendices/appendix-h-glossary.md#sec_app_h">Appendix H</a>).

<a id="B_sec_structure_of_the_handbo_09372fb5d4"></a>

## Structure of the Handbook

The chapters are grouped in five parts, each answering one question.

<a id="tbl-0-5"></a>



Table 0.5: Parts of the handbook

| Part | Chapters | Question |
|:---|:---|:---|
| I — Foundations | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-foundations">1</a>–<a href="../chapters/ch04-virtualization-in-practice.md#sec-virtualization">4</a> | What does an infrastructure engineer build, and on what ground? |
| II — Infrastructure as Code | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-iac-foundations">5</a>–<a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops">9</a> | How is infrastructure described, tested and delivered from code? |
| III — Kubernetes Inside | <a href="../chapters/ch10-kubernetes-internals.md#sec-k8s-internals">10</a>–<a href="../chapters/ch13-extending-and-operating-clusters.md#sec-extending-clusters">13</a> | How does Kubernetes work and how is it run? |
| IV — Networks in Practice | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a>–<a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-network-troubleshooting">18</a> | How do packets move, and how are networks built and repaired as code? |
| V — Diagnosis, AI and Evolution | <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-diagnosing-infrastructure">19</a>–<a href="../chapters/ch23-evolving-infrastructure-code.md#sec-evolving-infrastructure-code">23</a> | How are faults found, how does AI help, and how does the estate stay current? |



- **The Infrastructure Engineer Role** describes what the role builds and with whom.
- **Part I (Chapters <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-foundations">1</a>–<a href="../chapters/ch04-virtualization-in-practice.md#sec-virtualization">4</a>)** covers foundations, Linux and cloud administration, base images and virtualization with microVM sandboxes.
- **Part II (Chapters <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-iac-foundations">5</a>–<a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops">9</a>)** covers infrastructure as code, modules, environments and repositories, configuration management and image pipelines, testing and policy, and GitOps.
- **Part III (Chapters <a href="../chapters/ch10-kubernetes-internals.md#sec-k8s-internals">10</a>–<a href="../chapters/ch13-extending-and-operating-clusters.md#sec-extending-clusters">13</a>)** covers Kubernetes internals, workloads and autoscaling, storage, backup and restore, and extending and operating clusters.
- **Part IV (Chapters <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a>–<a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-network-troubleshooting">18</a>)** covers TCP/IP, Linux and container networking, networks as code, DNS, proxies, VPNs and certificates, and network monitoring and troubleshooting.
- **Part V (Chapters <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-diagnosing-infrastructure">19</a>–<a href="../chapters/ch23-evolving-infrastructure-code.md#sec-evolving-infrastructure-code">23</a>)** covers diagnosis, AI-assisted engineering, infrastructure for self-hosted models and agents, identity, secrets and hardening, and the evolution of infrastructure code.
- **Conclusions** draw the principles together. **Appendices <a href="../appendices/appendix-a-worked-solution-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-d-review-checklist.md#sec_app_d">D</a>** provide the worked cases with the canonical facts, artifact templates, reference models and a review checklist. **Appendices <a href="../appendices/appendix-e-pattern-and-anti-pattern-catalog.md#sec_app_e">E</a>–<a href="../appendices/appendix-h-glossary.md#sec_app_h">H</a>** provide patterns and anti-patterns, a decision catalog, the standards cited and the glossary. **<a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">Appendix I</a>** answers the review questions. **References** list the sources.

Every chapter follows the same anatomy. It opens with when to use it and a key takeaway. Its sections are made of units that say what a concept is, what it is for, what it includes and why it is needed. Each section adds an example, a common pitfall and a decision table. A worked example with a failure, a review checklist, a chapter review and further reading close the chapter.

<a id="B_sec_how_to_use_this_handboo_f1e279ff61"></a>

## How to Use This Handbook

Rows follow the reading sequence of the handbook.

<a id="tbl-0-6"></a>



Table 0.6: Reading routes by need

| If you need to… | Start with |
|:---|:---|
| Set up an infrastructure team and its ways of working | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-foundations">Chapter 1</a> |
| Remove SSH keys and give administrators brokered access | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-linux-cloud-admin">Chapter 2</a> |
| Cut the number of base images and patch by rebuilding | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-base-images">Chapter 3</a> |
| Run code from agents in microVMs | <a href="../chapters/ch04-virtualization-in-practice.md#sec-virtualization">Chapter 4</a> |
| Bring hand-made resources under code | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec-iac-foundations">Chapter 5</a> |
| Lay out repositories or vend accounts from a pull request | <a href="../chapters/ch06-modules-environments-and-repositories.md#sec-modules-environments">Chapter 6</a> |
| Build server images and configuration from one pipeline | <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-config-images">Chapter 7</a> |
| Stop a public bucket before it is created | <a href="../chapters/ch08-testing-infrastructure-code.md#sec-testing-iac">Chapter 8</a> |
| Rebuild an environment from Git | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops">Chapter 9</a> |
| Find out why the API server is slow | <a href="../chapters/ch10-kubernetes-internals.md#sec-k8s-internals">Chapter 10</a> |
| Fix autoscaling that did not scale | <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-workloads-scheduling">Chapter 11</a> |
| Restore a cluster into another region | <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-k8s-storage-backup">Chapter 12</a> |
| Upgrade a fleet of clusters, including edge sites | <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-extending-clusters">Chapter 13</a> |
| Find why large transfers hang over a tunnel | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">Chapter 14</a> |
| Move clusters to an eBPF network plugin | <a href="../chapters/ch15-linux-and-container-networking.md#sec-linux-container-networking">Chapter 15</a> |
| Change branch or store networks through pull requests | <a href="../chapters/ch16-networks-as-code.md#sec-networks-as-code">Chapter 16</a> |
| Make certificates renew themselves | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">Chapter 17</a> |
| Troubleshoot a site that fails at the same time every day | <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-network-troubleshooting">Chapter 18</a> |
| Diagnose nodes that keep restarting | <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-diagnosing-infrastructure">Chapter 19</a> |
| Let an agent work in an infrastructure repository | <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">Chapter 20</a> |
| Serve an open-weight model on a cluster | <a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-self-hosted-ai-infrastructure">Chapter 21</a> |
| Remove long-lived keys | <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">Chapter 22</a> |
| Move hundreds of modules to a new tool version | <a href="../chapters/ch23-evolving-infrastructure-code.md#sec-evolving-infrastructure-code">Chapter 23</a> |
| Review infrastructure code, clusters or networks | <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> |



<a id="B_sec_conventions_manuscript__75c5338a5e"></a>

## Conventions

**Normative language.** *Must* marks a condition without which the stated claim does not hold. *Should* marks a recommended default that may be overridden with a recorded reason. *May* marks an option.

**Code, configuration and state.** Infrastructure code is the text that describes resources. Configuration is the settings applied inside systems. State is the record that links code to real resources. A stack is a unit of infrastructure code applied together, with its own state. A module is a reusable piece of infrastructure code. Account means the provider’s unit of isolation and billing, which some providers call a subscription or a project.

**Figures.** Boxes are components, systems, sites or steps. Solid arrows show the main flow or dependency. Dashed arrows show a secondary path: in worked examples, the failure path and its fix; elsewhere, an occasional flow named by its label. The blue box marks the subject of the figure or the chosen design. Figures are sized so that their text prints at 8 points or more.

**Commands.** The book explains what tools do rather than listing commands. Command syntax changes between versions; the concepts do not.

**Numbers.** All figures of the reference scenario are illustrative. Prices, limits and capacities depend on providers and contracts and must be checked in each case. Orders of magnitude are given as orientation.

**Products.** The teaching text stays neutral and names categories, criteria and standards. Products and services appear only in tables marked “Market examples (as of December 2026)”. They are listed with open-source software where it exists. They are examples, not recommendations, and each is listed in the shared library. Licences and offers change, so the provider’s current documentation always decides.

**Cross-references.** References such as “<a href="../chapters/ch06-modules-environments-and-repositories.md#sec-module-interfaces">Section 6.2</a>” point within this handbook. References to books of the other series name the book and link to the exact chapter or section in its published edition. References to the sibling books of this series name the book, the chapter and its title; they become keyed links once all three books are listed in the library.

**Sources.** Each chapter lists its further reading. The References bring all sources together.

<a id="B_sec_reference_scenario_manu_7393a6c2e6"></a>

## Reference Scenario

All handbooks of the five series use the same organization. It is a fictitious, mid-size omnichannel retailer, described in the *Enterprise Architecture Handbook*. For this book, the following assumptions matter:

- The retailer sells in nine countries of Europe. It has about 220 stores of its own and of an acquired chain, plus franchise stores, a web shop, a mobile app and a marketplace. Each store runs a small edge cluster.
- Its primary public cloud runs in two EU regions with three zones each. Two colocation hubs connect stores, warehouses and clouds. The owned primary data centre closes in month 30.
- There are four shared Kubernetes clusters, production and non-production in each region, and two dedicated clusters for data and AI. All take their configuration from one fleet repository. The order platform is the main tenant.
- The infrastructure group of about 48 engineers, in five product teams and a server operations team, builds landing zones, networks, clusters, images and pipelines. By year 3 about 97 % of cloud resources are created from code, from a library of about 600 modules.
- A cyber recovery vault in a separate cloud organization, described in the *Security Architecture Handbook*, holds immutable copies. An AI platform with a model gateway, described in the *Enterprise AI Governance Handbook*, serves the retailer’s AI use cases and agents.

Each chapter develops one step in this environment and shows at least one failure. The failures are not decoration. Most of the rules in this book were derived from one. <a href="../appendices/appendix-a-worked-solution-cases.md#sec_app_a">Appendix A</a> assembles the examples into cases and lists the canonical facts.

---

← [Document Control](document-control.md) · [Contents](../../README.md) · [The Infrastructure Engineer Role](infrastructure-engineer-role.md) →
