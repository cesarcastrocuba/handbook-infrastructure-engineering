← [3. Base Images for Servers and Containers](ch03-base-images-for-servers-and-containers.md) · [Contents](../../README.md) · [5. Infrastructure as Code Foundations](ch05-infrastructure-as-code-foundations.md) →

<a id="sec-virtualization"></a>

# 4. Virtualization in Practice

Virtual machines still run most enterprise workloads, and they sit under every cloud instance and many containers. MicroVMs add a new use: isolating code that nobody has reviewed, including code written by agents. This chapter covers hypervisors and KVM, the platforms that manage virtual machines and the microVMs that start in a fraction of a second. It then shows how to build sandboxes for agents in house, and how a small test bench helps engineers learn safely. It closes with the retailer’s microVM sandbox for coding agents.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The virtualization platform renewal is due and nobody knows what the alternatives involve.
> - Engineers treat virtual machines as black boxes and cannot diagnose them.
> - Coding agents or users need to run untrusted code, and containers are not isolation enough.
> - A managed sandbox service does not fit data, network or cost constraints.
> - Engineers test risky changes in shared environments because they have nowhere else.

> [!TIP]
>
> ### Key Takeaway
>
> Hypervisors divide hardware into isolated machines; KVM makes Linux one of them. Virtual machine platforms add management, storage, networks and migration on top. MicroVMs keep the isolation of virtual machines with the speed of containers, which suits sandboxes for agents. Sandboxes built in house need strict network, identity and lifetime controls. A test bench gives engineers a safe place to break things.

<a id="sec-hypervisors"></a>

## 4.1 Hypervisors and KVM

A hypervisor is the layer that lets several operating systems share one machine. This section describes how hypervisors work and how KVM fits. <a href="#fig-4-1">Figure 4.1</a> shows the kernel acting as hypervisor and a user-space process per guest.



<a id="fig-4-1"></a>

![A KVM host: the Linux kernel acts as hypervisor, user-space processes emulate devices for each guest](../../assets/diagrams/rendered/ch04-hypervisor.png)

*Figure 4.1: A KVM host: the Linux kernel acts as hypervisor, user-space processes emulate devices for each guest*



<a id="sec_4_1_1"></a>

### 4.1.1 Hypervisors

**Definition.** A <span data-term="hypervisor">hypervisor</span> is software that creates and runs virtual machines by sharing physical CPU, memory and devices among them.

**Purpose.** It lets one server run many isolated operating systems.

**What it includes.** Type 1 hypervisors that run on hardware. Type 2 hypervisors that run inside an operating system. CPU extensions for virtualization. Memory management for guests. Virtual devices for disks and networks.

**Why it is needed.** The hypervisor is the boundary between tenants. Flaws in it are among the most serious in any estate, so it must be patched quickly.

<a id="sec_4_1_2"></a>

### 4.1.2 KVM

**Definition.** KVM is the Linux kernel module that turns Linux into a hypervisor, using the processor’s virtualization extensions.

**Purpose.** It provides the base for most open-source and many cloud virtualization stacks.

**What it includes.** A kernel module and a device file for virtual machine control. A user-space program that emulates devices, such as QEMU. Paravirtual devices for speed. Live migration support. Use in clouds, private platforms and microVMs. The <span data-source="linux-kvm">KVM project</span> documents it.

**Why it is needed.** Many commercial and open platforms share KVM underneath. Skills in KVM transfer across them.

<a id="sec_4_1_3"></a>

### 4.1.3 Virtual Devices and Paravirtualization

**Definition.** Paravirtualized devices are virtual disks and network cards designed for guests that know they are virtual.

**Purpose.** They give guests near-native input and output performance.

**What it includes.** Virtio devices for block, network and memory. Drivers in guest kernels. Device passthrough for GPUs and fast network cards. Single-root input and output virtualization for shared cards.

**Why it is needed.** Emulated legacy devices are slow. Guests should use paravirtual drivers, which most modern images include.

<a id="sec_4_1_4"></a>

### 4.1.4 CPU and Memory Allocation

**Definition.** CPU and memory allocation is how a hypervisor shares processors and memory among guests.

**Purpose.** It decides performance and density.

