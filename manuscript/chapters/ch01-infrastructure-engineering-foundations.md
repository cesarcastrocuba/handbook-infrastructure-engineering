← [The Infrastructure Engineer Role](../front-matter/infrastructure-engineer-role.md) · [Contents](../../README.md) · [2. Linux and Cloud Administration](ch02-linux-and-cloud-administration.md) →

<a id="sec-foundations"></a>

# 1. Infrastructure Engineering Foundations

A strategy chooses providers and networks. A design decides how a solution uses them. Someone still has to build the accounts, servers, clusters and networks, keep them running and change them safely. That work is infrastructure engineering. This chapter describes the craft, the lifecycle of infrastructure and the tools engineers work with. It explains what working as code means and how infrastructure teams share responsibilities. It closes with the infrastructure team of the retailer.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Infrastructure is built by hand and nobody can rebuild it the same way twice.
> - Engineers spend most of their week on repeated manual tasks.
> - Teams disagree on who builds, runs and repairs each part of the estate.
> - A new engineer needs weeks to set up a workstation and gain the right access.
> - Designs arrive from architects with no clear path to code and tests.

> [!TIP]
>
> ### Key Takeaway
>
> Infrastructure engineering builds, runs and changes infrastructure as a product, mostly through code. Every resource has an owner and a lifecycle from request to retirement. Engineers work from a shared toolbox, describe infrastructure in reviewed code and remove repeated manual work. Clear team boundaries decide who builds, who runs and who repairs.

<a id="sec-craft"></a>

## 1.1 The Craft of Infrastructure Engineering

Infrastructure engineering sits between architecture and operations. This section describes what the craft includes and what distinguishes it from both. <a href="#fig-1-1">Figure 1.1</a> places engineering between the design above and the running services below.



<a id="fig-1-1"></a>

![Infrastructure engineering between design above and running services below](../../assets/diagrams/rendered/ch01-craft.png)

*Figure 1.1: Infrastructure engineering between design above and running services below*



<a id="sec_1_1_1"></a>

### 1.1.1 Infrastructure Engineering

**Definition.** <span data-term="infrastructure-engineering">Infrastructure engineering</span> is the discipline of building, running and changing compute, storage, networks and platforms through repeatable, tested methods.

**Purpose.** It turns infrastructure designs into working, reproducible systems.

**What it includes.** Accounts, networks and identity foundations. Servers, images and virtual machines. Kubernetes clusters and their add-ons. Network devices, DNS, proxies and certificates. Monitoring, diagnosis and repair. The code, tests and pipelines that create all of these.

**Why it is needed.** Infrastructure built by hand works until it must be rebuilt, copied or audited. Engineering methods make every part reproducible and every change visible.

<a id="sec_1_1_2"></a>

### 1.1.2 What Engineers Decide

**Definition.** What engineers decide is the set of build and run choices that designs leave open.

**Purpose.** It gives engineers clear authority over the details that designs should not fix.

**What it includes.** Tools and languages within the approved list. Module structure and interfaces. Configuration values that do not change quality targets. Test coverage and pipeline steps. Alert thresholds and runbook steps. The *Cloud and Network Architecture Handbook*, <a href="#sec-foundations">Chapter 1</a> (Cloud and Network Architecture Foundations), describes the split with architecture.

**Why it is needed.** Engineers who must ask for approval for every setting slow every change. Engineers who change quality targets without the architect create surprises. The boundary is the quality target.

<a id="sec_1_1_3"></a>

### 1.1.3 Products, Not Projects

**Definition.** Treating infrastructure as a product means giving each shared component an owner, users, a roadmap and a service level.

**Purpose.** It keeps shared infrastructure maintained after the project that built it ends.

**What it includes.** An owner for each module, cluster, network and image. Documented interfaces for users. A backlog of requests and fixes. Versions and release notes. Measures of use and satisfaction.

**Why it is needed.** Projects build infrastructure and then leave. Without an owner, modules rot, images age and nobody answers questions. A product owner keeps them current.

<a id="sec_1_1_4"></a>

### 1.1.4 Toil and Its Reduction

