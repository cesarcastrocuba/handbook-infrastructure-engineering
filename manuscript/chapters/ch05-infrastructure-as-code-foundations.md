← [4. Virtualization in Practice](ch04-virtualization-in-practice.md) · [Contents](../../README.md) · [6. Modules, Environments and Repositories](ch06-modules-environments-and-repositories.md) →

<a id="sec-iac-foundations"></a>

# 5. Infrastructure as Code Foundations

Infrastructure as code turns the estate into files that can be read, reviewed, tested and applied again. It is the base of every later chapter in this book. This chapter explains the difference between declarative and imperative code, and why state and drift matter so much. It then compares tools and languages, describes providers and modules, and sets out principles of good infrastructure code. It closes with the retailer’s move from console clicks to code.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Resources are created in consoles and nobody can rebuild them.
> - Two environments that should be the same behave differently.
> - An apply of infrastructure code deletes something nobody expected.
> - State files sit on laptops or in shared folders without locks.
> - Teams argue about which tool or language to standardize on.

> [!TIP]
>
> ### Key Takeaway
>
> Declarative code describes the desired estate and lets a tool work out the changes. State records what the tool manages, and drift is any difference between state, code and reality. Tools differ in language, licence and state handling more than in what they can create. Providers connect tools to platforms; modules package repeated patterns. Good infrastructure code is small, explicit, tested and boring.

<a id="sec-declarative-imperative"></a>

## 5.1 Declarative and Imperative

Infrastructure code comes in two styles. This section explains each and where it fits. <a href="#fig-5-1">Figure 5.1</a> contrasts describing the end state with listing the steps.



<a id="fig-5-1"></a>

![Declarative and imperative styles: describing the end state versus listing the steps](../../assets/diagrams/rendered/ch05-styles.png)

*Figure 5.1: Declarative and imperative styles: describing the end state versus listing the steps*



<a id="sec_5_1_1"></a>

### 5.1.1 Declarative Code

**Definition.** <span data-term="declarative-infrastructure-code">Declarative infrastructure code</span> describes the desired end state of resources and leaves the tool to work out how to reach it.

**Purpose.** It makes code readable as a description of the estate and safe to apply again.

**What it includes.** Resources with their properties. Relationships between resources. A plan that shows creations, changes and deletions. Repeated applies that change nothing when the estate matches. Tools that compute dependencies.

**Why it is needed.** Declarative code can be read as documentation of what exists. Applying it twice gives the same result, which makes recovery and review simpler.

<a id="sec_5_1_2"></a>

### 5.1.2 Imperative Code

**Definition.** Imperative infrastructure code lists the steps to change the estate, in order.

**Purpose.** It handles tasks that are naturally sequences, such as migrations and recovery steps.

**What it includes.** Scripts calling cloud APIs or command lines. Configuration steps on servers. Workflows with conditions and loops. Checks before each step.

**Why it is needed.** Imperative scripts must handle every possible starting state. Run twice, a script that creates a resource may create two. Make each step check before it acts.

<a id="sec_5_1_3"></a>

### 5.1.3 Idempotence

**Definition.** <span data-term="idempotence">Idempotence</span> is the property of an operation that gives the same result whether it runs once or many times.

**Purpose.** It makes automation safe to retry and repeat.

**What it includes.** Checks for existing resources before creation. Desired-state comparisons. Unique names or identifiers. Retries without side effects. Tests that run code twice.

**Why it is needed.** Pipelines fail and retry. Non-idempotent steps turn a retry into duplicate resources or broken configuration.

<a id="sec_5_1_4"></a>

### 5.1.4 General-Purpose Languages for Infrastructure

**Definition.** General-purpose languages for infrastructure define resources in programming languages that a tool turns into a declarative model.

**Purpose.** They give loops, functions, types and tests to teams that know those languages.

**What it includes.** Libraries that represent resources as objects. Programs that produce a desired state. Unit tests in the same language. Package managers for sharing. A plan step like declarative tools.

**Why it is needed.** Full languages allow clever code that reviewers cannot follow. Keep infrastructure programs as plain as declarative files.

<a id="sec_5_1_5"></a>

### 5.1.5 When to Use Each Style

**Definition.** Choosing a style is matching declarative or imperative code to the task.

**Purpose.** It avoids forcing every task into one model.