**What it includes.** Virtual CPUs mapped to physical cores. Overcommit ratios for CPU and memory. Memory ballooning and sharing. Pinning for latency-sensitive guests. Placement across processor sockets.

**Why it is needed.** Heavy overcommit raises density until a busy hour, when every guest slows together. Measure ready time and memory pressure before raising ratios.

<a id="sec_4_1_5"></a>

### 4.1.5 Nested Virtualization

**Definition.** Nested virtualization is running a hypervisor inside a virtual machine.

**Purpose.** It lets engineers run virtual machines or microVMs on cloud instances.

**What it includes.** Support by the cloud provider and instance type. Performance overhead. Use for test benches and sandboxes. Alternatives on bare-metal instances.

**Why it is needed.** Nested virtualization is convenient but slower and not offered everywhere. Bare-metal instances avoid the overhead at a higher price.

**Example.** In year 0 the retailer ran three hypervisors, one from the acquired chain. By year 2 it ran one hypervisor on premises, plus Kubernetes in the cloud and at the edge.

> [!WARNING]
>
> ### Common Pitfall
>
> Overcommit by default. A platform runs at four virtual CPUs per core because it always has. The busiest night of the year slows every guest at once. Set overcommit from measured ready time and keep critical guests on reserved capacity.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to give engineers virtualization in the cloud.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Nested virtualization on ordinary instances | Test benches and light sandboxes | Cheap and flexible; slower and limited support |
> | Bare-metal instances | Sandboxes at scale and performance tests | Full speed; higher cost and coarse sizes |
> | Managed sandbox services | Teams without virtualization skills | No hosts to run; constraints on data and network |

<a id="sec-vm-platforms"></a>

## 4.2 Virtual Machine Platforms

On premises, hypervisors come inside platforms that manage clusters, storage and networks. This section describes their parts and how to run them. <a href="#fig-4-2">Figure 4.2</a> shows the platform parts around a cluster of hypervisor hosts.



<a id="fig-4-2"></a>

![Parts of a virtual machine platform around a cluster of hypervisor hosts](../../assets/diagrams/rendered/ch04-vmplatform.png)

*Figure 4.2: Parts of a virtual machine platform around a cluster of hypervisor hosts*



<a id="sec_4_2_1"></a>

### 4.2.1 Platform Components

**Definition.** A virtual machine platform is the set of hypervisor hosts, management service, storage and networks that runs virtual machines as a cluster.

**Purpose.** It provides high availability, migration and central management.

**What it includes.** A management service with an API. Clusters of hosts. Shared, software-defined or hyperconverged storage. Virtual switches and networks. High availability that restarts guests on other hosts.

**Why it is needed.** The management service becomes critical. If it is down, guests run but nobody can change or recover them.

<a id="sec_4_2_2"></a>

### 4.2.2 Live Migration and Maintenance

**Definition.** Live migration moves a running virtual machine from one host to another without stopping it.

**Purpose.** It lets engineers patch hosts without downtime for guests.

**What it includes.** Shared or replicated storage. Fast networks for memory copy. Compatibility of CPU features across hosts. Maintenance modes that drain hosts. Limits for large or busy guests.

**Why it is needed.** Clusters with mixed CPU generations may refuse migrations. Set a common CPU feature level when hosts are bought.

<a id="sec_4_2_3"></a>

### 4.2.3 Platforms Managed as Code

**Definition.** Managing a platform as code means creating virtual machines, networks and storage through infrastructure code providers and APIs.

**Purpose.** It brings on-premises estates under the same practices as the cloud.

**What it includes.** Infrastructure code providers for the platform. Templates or images for guests. Configuration management inside guests. Inventory from the platform API. Drift checks.

**Why it is needed.** Platforms managed by clicks drift like any other. Their APIs are usually good enough for code.

<a id="sec_4_2_4"></a>

### 4.2.4 Backup and Recovery of Virtual Machines

**Definition.** Virtual machine backup copies guest disks and configuration through the platform’s snapshot interfaces.

**Purpose.** It restores guests after failures, errors or attacks.

**What it includes.** Snapshot-based backups. Application-consistent backups for databases. Copies outside the platform. Restore tests to an isolated network. Support by the backup tool for the platform version.

**Why it is needed.** A platform change can break backup support. The retailer’s colocation move waited two months for a backup tool that could snapshot the new hypervisor.

<a id="sec_4_2_5"></a>

### 4.2.5 Choosing and Changing Platforms

**Definition.** Choosing and changing virtual machine platforms is the engineering assessment behind a platform decision.

**Purpose.** It shows the effort and risk that licence prices alone hide.

**What it includes.** Conversion tools for guest disks and drivers. Support from backup, monitoring and security tools. Skills of the team. Network and storage integration. Test migrations of representative guests. The *Enterprise Cloud Strategy Handbook*, <a href="ch07-configuration-management-and-image-pipelines.md#sec-config-images">Chapter 7</a> (Private and Hybrid Cloud), covers the decision.

**Why it is needed.** Converting guests is rarely the hard part. Tools around the platform, such as backup, monitoring and automation, take most of the effort.

**Example.** In year 1 the retailer moved its 140 colocation virtual machines to a six-node hyperconverged cluster with a different hypervisor. The move, planned for month 4, happened in month 7 after the backup tool was replaced.

<a id="tbl-4-1"></a>



Table 4.1: Market examples of virtual machine platforms (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Virtual machine platforms | <span data-product="microsoft-hyper-v">Microsoft Hyper-V</span>, <span data-product="nutanix-ahv">Nutanix AHV</span>, <span data-product="proxmox-ve">Proxmox Virtual Environment</span>, <span data-product="vmware-vsphere">VMware vSphere</span>, <span data-product="xcp-ng">XCP-ng</span> | Licence model, storage and ecosystem |
| Virtual machines on Kubernetes | <span data-product="kubevirt">KubeVirt</span>, <span data-product="openshift-virtualization">Red Hat OpenShift Virtualization</span> | Integration with clusters, migration tools and support |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Migration without the ecosystem. A team converts virtual machines to a new hypervisor and then finds that backup, monitoring and security agents do not support it. The move stalls half-done. Test every tool around the platform before converting guests.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how on-premises virtual machines are managed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Through the platform console | Few guests and rare changes | Simple; drift and no review |
> | Through infrastructure code and templates | Most estates | Same practices as cloud; needs provider support |
> | On Kubernetes with a virtualization add-on | Estates consolidating on Kubernetes | One platform; newer and needs new skills |

<a id="sec-microvms"></a>

## 4.3 MicroVMs

MicroVMs combine the isolation of virtual machines with the start speed of containers. This section describes how they work and where they fit. <a href="#fig-4-3">Figure 4.3</a> shows a minimal monitor per guest, each with its own kernel and a jailed process.



<a id="fig-4-3"></a>

![A microVM host: a minimal monitor per guest, each with its own kernel and a jailed process](../../assets/diagrams/rendered/ch04-microvm.png)

*Figure 4.3: A microVM host: a minimal monitor per guest, each with its own kernel and a jailed process*



<a id="sec_4_3_1"></a>

### 4.3.1 MicroVMs

**Definition.** A <span data-term="microvm">microVM</span> is a lightweight virtual machine with a minimal device model, built to start very fast and run one workload.

**Purpose.** It gives each workload its own kernel boundary at near-container speed.

**What it includes.** A minimal virtual machine monitor on KVM. Few virtual devices, such as block, network and a console. Start times measured in hundreds of milliseconds. Small memory overhead. Use for functions, sandboxes and multi-tenant services. Firecracker is a well-documented example (<span data-source="agache-2020-firecracker">Agache et al.</span>).

**Why it is needed.** Containers share the host kernel, so a kernel flaw can cross between them. MicroVMs put a hypervisor boundary between workloads.

<a id="sec_4_3_2"></a>

### 4.3.2 Sandboxed Container Runtimes

**Definition.** A sandboxed container runtime runs containers inside microVMs or a user-space kernel instead of directly on the host kernel.

**Purpose.** It adds isolation while keeping container images and tools.

**What it includes.** Runtimes that start each pod in a microVM. Runtimes that intercept system calls in user space. Integration with Kubernetes through runtime classes. Performance and compatibility trade-offs.

**Why it is needed.** Sandboxed runtimes trade some speed and compatibility for isolation. Use them for untrusted or multi-tenant workloads, not for everything.

<a id="sec_4_3_3"></a>

### 4.3.3 Snapshots and Fast Start

**Definition.** MicroVM snapshots save the memory and state of a running microVM so that copies start from that point.

**Purpose.** They cut start-up time for workloads that load large runtimes.

**What it includes.** Snapshots after the runtime has loaded. Restore in milliseconds. Care with randomness and secrets copied into clones. Storage for snapshot files.

**Why it is needed.** Clones from one snapshot share random seeds and any secrets in memory. Generate unique values after restore.

<a id="sec_4_3_4"></a>

### 4.3.4 Images and Root File Systems

**Definition.** MicroVM images are the kernel and root file system that each microVM boots.

**Purpose.** They decide what tools and libraries the workload can use.

**What it includes.** Minimal kernels with needed features only. Root file systems built from container images. Read-only bases with writable overlays. Versioning and signing like other images.

**Why it is needed.** Root file systems built from large images slow every start. Build them from minimal bases with only the needed tools.

<a id="sec_4_3_5"></a>

### 4.3.5 Limits of MicroVMs

**Definition.** The limits of microVMs are the constraints that make them unsuited to some workloads.

**Purpose.** They help engineers choose them only where they fit.

**What it includes.** Limited device support, such as GPUs. Need for KVM, bare metal or nested virtualization. Networking set-up for each guest. Operational tooling still maturing. Memory overhead per guest.

**Why it is needed.** MicroVMs solve isolation, not every problem. Long-running services with GPUs usually fit better on ordinary nodes.

**Example.** The retailer’s AI platform used a sandboxed container runtime for its analysis agent from year 2. The store operations agent pilot in year 3 ran scripts in a microVM per session.

<a id="tbl-4-2"></a>



Table 4.2: Market examples of microVM monitors and sandboxed runtimes (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| MicroVM monitors | <span data-product="cloud-hypervisor">Cloud Hypervisor</span>, <span data-product="firecracker">Firecracker</span> | Device support, snapshots and ecosystem |
| Sandboxed container runtimes | <span data-product="gvisor">gVisor</span>, <span data-product="kata-containers">Kata Containers</span> | Isolation method, compatibility and performance |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Isolation assumed. A team runs untrusted code in ordinary containers and calls it a sandbox. A kernel exploit or a mounted socket gives the code the host. Use microVMs or sandboxed runtimes for untrusted code.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to isolate untrusted code.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Hardened containers | Trusted code from known teams | Fast and simple; shares the host kernel |
> | Sandboxed container runtime | Mixed workloads on Kubernetes | Better isolation with container tools; some compatibility limits |
> | MicroVM per task | Untrusted code, such as agent-generated scripts | Strong isolation; needs KVM and more engineering |

*Developed as a case:* [A sandbox that could read its host’s credentials, an agent that removed a deletion protection, and a model that cost less after its first week](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/agents-and-models/index.html).

<a id="sec-agent-sandboxes"></a>

## 4.4 Sandboxes for Agents Built In-House

Agents that write and run code need a place to run it. This section describes how to build that place when a managed service does not fit. <a href="#fig-4-4">Figure 4.4</a> gives each agent task its own microVM with controlled inputs, outputs and network.



<a id="fig-4-4"></a>

![An in-house agent sandbox: one microVM per task, with controlled inputs, outputs and network](../../assets/diagrams/rendered/ch04-agentsandbox.png)

*Figure 4.4: An in-house agent sandbox: one microVM per task, with controlled inputs, outputs and network*



<a id="sec_4_4_1"></a>

### 4.4.1 Agent Sandboxes

**Definition.** An <span data-term="agent-sandbox">agent sandbox</span> is an isolated, short-lived environment where an agent runs code, tests and tools without access to anything it was not given.

**Purpose.** It lets agents act on code while limiting what a mistake or attack can reach.

**What it includes.** One sandbox per task or session. A copy of the code or data the task needs. Tools and runtimes from approved images. Network limited to an allow list. Removal when the task ends. The *Cloud and Network Architecture Handbook*, <a href="ch08-testing-infrastructure-code.md#sec-testing-iac">Chapter 8</a> (Infrastructure for AI: Accelerators and Agent Sandboxes), covers the design choices.

**Why it is needed.** An agent that runs code on a shared build server can reach everything that server can. A sandbox limits the reach to one task.

<a id="sec_4_4_2"></a>

### 4.4.2 Network Controls for Sandboxes

**Definition.** Network controls for sandboxes are the rules that decide where code in a sandbox can connect.

**Purpose.** They stop data leaving and stop sandboxes reaching internal systems.

**What it includes.** Default deny for all traffic. An egress proxy with an allow list, such as package mirrors and the code host. No route to cloud metadata services. No access to internal networks unless a task needs a named service. Logging of every connection.

**Why it is needed.** The cloud metadata endpoint is the classic escape. A sandbox that can reach it can often get the host’s credentials.

<a id="sec_4_4_3"></a>

### 4.4.3 Identity and Secrets in Sandboxes

**Definition.** Identity in sandboxes is the set of credentials that code in a sandbox may use.

**Purpose.** It ensures that a compromised sandbox holds little of value.

**What it includes.** No standing credentials. A short-lived token scoped to one repository or data set. Tokens injected per task and revoked at the end. No host credentials visible to the guest. Separate identities per agent. The *Security Architecture Handbook*, [Chapter 9](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch09-workload-and-machine-identity.md#sec-workload-machine-identity) (Workload and Machine Identity), covers machine identity.

**Why it is needed.** A sandbox with a broad token is a broad token with extra steps. Scope tokens to the task and time.

<a id="sec_4_4_4"></a>

### 4.4.4 Lifetime and Clean-Up

**Definition.** Sandbox lifetime is the time a sandbox exists, from creation to destruction.

**Purpose.** Short lifetimes limit persistence of anything malicious and control cost.

**What it includes.** Hard time limits per task. Destruction of the microVM and its disk at the end. No reuse between tasks or users. Collection of results and logs before destruction. Limits on concurrent sandboxes per agent.

**Why it is needed.** Reused sandboxes carry state, and sometimes secrets, from one task to the next. Destroy them every time.

<a id="sec_4_4_5"></a>

### 4.4.5 Build or Buy

**Definition.** The build-or-buy choice for sandboxes weighs managed sandbox services against sandboxes run on the enterprise’s own hosts.

**Purpose.** It fits the sandbox to data, network and cost constraints.

**What it includes.** Managed services with APIs and fast start. Data residency and network reach of each option. Cost per sandbox-hour at expected volumes. Skills to run microVM hosts. Integration with internal code and package mirrors.

**Why it is needed.** Managed services are quick to adopt but may not reach internal mirrors or meet data rules. Building needs skills but gives full control.

**Example.** In year 2 the retailer’s developer platform began to let coding agents open pull requests. The agents needed to run builds and tests on internal code with internal package mirrors. The *AI Software Engineering Handbook*, [Chapter 19](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents) (The Developer Platform for Agents), describes the platform.

<a id="tbl-4-3"></a>



Table 4.3: Market examples of code sandboxes (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Managed code sandboxes | <span data-product="daytona">Daytona</span>, <span data-product="e2b">E2B</span>, <span data-product="modal-sandboxes">Modal Sandboxes</span> | Isolation method, start time, regions and pricing |
| Local and developer sandboxes | <span data-product="docker-sandboxes">Docker Sandboxes</span> | Scope (laptop or server), isolation and agent support |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The metadata escape. A sandbox blocks the internet but allows link-local addresses. Code in it reads the cloud metadata service and obtains the host’s role credentials. Block metadata endpoints from guests and give hosts minimal roles.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where agent sandboxes run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | A managed sandbox service | Agents using public code and data | Fast to adopt; data and network constraints |
> | MicroVMs on own bare-metal or nested hosts | Agents using internal code, mirrors and data | Full control; needs skills and hosts |
> | Sandboxed runtime on existing clusters | Moderate isolation needs | Reuses the platform; weaker than microVMs |

*Developed as a case:* [A sandbox that could read its host’s credentials, an agent that removed a deletion protection, and a model that cost less after its first week](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/agents-and-models/index.html).

<a id="sec-test-bench"></a>

## 4.5 A Home Lab and Test Bench

Engineers learn and test best where mistakes cost nothing. This section describes a test bench for infrastructure engineers. <a href="#fig-4-5">Figure 4.5</a> builds disposable test environments from the same code as production.



<a id="fig-4-5"></a>

![A test bench: disposable environments built from the same code as production](../../assets/diagrams/rendered/ch04-bench.png)

*Figure 4.5: A test bench: disposable environments built from the same code as production*



<a id="sec_4_5_1"></a>

### 4.5.1 Test Benches

**Definition.** A test bench is a disposable environment where engineers can build, break and repair infrastructure without affecting others.

**Purpose.** It makes learning and risky testing safe.

**What it includes.** Sandboxed cloud accounts with budgets. Local or nested virtual machines. Virtual network devices and routers. Local Kubernetes clusters. Automatic clean-up.

**Why it is needed.** Engineers without a safe place test in shared environments and break colleagues’ work. A bench removes the excuse.

<a id="sec_4_5_2"></a>

### 4.5.2 Built from Production Code

**Definition.** Building benches from production code means using the same modules, images and configuration as real environments.

**Purpose.** It makes tests on the bench meaningful for production.

**What it includes.** The module library and image registry. Smaller sizes for cost. The same pipelines where possible. Seed data without personal data.

**Why it is needed.** A bench built by hand teaches little about production. Built from the same code, it also tests that code.

<a id="sec_4_5_3"></a>

### 4.5.3 Network Labs

**Definition.** A network lab is a set of virtual routers, switches and firewalls that reproduce part of the network.

**Purpose.** It lets network engineers test configuration and routing changes before production.

**What it includes.** Virtual images of network operating systems. Topologies defined as code. Configuration from the network source of truth. Tests that check routes and reachability. <a href="ch16-networks-as-code.md#sec-networks-as-code">Chapter 16</a> covers testing network changes.

**Why it is needed.** Network changes are hard to undo once routes spread. A lab catches most mistakes before they leave the bench.

<a id="sec_4_5_4"></a>

### 4.5.4 Personal Home Labs

**Definition.** A personal home lab is a small set of machines or virtual machines that an engineer runs for learning.

**Purpose.** It builds skills that work hours rarely allow.

**What it includes.** A small server or old laptop. A hypervisor or local Kubernetes. Practice with networking, storage and failure. No company data or credentials.

**Why it is needed.** Home labs build deep skills, but must never hold company data or keys. Keep them separate from work identities.

<a id="sec_4_5_5"></a>

### 4.5.5 Cost and Clean-Up Controls

**Definition.** Cost and clean-up controls are the budgets and automatic deletion rules for test environments.

**Purpose.** They stop forgotten benches from costing money and creating risk.

**What it includes.** Budgets per engineer or team. Expiry tags and nightly deletion. Alerts at thresholds. Quotas for expensive resources such as GPUs. Reports of the largest test spenders.

**Why it is needed.** Forgotten test environments are a common source of cloud waste and exposed services. Expiry by default prevents both.

**Example.** From year 1 each infrastructure engineer at the retailer had a sandbox account with a monthly budget of EUR 300. Resources without an expiry tag were deleted every night.

> [!WARNING]
>
> ### Common Pitfall
>
> The permanent test. A test environment built for one week is still running a year later, with a public address and an old image. Tag every test resource with an expiry and delete it automatically.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where engineers test risky infrastructure changes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Shared test environments | Small teams with good coordination | Cheap; changes collide |
> | Personal sandbox accounts | Most teams | Safe and independent; needs budgets and clean-up |
> | Ephemeral environments per change | Mature pipelines | Tests every change in isolation; needs automation and cost control |

<a id="sec-microvm-sandbox"></a>

## 4.6 Worked Example — A MicroVM Sandbox for Coding Agents

**Context and constraints.** In year 2 the retailer’s developer platform let coding agents open pull requests. Agents needed to build code and run tests from internal repositories and package mirrors. Managed sandbox services could not reach the internal mirrors without exposing them. Code and test data had to stay in the EU regions.

**Approach.** The Kubernetes platform team built a sandbox service on bare-metal instances in the primary region. Each agent task got a microVM with a copy of one repository, built from a minimal image with language tools. An egress proxy allowed only the code host, package mirrors and the test database service.

<a id="tbl-4-4"></a>



Table 4.4: Controls of the retailer’s agent sandbox

| Control    | Setting                                                   |
|:-----------|:----------------------------------------------------------|
| Isolation  | One microVM per task, destroyed at the end                |
| Start time | About 1.5 seconds from a snapshot                         |
| Lifetime   | 45 minutes maximum                                        |
| Network    | Default deny; proxy allow list of three internal services |
| Identity   | Token scoped to one repository, valid for the task only   |
| Capacity   | Up to 150 concurrent sandboxes on six hosts               |



**Decisions.** Results and logs went to object storage before destruction. Hosts ran only the sandbox service, in their own account. Every sandbox connection was logged. The agent could only propose changes; humans merged them. <a href="#fig-4-6">Figure 4.6</a> shows the coding agent sandbox and the metadata path found and blocked in testing.



<a id="fig-4-6"></a>

![The retailer’s coding agent sandbox. Dashed: the metadata path found in testing and blocked](../../assets/diagrams/rendered/ch04-sandbox.png)

*Figure 4.6: The retailer’s coding agent sandbox. Dashed: the metadata path found in testing and blocked*



**Failure scenario.** In month 20, a security test ran a script inside a sandbox that queried the link-local metadata address. The guest network let the request through the host, and the script obtained the host’s temporary credentials. The host role could list objects in the results bucket of all tasks.

**Outcome.** A host-level rule now dropped all guest traffic to link-local addresses. The host role could only write its own task prefix. The test became part of the image tests for every release. By year 3, after the host pool grew, the service ran about 4,000 sandboxes on a working day. Median sandbox start time stayed below two seconds.

> [!NOTE]
>
> ### Review Checklist — Virtualization in Practice
>
> - □ Hypervisors and virtualization platforms are patched as quickly as any internet-facing system.
> - □ Overcommit ratios are set from measured ready time and memory pressure.
> - □ On-premises virtual machines are created through code and templates.
> - □ Backup, monitoring and security tools are tested before any platform change.
> - □ Untrusted code runs in microVMs or sandboxed runtimes, not ordinary containers.
> - □ Agent sandboxes deny network by default, block metadata endpoints and use task-scoped tokens.
> - □ Sandboxes are destroyed after each task and never reused.
> - □ Engineers have budgeted test environments built from production code, with automatic clean-up.

*Developed as a case:* [A sandbox that could read its host’s credentials, an agent that removed a deletion protection, and a model that cost less after its first week](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/agents-and-models/index.html).

<a id="sec_4_7"></a>

## 4.7 Chapter Review

<a id="sec_4_7_1"></a>

### 4.7.1 Key Takeaways

- Hypervisors share hardware among isolated machines; KVM makes Linux one and underlies many platforms.
- Virtual machine platforms add management, storage, migration and backup, which dominate the effort of any change.
- MicroVMs give each workload its own kernel boundary at near-container speed.
- In-house agent sandboxes need default-deny networks, blocked metadata, scoped tokens and short lifetimes.
- Test benches built from production code let engineers learn and test without risk.

<a id="sec_4_7_2"></a>

### 4.7.2 Review Questions

1.  Which hypervisors run in your estate, and how fast are their flaws patched?
2.  Where does untrusted or agent-generated code run today?
3.  Can code in your sandboxes reach a cloud metadata endpoint?
4.  What would block a move to another virtual machine platform: the hypervisor or the tools around it?
5.  Where can a new engineer safely break a cluster this week?

<a id="sec_4_8"></a>

## 4.8 Further Reading

- *Cloud and Network Architecture Handbook*, Chapter 8 (Infrastructure for AI: Accelerators and Agent Sandboxes): design choices for sandboxes and AI infrastructure.
- *AI Software Engineering Handbook*, [Chapter 19](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents) (The Developer Platform for Agents): the platform that coding agents work on.
- <span data-source="agache-2020-firecracker">Agache et al.</span>, “Firecracker: Lightweight Virtualization for Serverless Applications”: the design of a microVM monitor.
- <span data-source="linux-kvm">KVM project</span>: documentation of the Linux kernel virtual machine.

---

← [3. Base Images for Servers and Containers](ch03-base-images-for-servers-and-containers.md) · [Contents](../../README.md) · [5. Infrastructure as Code Foundations](ch05-infrastructure-as-code-foundations.md) →
