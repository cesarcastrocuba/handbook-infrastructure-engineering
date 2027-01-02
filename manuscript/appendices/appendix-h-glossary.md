← [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →

<a id="sec_app_h"></a>

# Appendix H — Glossary of Terms

Terms are listed alphabetically. The last column points to the section that defines or discusses each term. Terms of cloud strategy, such as landing zone or exit plan, are defined in the glossary of the *Enterprise Cloud Strategy Handbook*. Terms of solution design, such as recovery topology, are defined in the *Cloud and Network Architecture Handbook*. Security terms are defined in the *Security Architecture Handbook*, and data terms in the books of the data trilogy.

The definitions describe how this book uses a term. Where a standard defines the same term, that definition prevails in its own field. The definitions are shared with the other handbooks through the library’s dictionary.

<a id="sec_h_1"></a>

## H.1 Terms

<!-- library:glossary terms -->

<a id="tbl-h-1"></a>



Table H.1: Terms defined in this handbook

| Term | Meaning | Defined in |
|:---|:---|:---|
| Account vending | The creation of new cloud accounts from a request through an automated pipeline, with guardrails inherited. | <a href="../chapters/ch06-modules-environments-and-repositories.md#sec_6_5_2">6.5.2</a> |
| ACME | Automatic Certificate Management Environment: protocol that automates issuing and renewing certificates by proving control of names. | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec_17_4_2">17.4.2</a> |
| Agent sandbox | An isolated environment where an agent runs code or commands without access to systems outside the allowed scope. | <a href="../chapters/ch04-virtualization-in-practice.md#sec_4_4_1">4.4.1</a> |
| Base image | A standard, hardened image from which servers or containers are built. | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec_3_1_1">3.1.1</a> |
| Bastion host | A hardened server that administrators pass through to reach servers in a private network. | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec_2_5_1">2.5.1</a> |
| Configuration management | The practice of declaring the desired configuration of servers and applying it repeatedly with a tool, so that servers stay consistent and drift is corrected. | <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec_7_1_1">7.1.1</a> |
| Container Storage Interface | Standard API through which Kubernetes asks storage drivers to create, attach and snapshot volumes. | <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec_12_1_3">12.1.3</a> |
| Control plane | The management functions of a platform that create, change and monitor resources, as distinct from the resources that run workloads. | <a href="../chapters/ch10-kubernetes-internals.md#sec_10_1_1">10.1.1</a> |
| Database operator | Kubernetes controller that runs a database, handling deployment, replication, backup and failover. | <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec_12_2_2">12.2.2</a> |
| Declarative infrastructure code | Infrastructure code that describes the desired end state of resources and leaves the tool to work out the changes needed to reach it. | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec_5_1_1">5.1.1</a> |
| Development container | A container image that packages the tools for working on a repository, so that engineers and pipelines use the same versions. | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec_1_3_3">1.3.3</a> |
| Drift | A gradual change in data, behaviour or context that makes an earlier evaluation less valid. | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec_5_2_4">5.2.4</a> |
| eBPF | A technology that runs sandboxed programs inside the operating system kernel, triggered by events such as network packets. | <a href="../chapters/ch15-linux-and-container-networking.md#sec_15_3_1">15.3.1</a> |
| Ephemeral environment | A short-lived environment created from code for one test or change and destroyed afterwards. | <a href="../chapters/ch08-testing-infrastructure-code.md#sec_8_4_2">8.4.2</a> |
| GitOps | An operating model in which systems are declared in Git and software agents continuously reconcile them to match. | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec_9_1_1">9.1.1</a> |
| Golden image | A pre-built server image with the operating system, hardening and common agents already installed and configured. | <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec_7_2_1">7.2.1</a> |
| Horizontal pod autoscaling | Kubernetes feature that changes the number of replicas of a workload based on observed metrics. | <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec_11_4_1">11.4.1</a> |
| Hypervisor | Software that creates and runs virtual machines by sharing physical CPU, memory and devices among them. | <a href="../chapters/ch04-virtualization-in-practice.md#sec_4_1_1">4.1.1</a> |
| Idempotence | The property of an operation that gives the same result whether it runs once or many times. | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec_5_1_3">5.1.3</a> |
| Image-based operating system | An operating system installed and updated as a whole image with a read-only system partition, so that updates are atomic and can be rolled back. | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec_3_2_1">3.2.1</a> |
| Immutable infrastructure | The practice of replacing servers and containers with new ones built from updated images instead of changing them in place. | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec_1_4_5">1.4.5</a> |
| Infrastructure as code | The practice of defining infrastructure in machine-readable files that tools apply to create and change it. | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec_1_4_1">1.4.1</a> |
| Infrastructure engineering | The discipline of building, running and changing compute, storage, networks and platforms through repeatable, tested methods. | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec_1_1_1">1.1.1</a> |
| Infrastructure module | A reusable package of infrastructure resources with defined inputs and outputs. | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec_5_4_2">5.4.2</a> |
| Infrastructure state | The record a declarative infrastructure tool keeps of the resources it manages and their last known properties. | <a href="../chapters/ch05-infrastructure-as-code-foundations.md#sec_5_2_1">5.2.1</a> |
| Kubernetes operator | Controller that manages an application or service through custom resources, encoding operational knowledge in code. | <a href="../chapters/ch13-extending-and-operating-clusters.md#sec_13_1_2">13.1.2</a> |
| Landing zone | A pre-configured cloud environment with the structure, identity, network, logging, security and policies that workloads need. | <a href="../chapters/ch06-modules-environments-and-repositories.md#sec_6_5_1">6.5.1</a> |
| Logical volume management | A storage layer that groups block devices and divides them into volumes that can be resized without repartitioning. | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec_2_3_2">2.3.2</a> |
| Managed session | An administrative shell opened on a server through an outbound agent and a service, authorized by identity instead of keys. | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec_2_5_2">2.5.2</a> |
| MicroVM | A lightweight virtual machine with a minimal device model that starts in a fraction of a second and gives each workload its own kernel. | <a href="../chapters/ch04-virtualization-in-practice.md#sec_4_3_1">4.3.1</a> |
| Network address translation | Rewriting of packet addresses and ports as they cross a device, with state kept for each flow. | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec_14_3_4">14.3.4</a> |
| Network policy | A rule that allows or denies traffic between workloads based on labels, namespaces, identities or addresses. | <a href="../chapters/ch15-linux-and-container-networking.md#sec_15_5_4">15.5.4</a> |
| Network source of truth | The authoritative record of the intended network: sites, devices, interfaces, addresses, circuits and their relationships. | <a href="../chapters/ch16-networks-as-code.md#sec_16_3_1">16.3.1</a> |
| Path MTU discovery | Technique that finds the largest packet a network path can carry by using error messages from routers. | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec_14_3_2">14.3.2</a> |
| Policy as code | Guardrails written as versioned code, tested and deployed through pipelines. | <a href="../chapters/ch08-testing-infrastructure-code.md#sec_8_2_1">8.2.1</a> |
| Progressive delivery | Releasing a change to a small share of users or capacity first and widening it as checks pass. | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec_9_3_4">9.3.4</a> |
| Reconciliation loop | The repeated comparison of desired and actual state, followed by actions that remove the differences. | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec_9_1_2">9.1.2</a> |
| Toil | Manual, repetitive, automatable work that grows with the size of the estate and adds no lasting value. | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec_1_1_4">1.1.4</a> |
| Workload identity | An identity given to an application or automation so that it can authenticate to services without stored secrets. | <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec_22_1_1">22.1.1</a> |



<!-- /library -->

---

← [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →
