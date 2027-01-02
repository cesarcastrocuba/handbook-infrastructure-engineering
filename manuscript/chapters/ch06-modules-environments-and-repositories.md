← [5. Infrastructure as Code Foundations](ch05-infrastructure-as-code-foundations.md) · [Contents](../../README.md) · [7. Configuration Management and Image Pipelines](ch07-configuration-management-and-image-pipelines.md) →

<a id="sec-modules-environments"></a>

# 6. Modules, Environments and Repositories

Infrastructure code grows from a few files to hundreds of repositories and modules. How it is organized decides how quickly teams can change it and how safely changes move to production. This chapter covers repository layouts, module interfaces and how changes are promoted between environments. It then covers secrets in infrastructure code and the landing zone as code. It closes with the retailer’s account vending from a pull request.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody can find which repository defines a given resource.
> - A module change breaks teams that did not expect it.
> - Production differs from test because each was edited separately.
> - Secrets appear in infrastructure repositories or state.
> - New accounts take weeks and are configured differently each time.

> [!TIP]
>
> ### Key Takeaway
>
> Repositories follow a layout that matches ownership. Modules have small, typed, versioned interfaces and are released like software. Environments differ only in declared values, and changes move through them in order. Secrets never live in code; code refers to them. The landing zone is code too, so new accounts come from a reviewed request, not a ticket.

<a id="sec-repository-layouts"></a>

## 6.1 Repository Layouts

Where code lives decides who can change it and how. This section describes common layouts and how to choose. <a href="#fig-6-1">Figure 6.1</a> shows the module library, the landing zone and one repository per solution.



<a id="fig-6-1"></a>

![A common repository layout: module library, landing zone, and one repository per solution](../../assets/diagrams/rendered/ch06-repos.png)

*Figure 6.1: A common repository layout: module library, landing zone, and one repository per solution*



<a id="sec_6_1_1"></a>

### 6.1.1 Monorepos and Many Repositories

**Definition.** A monorepo holds all infrastructure code in one repository; a multi-repository layout splits it by owner or purpose.

**Purpose.** The choice shapes ownership, reviews and pipeline design.

**What it includes.** Monorepos with folders per team and code owners. Many repositories with their own access and pipelines. Hybrid layouts with a shared module library. Search across repositories. Change detection for pipelines.

**Why it is needed.** A monorepo makes cross-cutting changes easy and permissions hard. Many repositories make ownership clear and cross-cutting changes slow.

<a id="sec_6_1_2"></a>

### 6.1.2 Layout by Layer

**Definition.** A layout by layer separates foundations, shared platforms and solutions into different repositories or folders.

**Purpose.** It matches code to the teams and change rates of each layer.

**What it includes.** Landing zone and organization policies. Shared networks and DNS. Platforms such as clusters. Solution infrastructure. Different reviewers and pipelines per layer.

**Why it is needed.** Foundations change rarely and affect everyone. Solution code changes daily and affects one team. Mixing them slows both.

<a id="sec_6_1_3"></a>

### 6.1.3 Code Owners and Reviews

**Definition.** Code owners are the people or teams that must approve changes to given paths in a repository.

**Purpose.** They route each change to the people who understand it.

**What it includes.** Owner files per path. Required approvals for protected branches. Security reviews for sensitive paths. Fallback owners for absences. Periodic review of the owner list.

**Why it is needed.** Without code owners, changes to shared networks can be approved by anyone. With them, the network team sees every change that touches its paths.

<a id="sec_6_1_4"></a>

### 6.1.4 Naming and Conventions

**Definition.** Naming conventions are the agreed rules for names of repositories, stacks, resources and tags.

**Purpose.** They let engineers and tools find things predictably.

**What it includes.** Patterns for resource names, including environment and region. Mandatory tags for owner, cost centre, environment and data class. Repository names by layer and solution. Checks in pipelines.

**Why it is needed.** Names chosen freely become a puzzle during incidents. A short convention checked by pipelines saves time every day.

<a id="sec_6_1_5"></a>

### 6.1.5 Documentation in Repositories

**Definition.** Documentation in repositories is the guidance kept beside the code it describes.

**Purpose.** It stays close to the code and changes with it.

**What it includes.** A readme per repository and module. Generated input and output tables. Decision records. Runbooks for the stack. Diagrams generated from code where possible.

**Why it is needed.** Documentation in a separate wiki drifts from the code. Documentation in the repository is reviewed with each change.

**Example.** The retailer chose a hybrid layout in year 1: one module library, one landing zone repository, one shared network repository and one repository per solution. By year 3 there were about 60 solution repositories.

> [!WARNING]
>
> ### Common Pitfall
>
> Everyone owns everything. A monorepo has no code owners. An application engineer approves a change to the transit hub, and routing breaks for every account. Assign code owners for shared paths.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how infrastructure code is split across repositories.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One monorepo with code owners | Small to mid-size teams with strong conventions | Easy cross-cutting changes; permissions need care |
> | One repository per layer and solution | Larger estates with many teams | Clear ownership; cross-cutting changes slower |
> | Hybrid with a shared module library | Most estates | Balanced; needs version discipline |

<a id="sec-module-interfaces"></a>

## 6.2 Modules and Their Interfaces

Modules are the main way to share infrastructure patterns. This section describes how to design and release them. <a href="#fig-6-2">Figure 6.2</a> shows a module’s typed inputs and outputs, with policies and defaults inside.



<a id="fig-6-2"></a>

![A module seen from outside: typed inputs and outputs, with policies and defaults inside](../../assets/diagrams/rendered/ch06-interface.png)

*Figure 6.2: A module seen from outside: typed inputs and outputs, with policies and defaults inside*



<a id="sec_6_2_1"></a>

### 6.2.1 Module Interfaces

**Definition.** A module interface is the set of inputs a module accepts and outputs it returns.

**Purpose.** It is the contract between module authors and users.

**What it includes.** Few inputs, with types and validation. Defaults that are safe. Outputs needed by other code only. Clear names. Documentation generated from the interface.

**Why it is needed.** A module with fifty inputs is a resource wrapper, not an abstraction. Fewer inputs with good defaults make modules easier to use and harder to misuse.

<a id="sec_6_2_2"></a>

### 6.2.2 Levels of Modules

**Definition.** Module levels distinguish small building-block modules from composite modules that assemble a whole pattern.

**Purpose.** They let teams reuse at the right size.

**What it includes.** Building blocks, such as a storage bucket with policies. Composites, such as a web service with network, balancer and database. Solution templates that combine composites. Rules on which level teams normally use.

**Why it is needed.** Only building blocks leave teams to assemble the same pattern differently. Only composites leave no room for unusual needs. Offer both.

<a id="sec_6_2_3"></a>

### 6.2.3 Versioning and Releases

**Definition.** Module versioning gives each release a version number that signals the kind of change.

**Purpose.** It lets users upgrade on their own schedule and know what to expect.

**What it includes.** Semantic versions: major for breaking, minor for features, patch for fixes. Release notes. Tags in the repository or a module registry. Deprecation notices before removal. Automated update requests to users.

**Why it is needed.** Modules referenced by branch change under their users. Versions make every change visible and deliberate.

<a id="sec_6_2_4"></a>

### 6.2.4 Testing Modules

**Definition.** Module testing checks that a module creates what it promises with each supported input.

**Purpose.** It protects every user from a broken release.

**What it includes.** Static checks and policies. Plan tests with example inputs. Integration tests that create and destroy real resources. Tests for upgrades from the previous version. <a href="ch08-testing-infrastructure-code.md#sec-testing-iac">Chapter 8</a> covers testing.

**Why it is needed.** An untested module change breaks many stacks at once. Tests in the module repository catch it before release.

<a id="sec_6_2_5"></a>

### 6.2.5 Module Ownership

**Definition.** Module ownership assigns each module to a team that maintains, documents and supports it.

**Purpose.** It keeps modules current and answers questions.

**What it includes.** An owner per module. Support channels. A backlog of requests. Removal of modules nobody uses. Reviews of popular modules each year.

**Why it is needed.** Modules without owners collect issues and age. Users then copy and fork them, and the library loses its purpose.

**Example.** By year 3 about 70 of the retailer’s 600 modules were used by more than five teams. Each of those had an owner, tests and automated update requests.

<a id="tbl-6-1"></a>



Table 6.1: Market examples of module orchestration and documentation tools (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Module wrappers and orchestration | <span data-product="terragrunt">Terragrunt</span>, <span data-product="terramate">Terramate</span> | Stack orchestration, code generation and licence |
| Module documentation | <span data-product="terraform-docs">terraform-docs</span> | Output formats and supported tools |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The fifty-input module. A module exposes every property of every resource it wraps. Users must understand all of them, and secure defaults are lost. Keep interfaces small and opinionated.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how modules are referenced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By branch | Prototypes only | Always latest; breaks without warning |
> | By version tag | Most estates | Deliberate upgrades; needs release discipline |
> | From a private registry with version constraints | Large estates | Discoverable and governed; registry to run |

<a id="sec-environments"></a>

## 6.3 Environments and Promotion

Changes should move through test environments before production. This section describes how environments are defined and how changes are promoted. <a href="#fig-6-3">Figure 6.3</a> promotes one change through environments that differ only in declared values.



<a id="fig-6-3"></a>

![Promotion of one change through environments that differ only in declared values](../../assets/diagrams/rendered/ch06-promote.png)

*Figure 6.3: Promotion of one change through environments that differ only in declared values*



<a id="sec_6_3_1"></a>

### 6.3.1 Environments

**Definition.** An environment is a complete copy of a solution’s infrastructure used for one purpose, such as development, test or production.

**Purpose.** It lets changes be tried before they reach users.

**What it includes.** Separate accounts per environment. The same modules in each. Smaller sizes outside production. Synthetic or masked data. Access rules per environment.

**Why it is needed.** Environments that share accounts or networks leak failures and data between them. Separate accounts keep them apart.

<a id="sec_6_3_2"></a>

### 6.3.2 Values per Environment

**Definition.** Values per environment are the declared settings that differ between environments, such as sizes, counts and names.

**Purpose.** They keep differences visible and small.

**What it includes.** Variable files per environment. Sizes and counts. Region and account identifiers. Feature switches. Nothing else differing.

**Why it is needed.** Differences hidden in code branches make environments drift. Declared values make every difference reviewable.

<a id="sec_6_3_3"></a>

### 6.3.3 Promotion

**Definition.** Promotion is the movement of a change from one environment to the next after it passes checks.

**Purpose.** It ensures production receives only changes tested elsewhere.

**What it includes.** The same commit applied in order. Automated checks between stages. Approval before production. Time in staging for risky changes. Records of what ran where.

**Why it is needed.** Promotion by copying code between folders creates differences. Applying the same commit with different values does not.

<a id="sec_6_3_4"></a>

### 6.3.4 Branches and Environments

**Definition.** The link between branches and environments decides which branch deploys to which environment.

**Purpose.** It keeps the flow of changes simple.

**What it includes.** Trunk-based work with one main branch. Environments as folders or values, not long-lived branches. Short-lived feature branches. Pipelines that deploy from main.

**Why it is needed.** One long-lived branch per environment invites merges that skip tests and differences that never converge.

<a id="sec_6_3_5"></a>

### 6.3.5 Ephemeral Environments

**Definition.** Ephemeral environments are short-lived copies created for one change and destroyed after testing.

**Purpose.** They test changes in isolation without waiting for shared environments.

**What it includes.** Creation from the pipeline. Unique names per change. Smaller sizes. Destruction on merge or after a time limit. Cost reports.

**Why it is needed.** Ephemeral environments cost money if forgotten. Hard time limits and automatic destruction are required.

**Example.** The retailer kept three environments per solution in year 1: development, test and production. Order platform changes waited at least one day in test before production.

> [!WARNING]
>
> ### Common Pitfall
>
> Branch per environment. A team keeps a branch for test and one for production. Fixes go straight to production and are never merged back. Use one main branch and declare environment differences as values.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how many environments a solution needs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Two: non-production and production | Small solutions | Cheap; less room for testing |
> | Three: development, test and production | Most solutions | Balanced; more to keep aligned |
> | Three plus ephemeral environments | Busy solutions with many changes | Isolated testing; needs automation and cost control |

<a id="sec-secrets"></a>

## 6.4 Secrets in Infrastructure Code

Infrastructure needs passwords, keys and certificates. This section describes how to keep them out of code and state. <a href="#fig-6-4">Figure 6.4</a> shows secrets referenced from code and fetched at run time by identity.



<a id="fig-6-4"></a>

![Secrets referenced from code, fetched at run time by identity, never stored in repositories](../../assets/diagrams/rendered/ch06-secrets.png)

*Figure 6.4: Secrets referenced from code, fetched at run time by identity, never stored in repositories*



<a id="sec_6_4_1"></a>

### 6.4.1 Secrets by Reference

**Definition.** Secrets by reference means that code names a secret in a secrets manager instead of containing its value.

**Purpose.** It keeps values out of repositories, logs and plans.

**What it includes.** References by name or path. Workloads fetching secrets with their identity at run time. Rotation in the manager without code changes. Access policies per secret. Audit of reads.

**Why it is needed.** A secret in a repository stays in its history forever. Rotating it is the only fix, and many teams never do.

<a id="sec_6_4_2"></a>

### 6.4.2 Generated Secrets

**Definition.** Generated secrets are passwords and keys created by the platform or the secrets manager, not by people.

**Purpose.** They remove human handling of secrets.

**What it includes.** Database passwords generated and stored by the managed service. Keys created in key management services. Certificates issued automatically. No output of values in plans.

**Why it is needed.** Generated secrets often pass through state. Prefer services that store them directly in the secrets manager.

<a id="sec_6_4_3"></a>

### 6.4.3 Encrypted Files

**Definition.** Encrypted files store secret values in repositories in encrypted form, decrypted only by authorized identities.

**Purpose.** They suit configuration that must live with code, such as for GitOps.

**What it includes.** File encryption with keys in a key management service. Decryption in pipelines or controllers. Access by identity, not shared keys. Rotation of encryption keys.

**Why it is needed.** Encrypted files still spread copies of secrets. Prefer references where the platform supports them.

<a id="sec_6_4_4"></a>

### 6.4.4 Secret Scanning

**Definition.** Secret scanning detects credentials in code, commits and pull requests.

**Purpose.** It stops leaks before they spread.

**What it includes.** Scanning before commits on workstations. Scanning in pull requests. Scanning of history. Blocking merges on findings. Immediate rotation of leaked secrets.

**Why it is needed.** Deleting a leaked secret from a file does not remove it from history. Rotate first, then clean.

<a id="sec_6_4_5"></a>

### 6.4.5 Secrets in State

**Definition.** Secrets in state are values written by tools into state files during apply.

**Purpose.** Knowing which resources write them guides protection.

**What it includes.** Resources that return passwords or keys. Ephemeral values that tools do not store, where supported. Encryption of state. Access to state limited to pipelines.

**Why it is needed.** State readable by every engineer is a secret store readable by every engineer.

**Example.** In year 1 the retailer’s secret scan found 46 credentials in infrastructure repositories. All were rotated within a week; 31 were replaced by references to the secrets manager.

<a id="tbl-6-2"></a>



Table 6.2: Market examples of secrets managers and secret scanning (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Secrets managers | <span data-product="aws-secrets-manager">AWS Secrets Manager</span>, <span data-product="azure-key-vault">Azure Key Vault</span>, Google Cloud <span data-product="google-secret-manager">Secret Manager</span>, <span data-product="hashicorp-vault">HashiCorp Vault</span>, <span data-product="openbao">OpenBao</span> | Scope, rotation features and licence |
| Encrypted files and secret scanning | <span data-product="gitleaks">Gitleaks</span>, <span data-product="sops">SOPS</span>, <span data-product="trufflehog">TruffleHog</span> | Encryption backends, detectors and licence |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The variable default. An engineer sets a database password as the default value of a variable “just for test”. The module is reused in production with the same password. Never put secret values in code, even for test.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how infrastructure code handles secrets.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | References to a secrets manager | Most cases | Values never in code; needs identity at run time |
> | Encrypted files in the repository | GitOps configuration needing values in Git | Works offline; copies of secrets spread |
> | Generated by the managed service | Databases and keys the platform can create | No human handling; check whether state holds them |

<a id="sec-landing-zone-as-code"></a>

## 6.5 The Landing Zone as Code

The landing zone is the foundation every account sits on. This section describes how to define it and vend accounts from code. <a href="#fig-6-5">Figure 6.5</a> shows the landing zone applied by pipeline and accounts vended on request.



<a id="fig-6-5"></a>

![The landing zone as code: organization, policies, network and identity applied by pipeline, and accounts vended on request](../../assets/diagrams/rendered/ch06-lz.png)

*Figure 6.5: The landing zone as code: organization, policies, network and identity applied by pipeline, and accounts vended on request*



<a id="sec_6_5_1"></a>

### 6.5.1 The Landing Zone as Code

**Definition.** The <span data-term="landing-zone">landing zone</span> as code is the definition of the organization structure, guardrails, shared services and identity integration in infrastructure code.

**Purpose.** It makes the foundation reproducible, reviewable and consistent across accounts.

**What it includes.** Organization units and accounts. Preventive and detective policies. Logging and security tooling accounts. Shared network attachments. Identity federation and roles. The *Enterprise Cloud Strategy Handbook*, <a href="ch16-networks-as-code.md#sec-networks-as-code">Chapter 16</a> (Landing Zones, Identity and Guardrails), covers the design.

**Why it is needed.** A landing zone built by clicks cannot be rebuilt or audited easily. As code, every guardrail has a history and a reviewer.

<a id="sec_6_5_2"></a>

### 6.5.2 Account Vending

**Definition.** <span data-term="account-vending">Account vending</span> is the automated creation of a new cloud account with its baseline configuration from a request.

**Purpose.** It turns weeks of tickets into hours.

**What it includes.** A request as a file or form with owner, purpose, environment and data class. Approval rules. Creation of the account in the right unit. Baseline: logging, security tools, network attachment, budgets, roles. Registration in the inventory.

**Why it is needed.** Accounts created by hand differ in small ways that break later automation. Vending makes every account start the same.

<a id="sec_6_5_3"></a>

### 6.5.3 Baselines

**Definition.** An account baseline is the set of resources and settings every new account receives.

**Purpose.** It guarantees minimum controls everywhere.

**What it includes.** Audit logging to the log archive. Security tool enrolment. Default network attachment or none. Budget alerts. Standard roles for pipelines and engineers. Tags.

**Why it is needed.** A baseline that changes must reach old accounts too. Apply it through the same pipeline to every account, not only new ones.

<a id="sec_6_5_4"></a>

### 6.5.4 Guardrails as Code

**Definition.** Guardrails as code are the organization policies and detective rules written in code and applied by pipeline.

**Purpose.** They enforce enterprise rules automatically.

**What it includes.** Policies that deny risky actions, such as public storage. Allowed regions and services. Detective rules that report non-compliance. Exceptions with end dates in code. Tests before rollout.

**Why it is needed.** A wrong deny policy can stop every pipeline in the organization. Test guardrails in a separate unit before applying them widely.

<a id="sec_6_5_5"></a>

### 6.5.5 Changing the Landing Zone

**Definition.** Changing the landing zone is updating foundations that every account depends on.

**Purpose.** It keeps foundations current without breaking accounts.

**What it includes.** Changes applied first to test units. Staged rollout by unit. Communication to account owners. Rollback plans. Reviews by the cloud foundation and security teams.

**Why it is needed.** Landing zone changes have the largest blast radius in the estate. Stage them like production releases.

**Example.** The retailer’s landing zone code held 21 preventive policies in year 1, applied to units for production, non-production, sandbox, payment-related and shared accounts.

<a id="tbl-6-3"></a>



Table 6.3: Market examples of landing zone accelerators and account vending tools (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Landing zone accelerators | <span data-product="aws-control-tower">AWS Control Tower</span>, <span data-product="azure-landing-zones">Azure Landing Zones</span>, <span data-product="google-cloud-foundation-fabric">Google Cloud Foundation Fabric</span>, <span data-product="oci-landing-zones">OCI Landing Zones</span> | Provider covered, tooling and customization |
| Account vending tools | <span data-product="aws-account-factory-for-terraform">AWS Control Tower Account Factory for Terraform</span> | Request model and tool support |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The untested deny. A new organization policy is applied to all units at once. It blocks a service the pipelines use, and every deployment in the company fails for two hours. Apply guardrails to a test unit first and stage the rollout.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how new accounts are created.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By ticket to the cloud team | Very few new accounts a year | No automation needed; slow and inconsistent |
> | Vending from a form | Many accounts, users outside engineering | Fast; form and workflow to maintain |
> | Vending from a pull request | Engineering-led estates | Reviewed, versioned and fast; requires Git skills |

*Developed as a case:* [Forty-eight engineers as product teams, 7,400 resources brought into code, and two accounts vended into one range](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/infrastructure-as-code/index.html).

<a id="sec-account-vending"></a>

## 6.6 Worked Example — Vending a New Account from a Pull Request

**Context and constraints.** In year 0 a new account took two to three weeks. Requests passed through four tickets: account, network, security tools and roles. Each account was set up slightly differently. By the end of wave 1 the estate had 42 accounts, 31 of them hand-built, and expected about 15 more a year.

**Approach.** The cloud foundation team built account vending in the landing zone repository. A request was a short file in a pull request. Approval by the requester’s manager and the cloud foundation team triggered the pipeline.

<a id="tbl-6-4"></a>



Table 6.4: Fields of the retailer’s account request

| Request field | Example | Used for |
|:---|:---|:---|
| Owner and team | Order platform team | Tags, roles and alerts |
| Purpose and environment | Order archive, production | Unit and policies |
| Data class | Personal data | Allowed regions, logging level |
| Network | Spoke, /23 | Address allocation and hub attachment |
| Budget | EUR 4,000 a month | Budget alerts |



**Decisions.** The pipeline created the account, applied the baseline, allocated addresses from the address management system and attached the network. It registered the account in the inventory and created the solution repository from a template. Baselines were applied to all accounts weekly, not only new ones. <a href="#fig-6-6">Figure 6.6</a> follows a request to a ready account and the failure found in month 4.



<a id="fig-6-6"></a>

![Account vending at the retailer: from a reviewed request to a ready account and repository. Dashed: the failure found in month 4](../../assets/diagrams/rendered/ch06-vend.png)

*Figure 6.6: Account vending at the retailer: from a reviewed request to a ready account and repository. Dashed: the failure found in month 4*



**Failure scenario.** In month 4 two vending requests ran at the same time. Both read the same free range from a spreadsheet the pipeline used before the address management system was connected. Two accounts received overlapping ranges, and one could not attach to the hub.

**Outcome.** The pipeline moved to the address management system’s API, which reserved ranges atomically, and vending runs were serialized. Non-production accounts were ready within an hour of approval, production accounts within a day after security review. By year 3 the estate had about 120 accounts, all vended or rebuilt from the same code.

> [!NOTE]
>
> ### Review Checklist — Modules, Environments and Repositories
>
> - □ Repository layout follows ownership, with code owners on shared paths.
> - □ Modules have small, typed, validated interfaces with secure defaults.
> - □ Modules are versioned, tested and owned, and users upgrade deliberately.
> - □ Environments differ only in declared values, and the same commit is promoted through them.
> - □ No secret values appear in code, variable defaults or logs.
> - □ Secret scanning runs on commits and pull requests, and leaks are rotated first.
> - □ The landing zone, guardrails and baselines are code applied by pipeline.
> - □ New accounts are vended from reviewed requests, and baselines reach existing accounts too.

*Developed as a case:* [Forty-eight engineers as product teams, 7,400 resources brought into code, and two accounts vended into one range](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/infrastructure-as-code/index.html).

<a id="sec_6_7"></a>

## 6.7 Chapter Review

<a id="sec_6_7_1"></a>

### 6.7.1 Key Takeaways

- Repository layout should mirror ownership, with code owners guarding shared paths.
- Small, opinionated, versioned modules spread good patterns safely.
- Environments should differ only in declared values, with one commit promoted in order.
- Secrets are referenced, generated or encrypted, never written in code.
- The landing zone as code makes foundations reviewable and accounts identical from birth.

<a id="sec_6_7_2"></a>

### 6.7.2 Review Questions

1.  How long does a new cloud account take from request to use?
2.  Which modules have no owner, and how many teams use them?
3.  What differs between your test and production environments, and is it declared?
4.  Where could a secret be hiding in your repositories or state?
5.  How would a wrong organization policy be caught before it reached every account?

<a id="sec_6_8"></a>

## 6.8 Further Reading

- *Secure Software Delivery Handbook*, [Chapter 16](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch16-infrastructure-as-code-security.md#sec-iac-security) (Infrastructure as Code Security): risks in infrastructure code, including secrets.
- *Security Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture) (Cloud Security Architecture): landing zones and guardrails from the security view.
- *Enterprise Cloud Strategy Handbook*, Chapter 16 (Landing Zones, Identity and Guardrails): the enterprise design of the landing zone.

---

← [5. Infrastructure as Code Foundations](ch05-infrastructure-as-code-foundations.md) · [Contents](../../README.md) · [7. Configuration Management and Image Pipelines](ch07-configuration-management-and-image-pipelines.md) →