**Definition.** <span data-term="toil">Toil</span> is manual, repetitive, automatable work that grows with the size of the estate and adds no lasting value.

**Purpose.** Measuring and reducing it frees engineers for work that improves the estate.

**What it includes.** Manual account creation, certificate renewal and patching. Restarts that follow the same steps each time. Requests copied between tickets and consoles. A budget for toil, such as half of each engineer’s time at most. Automation work planned from the largest sources of toil. The *Solutions Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_ch_14) (Observability, Reliability and SRE), places toil in site reliability engineering.

**Why it is needed.** Toil hides inside busy weeks. Teams that measure it for two weeks usually find a few tasks that consume most of it.

<a id="sec_1_1_5"></a>

### 1.1.5 Engineering Judgement

**Definition.** Engineering judgement is the ability to choose a safe, simple solution when rules and tools do not decide.

**Purpose.** It handles the cases that no module or runbook foresaw.

**What it includes.** Reading error messages and logs before acting. Testing a change in a safe place first. Preferring reversible steps. Asking what fails if the change is wrong. Knowing when to stop and call for help.

**Why it is needed.** Tools make changes faster, including wrong ones. Judgement decides whether a change should happen now, later or never.

**Example.** The retailer’s infrastructure engineers in year 1 spent about 55 % of their time on manual tasks. The largest sources were account requests, certificate renewals and server patching.

> [!WARNING]
>
> ### Common Pitfall
>
> Engineering as order taking. Engineers build whatever a ticket asks, one resource at a time. The estate grows inconsistent and every request takes days. Build reusable modules and self-service paths, and reserve tickets for exceptions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much of engineers’ time may go to toil.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | No limit, measured only | Small estates with few repeated tasks | Simple; toil grows unnoticed |
> | A budget, such as half of the time | Growing estates with recurring manual work | Forces automation; needs measurement |
> | A strict target below a fifth | Mature teams with good automation | Maximum improvement time; risks automating rare tasks too early |

<a id="sec-lifecycle"></a>

## 1.2 The Lifecycle of Infrastructure

Every resource is requested, built, changed and retired. This section describes the stages and what engineering does at each. <a href="#fig-1-2">Figure 1.2</a> follows a resource through its lifecycle stages and the record that goes with it.



<a id="fig-1-2"></a>

![Stages in the lifecycle of an infrastructure resource, with the record that follows it](../../assets/diagrams/rendered/ch01-lifecycle.png)

*Figure 1.2: Stages in the lifecycle of an infrastructure resource, with the record that follows it*



<a id="sec_1_2_1"></a>

### 1.2.1 Request and Intake

**Definition.** Request and intake is the path by which teams ask for infrastructure.

**Purpose.** It makes demand visible and routes it to the right path.

**What it includes.** Self-service for standard requests, such as accounts, namespaces and databases. Pull requests to infrastructure repositories for changes. Tickets for exceptions only. A catalogue of what can be requested and how fast.

**Why it is needed.** Requests that arrive by chat and email are lost and repeated. One intake path per kind of request lets engineers measure and automate them.

<a id="sec_1_2_2"></a>

### 1.2.2 Build

**Definition.** The build stage is the creation of a resource from reviewed code and approved images.

**Purpose.** It makes every resource reproducible from its definition.

**What it includes.** Code in a repository, reviewed by another engineer. Modules from the shared library. Images from the image pipeline. Tags for owner, cost centre and environment. Tests before and after the change.

**Why it is needed.** A resource built outside code has no definition to rebuild it from. The first outage that destroys it shows the gap.

<a id="sec_1_2_3"></a>

### 1.2.3 Run and Change

**Definition.** The run and change stage is the period in which a resource serves its users and receives updates.

**Purpose.** It keeps resources secure, patched and fit for their load.

**What it includes.** Monitoring and alerts. Patching by rebuild or in place. Configuration changes through code. Capacity changes. Backups and restore tests. Configuration <span data-term="configuration-drift">drift</span> detection.

**Why it is needed.** Most of a resource’s life is spent running. A build that ignores how the resource will be patched and changed creates years of manual work.

<a id="sec_1_2_4"></a>

### 1.2.4 Retirement

**Definition.** Retirement is the removal of a resource and everything that refers to it.

**Purpose.** It stops costs and closes forgotten paths into the estate.

**What it includes.** Checks for dependents in flows and code. Removal through code, not consoles. Clean-up of DNS records, firewall rules, roles, secrets and monitoring. Data archived or deleted by retention rules. Inventory updated.

**Why it is needed.** Resources removed from consoles leave rules, records and roles behind. Retirement through code removes them together.

<a id="sec_1_2_5"></a>

### 1.2.5 The Inventory as a Record of the Lifecycle

**Definition.** The infrastructure inventory is the record of every resource, its owner, its state and its source definition.

**Purpose.** It answers what exists, who owns it and where its code lives.

**What it includes.** Resources discovered from provider APIs and device controllers. Links to the repository that defines each resource. Owner and lifecycle state. Differences between code and reality. The *Enterprise Cloud Strategy Handbook*, <a href="ch02-linux-and-cloud-administration.md#sec-linux-cloud-admin">Chapter 2</a> (Knowing the Infrastructure Estate), describes the enterprise inventory.

**Why it is needed.** An inventory built by hand is out of date within weeks. An inventory generated from code and provider APIs stays current.

**Example.** In year 1, about 40 % of the retailer’s cloud resources had been created by hand in consoles. By year 3, about 97 % came from code. The remainder were documented exceptions.

> [!WARNING]
>
> ### Common Pitfall
>
> Build and forget. A project builds infrastructure carefully and leaves no patching plan, owner or retirement path. Two years later nobody knows whether it can be switched off. Give every resource an owner and a lifecycle state at build time.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how resources created by hand are brought under control.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Import into code | Long-lived resources that must stay | Keeps the resource; import effort and drift to fix |
> | Rebuild from code and switch | Resources easy to recreate | Clean result; needs a migration window |
> | Document as an exception | Rare resources that code cannot manage | Quick; keeps a manual island to review |

<a id="sec-toolbox"></a>

## 1.3 Toolbox and Workstation

Engineers need a consistent set of tools and a safe place to use them. This section describes the toolbox and the workstation. <a href="#fig-1-3">Figure 1.3</a> shows the managed workstation reaching the estate only through controlled paths.



<a id="fig-1-3"></a>

![The engineer’s toolbox: a managed workstation reaching the estate only through controlled paths](../../assets/diagrams/rendered/ch01-toolbox.png)

*Figure 1.3: The engineer’s toolbox: a managed workstation reaching the estate only through controlled paths*



<a id="sec_1_3_1"></a>

### 1.3.1 The Standard Toolbox

**Definition.** The standard toolbox is the agreed set of tools and versions that engineers use.

**Purpose.** It lets engineers share code, scripts and help.

**What it includes.** Git and the code review platform. Infrastructure code tools and their providers. Cloud command lines and Kubernetes clients. A shell, an editor and linters. Diagnostic tools for networks and systems. Versions pinned in a shared file.

**Why it is needed.** Each engineer with different tool versions produces different results from the same code. Pinned versions in a shared file remove a class of mysterious failures.

<a id="sec_1_3_2"></a>

### 1.3.2 The Engineering Workstation

**Definition.** The engineering workstation is the managed computer or remote environment from which engineers work.

**Purpose.** It protects the credentials and access that engineers hold.

**What it includes.** A managed laptop or a remote development environment. Disk encryption and screen locks. Tools installed from a known source. No long-lived cloud keys stored on disk. Separate browser profiles or devices for administration.

**Why it is needed.** An engineer’s workstation holds the keys to the estate. Attackers target it for that reason, so it needs stronger controls than an ordinary laptop.

<a id="sec_1_3_3"></a>

### 1.3.3 Development Containers

**Definition.** A <span data-term="development-container">development container</span> is a container image that packages the toolbox for a repository.

**Purpose.** They give every engineer and pipeline the same tools.

**What it includes.** A definition file in each repository. The same image used by engineers and pipelines. Pinned tool versions. Rebuilds when tools change. Support in common editors and remote environments.

**Why it is needed.** “It works on my laptop” disappears when the laptop runs the same container as the pipeline. New engineers start in a day, not a week or more.

<a id="sec_1_3_4"></a>

### 1.3.4 Access to the Estate

**Definition.** Access to the estate is the path by which engineers reach accounts, clusters and devices.

**Purpose.** It gives engineers what they need without standing privileges.

**What it includes.** Single sign-on to the cloud and clusters. Short-lived credentials. Elevation just in time for production. Managed sessions instead of shared keys. Recording of administrative sessions. <a href="ch02-linux-and-cloud-administration.md#sec-linux-cloud-admin">Chapter 2</a> describes bastions and managed sessions.

**Why it is needed.** Standing administrator access is convenient until an engineer’s account is stolen. Short-lived, elevated access limits what a stolen account can do.

<a id="sec_1_3_5"></a>

### 1.3.5 Shared Scripts and Snippets

**Definition.** Shared scripts and snippets are small tools that engineers write for each other.

**Purpose.** They capture useful knowledge before it becomes a module.

**What it includes.** A repository for scripts with owners and reviews. Usage notes in each script. Tests for scripts that change the estate. Promotion of popular scripts into modules or pipelines.

**Why it is needed.** Scripts on personal laptops leave with their authors. A shared, reviewed repository keeps them and shows which deserve to become real tools.

**Example.** In year 2, the retailer gave every infrastructure repository a development container. Setup time for a new engineer fell from about eight days to one day.

<a id="tbl-1-1"></a>