**What it includes.** Declarative for long-lived resources. Imperative for one-time migrations and runbooks. Reconciliation for continuous enforcement. Configuration management for inside servers. Clear boundaries between them.

**Why it is needed.** Imperative scripts that slowly replace declarative code bring back drift. Keep scripts for tasks that are really sequences.

**Example.** In year 0, the retailer’s cloud team used three methods side by side: consoles, shell scripts and declarative code for a few accounts. Nobody could say which method had created a given resource.

> [!WARNING]
>
> ### Common Pitfall
>
> The script that creates twice. A provisioning script fails halfway and is run again. It creates a second database and a second set of firewall rules. Use declarative tools for resources and make every script step check before it acts.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which style each kind of work uses.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Declarative files | Long-lived cloud and network resources | Readable and repeatable; needs state management |
> | General-purpose language programs | Teams with strong programming skills and complex logic | Expressive and testable; risk of clever code |
> | Imperative scripts | Migrations, recovery steps and one-time tasks | Natural for sequences; must be idempotent |

<a id="sec-state-drift"></a>

## 5.2 State and Drift

Declarative tools must know what they manage. This section describes state, how to protect it and how to find drift. <a href="#fig-5-2">Figure 5.2</a> compares code, state and reality, and marks drift as any difference.



<a id="fig-5-2"></a>

![Three views of a resource: code, state and reality; drift is any difference between them](../../assets/diagrams/rendered/ch05-state.png)

*Figure 5.2: Three views of a resource: code, state and reality; drift is any difference between them*



<a id="sec_5_2_1"></a>

### 5.2.1 State

**Definition.** <span data-term="infrastructure-state">Infrastructure state</span> is the record a declarative tool keeps of the resources it manages and their last known properties.

**Purpose.** It maps code to real resources so the tool can plan changes.

**What it includes.** Resource identifiers and attributes. Dependencies. Outputs used by other code. Versions of the tool and providers. Sensitive values in some tools.

**Why it is needed.** Without state, a tool cannot tell its resources from anyone else’s. Lost or corrupted state turns the next apply into a guess.

<a id="sec_5_2_2"></a>

### 5.2.2 Remote State and Locking

**Definition.** Remote state is state stored in a shared, durable backend with locks that stop two applies at once.

**Purpose.** It lets teams and pipelines work on the same estate safely.

**What it includes.** Object storage or a managed state service. Locks during plan and apply. Encryption at rest. Versioning for recovery. Access limited to pipelines and a few engineers.

**Why it is needed.** State on a laptop is lost with the laptop. Two applies without a lock can corrupt state or create duplicates.

<a id="sec_5_2_3"></a>

### 5.2.3 Sensitive Values in State

**Definition.** Sensitive values in state are secrets and private data that tools write into state files.

**Purpose.** Knowing they are there leads to protecting state like a secret store.

**What it includes.** Passwords and keys generated by resources. Connection strings. Encryption of state backends. Restricted read access. Secrets moved to a vault and referenced instead. <a href="ch06-modules-environments-and-repositories.md#sec-modules-environments">Chapter 6</a> covers secrets in infrastructure code.

**Why it is needed.** Many teams protect code carefully and leave state readable by everyone. State often holds more secrets than code.

<a id="sec_5_2_4"></a>

### 5.2.4 Drift

**Definition.** <span data-term="drift">Drift</span> is any difference between the code, the state and the real resources.

**Purpose.** Detecting it shows where the estate no longer matches its definition.

**What it includes.** Changes made in consoles. Changes made by other tools or by the provider. Resources deleted outside the tool. Scheduled plans that report differences. Reports to owners.

**Why it is needed.** Drift found at the next apply surprises the person applying. Drift found by a nightly plan can be handled calmly.

<a id="sec_5_2_5"></a>

### 5.2.5 Handling Drift

**Definition.** Handling drift is deciding whether to bring code to reality or reality back to code.

**Purpose.** It keeps the code the single description of the estate.

**What it includes.** Revert when the change was a mistake. Update code when the change was needed. Import resources created outside the tool. Ignore rules only for properties managed elsewhere. A record of each decision.

**Why it is needed.** Ignoring drift by adding ignore rules hides it permanently. Use ignore rules only for properties another system really owns.

**Example.** In year 2, the retailer’s nightly plans found drift in about 6 % of its infrastructure stacks each week. Most came from emergency fixes in consoles that were never written back into code.