Table 1.1: Market examples of infrastructure engineering tools (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Infrastructure code tools | <span data-product="opentofu">OpenTofu</span>, <span data-product="pulumi">Pulumi</span>, <span data-product="terraform">Terraform</span> | Licence, languages and state handling |
| Configuration management | <span data-product="ansible">Ansible</span>, <span data-product="chef">Chef</span>, <span data-product="puppet">Puppet</span>, <span data-product="salt">Salt</span> | Agent or agentless model and language |
| Development containers | <span data-product="coder">Coder</span>, <span data-product="dev-containers">Dev Containers</span>, <span data-product="github-codespaces">GitHub Codespaces</span> | Local or hosted, editor support |
| Kubernetes clients and tools | <span data-product="k9s">k9s</span>, <span data-product="kubectl">kubectl</span>, <span data-product="lens">Lens</span> | Interface, licence and plugins |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Keys on laptops. Engineers keep long-lived cloud keys in configuration files to save time. One stolen laptop exposes production. Use single sign-on with short-lived credentials and remove stored keys.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where engineers run their tools.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Managed laptops with pinned tools | Small teams and simple estates | Familiar; versions drift between laptops |
> | Development containers on laptops | Most teams | Same tools as pipelines; needs container runtime |
> | Hosted remote environments | Regulated estates or untrusted devices | Strong control; depends on network and cost |

<a id="sec-working-as-code"></a>

## 1.4 Working as Code

Code is the main working material of infrastructure engineers. This section describes the practices that make code safe to change. <a href="#fig-1-4">Figure 1.4</a> follows a change from a branch to the running estate and back.



<a id="fig-1-4"></a>

![The working-as-code loop: from a change in a branch to the running estate and back](../../assets/diagrams/rendered/ch01-code.png)

*Figure 1.4: The working-as-code loop: from a change in a branch to the running estate and back*



<a id="sec_1_4_1"></a>

### 1.4.1 Infrastructure as Code

**Definition.** <span data-term="infrastructure-as-code">Infrastructure as code</span> is the practice of defining infrastructure in machine-readable files that tools apply to create and change it.

**Purpose.** It makes infrastructure reproducible, reviewable and testable.

**What it includes.** Declarative definitions of resources. Version control for every change. Modules for repeated patterns. Pipelines that apply changes. State that records what the tool manages. Part II of this book covers infrastructure as code in depth.

**Why it is needed.** Code alone is not enough. Changes made in consoles beside the code create drift that the next apply may undo.

<a id="sec_1_4_2"></a>

### 1.4.2 Version Control for Everything

**Definition.** Version control for everything means keeping code, configuration, policies, runbooks and diagrams in repositories.

**Purpose.** It gives every change an author, a reason and a way back.

**What it includes.** Infrastructure code and module libraries. Configuration files for devices and clusters. Policies as code. Runbooks and decision records in Markdown. Pipeline definitions. Protected main branches.

**Why it is needed.** A change without a commit has no author and no history. When it breaks something, nobody knows what to revert.

<a id="sec_1_4_3"></a>

### 1.4.3 Review and Pair Work

**Definition.** Review is the inspection of each change by another engineer before it reaches the estate.

**Purpose.** It catches mistakes and spreads knowledge.

**What it includes.** Pull requests for every change. The plan output attached to the request. Checklists for risky changes. Pair work for large or urgent changes. Reviews of changes written by coding agents. <a href="ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">Chapter 20</a> covers agent changes.

**Why it is needed.** Reviews that only check style miss the risky part, which is what the change will do. The plan output shows that directly.

<a id="sec_1_4_4"></a>

### 1.4.4 Pipelines as the Only Path to Production

**Definition.** A pipeline as the only path to production means that production changes are applied by automation, not by people.

**Purpose.** It ensures every change was reviewed and tested.

**What it includes.** Pipelines with their own workload identities. Plan, approval and apply stages. Production applies only from the main branch. Break-glass access for emergencies, recorded and reviewed. <a href="ch09-gitops-for-infrastructure.md#sec-gitops">Chapter 9</a> describes emergency changes.

**Why it is needed.** A single engineer with production rights can bypass every review. When the pipeline is the only writer, reviews and tests cannot be skipped.

<a id="sec_1_4_5"></a>

### 1.4.5 Immutable Infrastructure

**Definition.** <span data-term="immutable-infrastructure">Immutable infrastructure</span> is the practice of replacing servers and containers with new ones built from updated images instead of changing them in place.

**Purpose.** It removes configuration drift and makes rollback a redeploy.

**What it includes.** Images built by pipelines. New instances or pods for every change. Old instances removed after traffic moves. State kept outside the instance. Exceptions for systems that cannot be replaced easily.

**Why it is needed.** A server patched by hand for three years is unique and fragile. A server rebuilt every week from an image is ordinary and replaceable.

**Example.** In year 2, the retailer made the pipeline the only writer to production accounts. Engineers kept read access and elevated for incidents through break-glass roles.

> [!WARNING]
>
> ### Common Pitfall
>
> Code beside clicks. Teams adopt infrastructure code but still fix urgent problems in consoles. The next pipeline run undoes the fix or fails on drift. Make the console read-only for production and bring every fix back into code.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how production changes are applied.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Engineers apply from workstations | Very small estates | Fast; no guarantee of review |
> | Pipelines apply after approval | Most estates | Reviewed and recorded; pipeline becomes critical |
> | Reconciliation from Git | Kubernetes and estates with GitOps | Continuous correction of drift; needs tooling and discipline |

<a id="sec-teams"></a>

## 1.5 Teams and Responsibilities

Infrastructure engineering is shared among several teams. This section describes common team types and how they divide the work. <a href="#fig-1-5">Figure 1.5</a> shows the infrastructure teams and the delivery teams they serve.



<a id="fig-1-5"></a>

![Infrastructure teams serving delivery teams](../../assets/diagrams/rendered/ch01-teams.png)

*Figure 1.5: Infrastructure teams serving delivery teams*



<a id="sec_1_5_1"></a>

### 1.5.1 Team Types

**Definition.** Infrastructure team types are the common ways to group engineers around products and skills.

**Purpose.** They give each shared product a home.

**What it includes.** Cloud foundation teams own accounts, identity integration and guardrails. Platform teams own clusters and shared runtimes. Network teams own hubs, links, DNS and devices. Edge teams own site and store infrastructure. Tooling teams own pipelines, observability and diagnostics. Enabling teams coach other teams in new skills for a limited time.

**Why it is needed.** One large infrastructure team becomes a queue. Teams aligned to products can own their roadmap and their service levels.

<a id="sec_1_5_2"></a>

### 1.5.2 Who Builds, Runs and Repairs

**Definition.** The build, run and repair split is the agreement on which team creates, operates and fixes each component.

**Purpose.** It removes gaps in on-call and ownership.

**What it includes.** A responsibility table per product. On-call rotas per team. Escalation paths between teams. Hand-over criteria from build to run. Joint incident reviews.

**Why it is needed.** “You build it, you run it” works when the team has the skills and the rota. When they lack them, the split must be explicit, or incidents fall between teams.

<a id="sec_1_5_3"></a>

### 1.5.3 Working with Delivery Teams

**Definition.** Working with delivery teams is the relationship between infrastructure teams and the teams that build applications.

**Purpose.** It makes infrastructure useful to the people who consume it.

**What it includes.** Self-service modules and templates. Office hours and chat channels. Shared repositories for requests. Documentation written for users. Feedback surveys. An interaction mode agreed per team pair: collaboration while a product is new, then self-service through the platform, and facilitation when an enabling team spreads skills, as <span data-source="skelton-2025-team-topologies-organizing">Skelton and Pais</span> describe.

**Why it is needed.** Infrastructure teams that only answer tickets become bottlenecks. Self-service with good defaults lets delivery teams move without waiting.

<a id="sec_1_5_4"></a>

### 1.5.4 Skills and Learning

**Definition.** Infrastructure skills are the knowledge areas that engineers need across systems, networks, code and diagnosis.

**Purpose.** They keep the team able to build and repair what it owns.

**What it includes.** Linux and Windows administration. Networking from packets to routing. Programming for automation. Kubernetes internals. Cloud services of the providers in use. Diagnosis under pressure. Rotations between teams to spread knowledge.

**Why it is needed.** Teams that specialize too narrowly cannot diagnose problems that cross layers. Most hard incidents cross at least two of them.

<a id="sec_1_5_5"></a>

### 1.5.5 Measures of Infrastructure Engineering

**Definition.** Measures of infrastructure engineering are the indicators that show whether the teams deliver reliably and improve.

**Purpose.** They guide where to invest effort.

**What it includes.** Lead time for standard requests. Change lead time, deployment frequency, change failure rate, deployment rework rate and failed deployment recovery time, as <span data-source="dora-research-program">DORA</span> defines them. Share of resources from code. Toil share. Drift findings. Satisfaction of delivery teams.

**Why it is needed.** Counting tickets closed rewards busy work. Lead time, failure rate and toil show whether the estate is getting easier to run.

**Example.** The retailer measured lead time for a new account at two to three weeks in year 0. After account vending from code, it fell to under an hour for non-production and a day for production. The change failure rate for infrastructure changes fell from about 14 % to 5 % by year 3.

> [!WARNING]
>
> ### Common Pitfall
>
> On-call without ownership. A central operations team carries the pager for clusters it did not build and cannot change. Every incident waits for the builders. Put builders on call for what they own, or give operators the right to change it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how infrastructure teams are organized.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One central infrastructure team | Small organizations | Simple; becomes a queue as demand grows |
> | Teams by product | Mid-size and large estates | Clear ownership; needs coordination between teams |
> | Embedded engineers in delivery teams | Few large products with unusual needs | Close to users; risks duplicated work and drift |

*Developed as a case:* [Forty-eight engineers as product teams, 7,400 resources brought into code, and two accounts vended into one range](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/infrastructure-as-code/index.html).

<a id="sec-retailer-team"></a>

## 1.6 Worked Example — The Infrastructure Team of the Retailer

**Context and constraints.** In year 0 the retailer ran about 1,900 instances across its data centre, cloud and stores, plus a small colocation estate. Infrastructure staff worked in three groups: servers, network and cloud. Most work arrived as tickets. New accounts took two to three weeks. In year 1, about 40 % of cloud resources had been created by hand.

**Approach.** The head of infrastructure reorganized the groups into five product teams plus server operations, which would shrink as the data centre closed. Each team got an owner, a backlog and service levels. Engineers measured toil for two weeks before choosing automation work.

<a id="tbl-1-2"></a>



Table 1.2: The retailer’s infrastructure teams in year 1

| Team | Engineers year 1 | Main products | Main source of toil |
|:---|:---|:---|:---|
| Cloud foundation | 8 | Accounts, guardrails, identity integration | Account requests |
| Kubernetes platform | 6 | Shared clusters, add-ons | Cluster upgrades |
| Network | 12 | Hubs, links, DNS, store networks | Firewall rule changes |
| Store and edge | 10 | Store servers and edge clusters | Store server patching |
| Observability and tooling | 6 | Pipelines, monitoring, diagnostics | Certificate renewals |
| Server operations | 6 | Data centre servers until exit | Patching and restores |



**Decisions.** Production changes went only through pipelines from year 2. Every repository received a development container. Toil was capped at half of each engineer’s time. The first automation targets were account vending, certificate renewal and image rebuilds. <a href="#fig-1-6">Figure 1.6</a> shows the retailer’s teams in year 1 and their first three automation targets.



<a id="fig-1-6"></a>

![The retailer’s infrastructure teams in year 1, with the first three automation targets](../../assets/diagrams/rendered/ch01-org.png)

*Figure 1.6: The retailer’s infrastructure teams in year 1, with the first three automation targets*



**Failure scenario.** The new teams agreed on ownership but not on on-call. In month 7, the managed service provider that operated the store routers applied a change for the network team. It broke the store edge clusters’ access to the registry. The store and edge team was paged but could not see or roll back the change. The outage lasted 2 hours 10 minutes in the 12 pilot stores, which sold through offline tills.

**Outcome.** The teams wrote a responsibility table for every shared product and gave the edge team read access to network changes. Network changes affecting stores required a review by the edge team. By year 3, toil had fallen from about 55 % to 30 % of engineering time. About 97 % of cloud resources came from code.

> [!NOTE]
>
> ### Review Checklist — Infrastructure Engineering Foundations
>
> - □ Every shared infrastructure component has an owner, users and a backlog.
> - □ Toil is measured and capped, and the largest sources are automated first.
> - □ Standard requests go through self-service; tickets are for exceptions.
> - □ Every resource has a lifecycle state and a link to its source code.
> - □ Engineers use pinned tools, ideally in development containers shared with pipelines.
> - □ No long-lived cloud keys are stored on workstations.
> - □ Production changes are applied by pipelines after review.
> - □ Each product has a responsibility table for build, run and repair.

*Developed as a case:* [Forty-eight engineers as product teams, 7,400 resources brought into code, and two accounts vended into one range](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/infrastructure-as-code/index.html).

<a id="sec_1_7"></a>

## 1.7 Chapter Review

<a id="sec_1_7_1"></a>

### 1.7.1 Key Takeaways

- Infrastructure engineering builds, runs and changes infrastructure through repeatable, tested methods.
- Treating shared infrastructure as a product keeps it owned and current.
- Every resource moves from request to retirement, and the inventory records each stage.
- A shared toolbox and a protected workstation make engineers consistent and safe.
- Code, review, pipelines and immutable infrastructure make changes reproducible and reversible.
- Product-aligned teams with explicit build, run and repair split remove gaps in ownership.

<a id="sec_1_7_2"></a>

### 1.7.2 Review Questions

1.  What share of your engineers’ time goes to toil, and what are its three largest sources?
2.  Which resources in your estate were created by hand and have no code?
3.  How long does a new engineer need to make a first reviewed change?
4.  Can any engineer change production without a pipeline today?
5.  Who is paged when a network change breaks a cluster?

<a id="sec_1_8"></a>

## 1.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture): infrastructure in the solution architect’s view.
- *Secure Software Delivery Handbook*, [Chapter 16](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch16-infrastructure-as-code-security.md#sec-iac-security) (Infrastructure as Code Security): securing infrastructure code and its pipelines.
- <span data-source="morris-infrastructure-as-code">Kief Morris</span>, *Infrastructure as Code*: principles and patterns for infrastructure code.
- <span data-source="beyer-2016-site-reliability-engineering">Beyer et al.</span>, *Site Reliability Engineering*: toil, on-call and reliability practices.
- <span data-source="dora-research-program">DORA</span>: measures of software delivery performance that apply to infrastructure changes.

---

← [The Infrastructure Engineer Role](../front-matter/infrastructure-engineer-role.md) · [Contents](../../README.md) · [2. Linux and Cloud Administration](ch02-linux-and-cloud-administration.md) →