> [!WARNING]
>
> ### Common Pitfall
>
> State in a shared folder. A team keeps state on a network share without locks. Two engineers apply at once and one apply deletes resources the other just created. Use a remote backend with locking and give write access only to pipelines.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where infrastructure state lives.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Object storage with locks | Most teams using open-source tools | Cheap and controllable; team runs it |
> | A managed state service | Teams wanting history, policies and runs in one place | Less to run; subscription and vendor reliance |
> | Provider-managed state | Provider-native tools | Nothing to run; tied to one provider |

*Developed as a case:* [Forty-eight engineers as product teams, 7,400 resources brought into code, and two accounts vended into one range](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/infrastructure-as-code/index.html).

<a id="sec-tools"></a>

## 5.3 Tools and Languages

Many tools can describe infrastructure. This section compares them on what matters for an enterprise. <a href="#fig-5-3">Figure 5.3</a> places the tools by provider scope and by kind of language.



<a id="fig-5-3"></a>

![Infrastructure code tools by scope: one provider or many, configuration language or programming language](../../assets/diagrams/rendered/ch05-tools.png)

*Figure 5.3: Infrastructure code tools by scope: one provider or many, configuration language or programming language*



<a id="sec_5_3_1"></a>

### 5.3.1 Multi-Provider Tools

**Definition.** Multi-provider tools manage resources in many clouds, platforms and services through plug-in providers.

**Purpose.** They let one tool and workflow cover a mixed estate.

**What it includes.** A configuration or programming language. Providers for clouds, network devices, DNS, identity and SaaS. Shared state handling. Large ecosystems of modules. Licence terms of the tool itself.

**Why it is needed.** Coverage of a provider’s newest services may lag. Check that the services the estate uses are supported well.

<a id="sec_5_3_2"></a>

### 5.3.2 Provider-Native Tools

**Definition.** Provider-native tools are the infrastructure code services and languages offered by one cloud provider.

**Purpose.** They support the provider’s services early and need no separate state.

**What it includes.** Templates or languages per provider. State managed by the provider. Deep integration with the provider’s console and policies. No coverage of other providers or services.

**Why it is needed.** Native tools fit single-provider estates well. In mixed estates they create a second workflow for every other platform.

<a id="sec_5_3_3"></a>

### 5.3.3 Kubernetes-Based Control Planes

**Definition.** Kubernetes-based control planes manage cloud resources through custom resources reconciled by controllers.

**Purpose.** They bring continuous reconciliation and Kubernetes tools to cloud infrastructure.

**What it includes.** Custom resources for cloud services. Controllers that create and correct resources. Compositions that bundle resources into higher-level offerings. GitOps delivery. Chapter 13 describes managing cloud resources from Kubernetes.

**Why it is needed.** Control planes correct drift continuously, which is powerful and unforgiving. A wrong definition is enforced as faithfully as a right one.

<a id="sec_5_3_4"></a>

### 5.3.4 Licences and Governance of Tools

**Definition.** The licence and governance of a tool are the terms under which it can be used and the body that controls its future.

**Purpose.** They decide whether the tool can be relied on for years.

**What it includes.** Open-source licences and their conditions. Source-available licences with restrictions. Foundations or single companies as stewards. Forks and their communities. The *Enterprise Cloud Strategy Handbook*, <a href="ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">Chapter 20</a> (Infrastructure Standards and Lifecycle), keeps the approved list.

**Why it is needed.** A licence change can turn a free tool into a commercial question overnight. <a href="ch23-evolving-infrastructure-code.md#sec-evolving-infrastructure-code">Chapter 23</a> describes how to handle such changes.

<a id="sec_5_3_5"></a>

### 5.3.5 Choosing a Standard Tool

**Definition.** Choosing a standard tool is the decision on which infrastructure code tool most teams use by default.

**Purpose.** It concentrates modules, skills and pipelines on one tool.

**What it includes.** Coverage of the providers in use. Language fit with team skills. State handling and locking. Licence and stewardship. Testing and policy support. Migration cost from current tools.

**Why it is needed.** Allowing every team its own tool fragments modules and skills. One default with documented exceptions keeps the estate coherent.

**Example.** The retailer chose one multi-provider declarative tool as its default in year 1. Provider-native templates remained for two older accounts until they were rebuilt.

<a id="tbl-5-1"></a>



Table 5.1: Market examples of infrastructure code tools (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Multi-provider tools | <span data-product="opentofu">OpenTofu</span>, <span data-product="pulumi">Pulumi</span>, <span data-product="terraform">Terraform</span> | Language, licence and state handling |
| Provider-native tools | <span data-product="aws-cloudformation">AWS CloudFormation</span>, <span data-product="aws-cdk">AWS CDK</span>, <span data-product="azure-bicep">Azure Bicep</span> | Provider covered, language and features |
| Kubernetes-based control planes | <span data-product="crossplane">Crossplane</span> | Provider coverage and composition model |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> A tool per team. Each team picks its favourite tool. Modules cannot be shared, pipelines multiply and nobody can help another team. Choose one default tool and allow exceptions only with a reason.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the default infrastructure code tool.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | A multi-provider declarative tool | Estates with several providers and services | One workflow; coverage lag for new services |
> | A provider-native tool | Single-provider estates | Early service support; second workflow for others |
> | A programming-language tool | Teams with strong developers | Expressive; needs discipline in reviews |

<a id="sec-providers-modules"></a>

## 5.4 Providers and Modules

Tools reach platforms through providers and reuse patterns through modules. This section describes both. <a href="#fig-5-4">Figure 5.4</a> packages resources in modules and composes modules into stacks.



<a id="fig-5-4"></a>

![Modules package resources behind an interface; stacks compose modules for one environment](../../assets/diagrams/rendered/ch05-modules.png)

*Figure 5.4: Modules package resources behind an interface; stacks compose modules for one environment*



<a id="sec_5_4_1"></a>

### 5.4.1 Providers

**Definition.** A provider is the plug-in that lets an infrastructure code tool manage resources on one platform through its API.

**Purpose.** It translates resource definitions into API calls.

**What it includes.** Providers for clouds, network devices, DNS, identity and monitoring. Versions pinned in code. Authentication from workload identities. Lock files with checksums. Upgrade testing.

**Why it is needed.** A provider upgrade can change how resources behave. Pin versions and upgrade deliberately with a plan review.

<a id="sec_5_4_2"></a>

### 5.4.2 Modules

**Definition.** An <span data-term="infrastructure-module">infrastructure module</span> is a reusable package of resources with defined inputs and outputs.

**Purpose.** It encodes a pattern once so that teams reuse it instead of copying.

**What it includes.** Inputs with types, defaults and validation. Resources that implement the pattern. Outputs for other modules. Documentation and examples. Versions and release notes. Chapter 6 covers module interfaces.

**Why it is needed.** Copied code diverges within months. A versioned module lets fixes reach every user through an upgrade.

<a id="sec_5_4_3"></a>

### 5.4.3 Stacks

**Definition.** A stack is a unit of infrastructure code applied together, with its own state.

**Purpose.** It limits the blast radius of each apply.

**What it includes.** One stack per solution and environment, or per layer. Small enough to plan quickly. Clear dependencies between stacks. Outputs shared through remote state or parameters. Separate pipelines per stack.

**Why it is needed.** A single stack for a whole estate makes every plan slow and every apply risky. Small stacks keep changes contained.

<a id="sec_5_4_4"></a>

### 5.4.4 Dependencies between Stacks

**Definition.** Dependencies between stacks are the values one stack needs from another, such as network identifiers.

**Purpose.** They connect layers without merging them.

**What it includes.** Outputs published by lower layers. Lookups by name or tags. Parameter stores. Ordering of applies across stacks. Contracts for outputs that other teams use.

**Why it is needed.** Reaching into another stack’s state file couples stacks tightly. Publish only the outputs others need.

<a id="sec_5_4_5"></a>

### 5.4.5 Importing Existing Resources

**Definition.** Importing is bringing a resource that already exists under the management of infrastructure code.

**Purpose.** It brings hand-made resources under control without rebuilding them.

**What it includes.** Import commands or import blocks. Generated code as a starting point. Review of generated code before use. A plan that shows no changes after import. Batches by account or service.

**Why it is needed.** Generated code copies every default and quirk of the resource. Clean it before merging, or it becomes unreadable debt.

**Example.** By year 3 the retailer’s module library held about 600 modules. About 70 were used by more than five teams; the rest were small or solution-specific.

> [!WARNING]
>
> ### Common Pitfall
>
> The mega-stack. One stack holds the network, clusters and databases of every environment. A plan takes 25 minutes and an unrelated change risks the hub. Split stacks by layer, solution and environment.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to divide infrastructure code into stacks.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By environment only | Small estates | Few stacks; each apply touches much |
> | By layer and environment | Shared foundations with many solutions | Clear ownership; needs output contracts |
> | By solution, layer and environment | Large estates | Small blast radius; more pipelines to run |

<a id="sec-principles"></a>

## 5.5 Principles of Good Infrastructure Code

Infrastructure code lasts years and is read under pressure. This section sets out principles that keep it safe. <a href="#fig-5-5">Figure 5.5</a> pairs each principle of good code with the practice that carries it.



<a id="fig-5-5"></a>

![Principles of good infrastructure code and the practice that carries each](../../assets/diagrams/rendered/ch05-principles.png)

*Figure 5.5: Principles of good infrastructure code and the practice that carries each*



<a id="sec_5_5_1"></a>

### 5.5.1 Explicit over Clever

**Definition.** Explicit code states what it creates in a way a reviewer can follow without running it.

**Purpose.** It keeps reviews meaningful and incidents readable.

**What it includes.** Plain resource definitions. Few levels of nesting. Clear names. Comments for reasons, not for what code does. Limits on loops and conditionals.

**Why it is needed.** Clever code saves lines and costs hours. Infrastructure code is read most often during incidents.

<a id="sec_5_5_2"></a>

### 5.5.2 Small and Frequent Changes

**Definition.** Small and frequent changes apply infrastructure updates in small batches, often.

**Purpose.** They make each plan easy to review and each failure easy to trace.

**What it includes.** Short-lived branches. One concern per pull request. Frequent applies through pipelines. Feature flags or variables for staged rollouts.

**Why it is needed.** Large batches hide risky changes among safe ones. Small batches show exactly what changed when something breaks.

<a id="sec_5_5_3"></a>

### 5.5.3 Pinned and Reproducible

**Definition.** Reproducible infrastructure code gives the same plan from the same code at any time.

**Purpose.** It removes surprises caused by changing versions.

**What it includes.** Pinned tool, provider and module versions. Lock files with checksums. Development containers with fixed tools. Images referenced by digest.

**Why it is needed.** Unpinned providers upgrade silently and change behaviour. Pinning makes upgrades deliberate.

<a id="sec_5_5_4"></a>

### 5.5.4 Disposable Environments

**Definition.** Disposable environments are environments that can be destroyed and rebuilt from code at any time.

**Purpose.** They prove that code really describes the estate.

**What it includes.** Test environments built and destroyed often. Data kept outside disposable parts. Rebuild tests for production layers. <a href="ch09-gitops-for-infrastructure.md#sec-gitops">Chapter 9</a> describes rebuilding environments.

**Why it is needed.** An environment never rebuilt hides manual steps. Rebuilding it shows them.

<a id="sec_5_5_5"></a>

### 5.5.5 Security in Code

**Definition.** Security in infrastructure code is the set of controls written into modules and checked before apply.

**Purpose.** It prevents insecure configurations from reaching the estate.

**What it includes.** Secure defaults in modules. Policies as code that block risky settings. Secret scanning. Least-privilege pipeline identities. Reviews for security-relevant changes. <a href="ch08-testing-infrastructure-code.md#sec-testing-iac">Chapter 8</a> covers policy as code.

**Why it is needed.** Insecure settings copied once spread everywhere. Secure defaults in shared modules fix them once.

**Example.** The retailer wrote its infrastructure code guide on two pages in year 1. Its first rule was “a reviewer must understand the plan without running the code.”

> [!WARNING]
>
> ### Common Pitfall
>
> Unpinned providers. A pipeline picks up a new provider version on a Monday. It changes the default of a property and plans to replace 40 load balancer listeners. Pin providers and upgrade them in reviewed changes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how strictly versions are pinned.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pin major versions only | Early adoption, few users | Gets fixes automatically; surprises possible |
> | Pin exact versions with lock files | Most estates | Reproducible; needs an upgrade routine |
> | Pin exact versions and mirror providers | Regulated or isolated estates | Fully controlled; mirror to maintain |

<a id="sec-clicks-to-code"></a>

## 5.6 Worked Example — From Click Operations to Code

**Context and constraints.** In year 1 about 40 % of the retailer’s cloud resources had been created in consoles. They included networks, databases and firewall rules. They sat in the 31 hand-built accounts; the 11 accounts added in wave 1 were already in code. Some had no owner tag. Production could not be stopped for rebuilds.

**Approach.** The cloud foundation team chose import over rebuild for long-lived resources and rebuild for simple ones. Each account was handled in a batch with its owning team. Generated code was cleaned before merging, and a plan with no changes was the acceptance test.

<a id="tbl-5-2"></a>



Table 5.2: Batches of the retailer’s move from click operations to code

| Batch | Accounts | Resources | Method | Weeks |
|:---|:---|:---|:---|:---|
| Shared network and DNS | 3 | About 1,100 | Import, then clean | 6 |
| Production solutions | 12 | About 3,400 | Import for data stores, rebuild for compute | 14 |
| Non-production | 14 | About 2,600 | Rebuild from modules | 8 |
| Sandbox and legacy | 2 | About 300 | Delete or document | 2 |



**Decisions.** After each batch, console write access was removed for that account. Nightly plans reported drift to owners. Emergency console changes required a follow-up pull request within two working days. <a href="#fig-5-6">Figure 5.6</a> follows the import batches by account and the failure in the first batch.



<a id="fig-5-6"></a>

![The import programme: batches by account, with console access removed after each. Dashed: the failure found in the first batch](../../assets/diagrams/rendered/ch05-import.png)

*Figure 5.6: The import programme: batches by account, with console access removed after each. Dashed: the failure found in the first batch*



**Failure scenario.** In the first batch an engineer cleaned generated code by removing properties that matched provider defaults. One property was a DNS record’s time to live, whose provider default differed from the value set by hand. The apply changed 220 records from 300 seconds to one hour, which slowed a planned failover test.

**Outcome.** The team kept every property of imported resources until a plan with no changes was reached, then simplified with plans between steps. By the end of year 2, about 90 % of cloud resources came from code; by year 3, about 97 %. Drift findings fell from about 6 % to 2 % of stacks a week.

> [!NOTE]
>
> ### Review Checklist — Infrastructure as Code Foundations
>
> - □ Long-lived resources are defined in declarative code.
> - □ Scripts are idempotent and used for real sequences only.
> - □ State lives in a remote, locked, encrypted backend readable by few.
> - □ Nightly plans detect drift and report it to owners.
> - □ One default tool is chosen, with its licence and stewardship reviewed.
> - □ Stacks are small enough to plan quickly and limit blast radius.
> - □ Tool, provider and module versions are pinned with lock files.
> - □ Imported resources keep all properties until plans show no changes.

*Developed as a case:* [Forty-eight engineers as product teams, 7,400 resources brought into code, and two accounts vended into one range](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/infrastructure-as-code/index.html).

<a id="sec_5_7"></a>

## 5.7 Chapter Review

<a id="sec_5_7_1"></a>

### 5.7.1 Key Takeaways

- Declarative code describes the desired estate and is safe to apply again.
- State links code to real resources and must be protected like a secret store.
- Drift is any difference between code, state and reality; nightly plans find it early.
- Tools differ mostly in language, licence and state handling.
- Modules package patterns; small stacks limit what each apply can break.
- Good infrastructure code is explicit, small, pinned, tested and rebuildable.

<a id="sec_5_7_2"></a>

### 5.7.2 Review Questions

1.  What share of your cloud resources was created by hand?
2.  Where is your infrastructure state stored, and who can read it?
3.  How many of your stacks have drift tonight?
4.  How long does your slowest plan take, and why?
5.  When did a provider upgrade last change a plan unexpectedly?

<a id="sec_5_8"></a>

## 5.8 Further Reading

- *Secure Software Delivery Handbook*, [Chapter 16](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch16-infrastructure-as-code-security.md#sec-iac-security) (Infrastructure as Code Security): risks and controls for infrastructure code.
- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture): where infrastructure code fits in solution design.
- <span data-source="morris-infrastructure-as-code">Kief Morris</span>, *Infrastructure as Code*: stacks, modules and patterns.

---

← [4. Virtualization in Practice](ch04-virtualization-in-practice.md) · [Contents](../../README.md) · [6. Modules, Environments and Repositories](ch06-modules-environments-and-repositories.md) →
