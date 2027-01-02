← [22. Identity, Secrets and Hardening in Practice](ch22-identity-secrets-and-hardening-in-practice.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →

<a id="sec-evolving-infrastructure-code"></a>

# 23. Evolving Infrastructure Code

Infrastructure code ages like any code. Modules collect workarounds, providers deprecate resources, tools change versions and sometimes licences, and resources outlive their purpose. An estate that cannot change its code safely ends up frozen on old versions. This chapter covers refactoring infrastructure code, tool and licence changes, and deprecations and provider upgrades. It then covers retiring infrastructure safely and keeping the codebase healthy. It closes with the retailer moving 600 modules to a new version of its infrastructure tool.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Module or provider upgrades are postponed because nobody dares to change the code.
> - Renaming a resource in code would destroy and recreate it.
> - A tool’s licence or support terms change, and the estate depends on it.
> - Resources keep running and costing money after their projects end.
> - Nobody can say which modules are used, by whom, at which version.

> [!TIP]
>
> ### Key Takeaway
>
> Infrastructure code evolves through refactoring that moves state without touching resources. It also needs steady upgrades of tools and providers, and safe retirement of what is no longer needed. Version pins, automated update requests and tests make change routine. Tool and licence changes are planned from an inventory. A healthy codebase is measured: versions, drift, findings and unused code.

<a id="sec-refactoring"></a>

## 23.1 Refactoring Infrastructure Code

Refactoring changes code structure without changing real resources. This section describes how it is done safely. <a href="#fig-23-1">Figure 23.1</a> moves code and state while the plan shows no changes.



<a id="fig-23-1"></a>

![Refactoring without changing resources: code moves, state follows, the plan shows no changes](../../assets/diagrams/rendered/ch23-refactor.png)

*Figure 23.1: Refactoring without changing resources: code moves, state follows, the plan shows no changes*



<a id="sec_23_1_1"></a>

### 23.1.1 Why Refactor

**Definition.** Refactoring infrastructure code improves its structure, names and modules while keeping the same real resources.

**Purpose.** It keeps code understandable and changeable as the estate grows.

**What it includes.** Splitting large stacks. Extracting modules. Renaming resources. Removing duplication. Moving resources between stacks.

**Why it is needed.** Code that nobody understands is not upgraded. Refactoring keeps the estate movable.

<a id="sec_23_1_2"></a>

### 23.1.2 Moving State

**Definition.** Moving state updates the <span data-term="infrastructure-state">infrastructure state</span> so that renamed or moved code still points to the same real resources.

**Purpose.** It prevents renames from destroying and recreating resources.

**What it includes.** Declarative moved blocks in code. State move commands. Imports and removals. Plans that confirm no changes. Reviews of state changes.

**Why it is needed.** A renamed resource without a state move is destroyed and recreated. For a database, that is data loss.

<a id="sec_23_1_3"></a>

### 23.1.3 Splitting and Merging Stacks

**Definition.** Splitting and merging stacks change which resources share one state and one apply.

**Purpose.** They balance blast radius against coordination.

**What it includes.** Smaller stacks for independent parts. Data lookups or outputs between stacks. Moving resources with state commands. Order of applies.

**Why it is needed.** One stack holding a whole account makes every change risky. Split along ownership and change rate.

<a id="sec_23_1_4"></a>

### 23.1.4 Proving No Change

**Definition.** Proving no change confirms that a refactoring leaves real resources untouched.

**Purpose.** It gives reviewers confidence to approve structural changes.

**What it includes.** Plans with zero adds, changes and destroys. Policy checks that reject destroys in refactoring pull requests. Runs in every environment before production.

**Why it is needed.** “Small” refactorings that also change settings hide real changes. Keep refactoring and behaviour changes in separate pull requests.

<a id="sec_23_1_5"></a>

### 23.1.5 Refactoring at Scale

**Definition.** Refactoring at scale applies the same structural change across many repositories and stacks.

**Purpose.** It updates patterns across the estate, not one stack at a time.

**What it includes.** Scripts and code transformation tools. Agents for mechanical changes, as <a href="ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">Chapter 20</a> describes. Batches by owner. Plans collected centrally.

**Why it is needed.** Large refactorings without automation stall halfway, leaving two patterns to maintain.

**Example.** In year 2 the retailer split its original shared network stack into three: hub routing, DNS and firewall rules. Moved blocks kept every resource; the plans showed no changes.

> [!WARNING]
>
> ### Common Pitfall
>
> The rename that recreated the database. An engineer renames a database resource for clarity. Without a state move, the plan replaces it, and a hurried reviewer approves. Require zero destroys in refactoring pull requests.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how state moves are done.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | State commands by hand | Rare, small moves | Quick; unreviewed and error-prone |
> | Moved blocks in code | Most refactorings | Reviewed and repeatable; tool support needed |
> | Scripted moves across many stacks | Large refactorings | Scalable; scripts to test |

<a id="sec-tool-licence-changes"></a>

## 23.2 Tool and Licence Changes

Tools change versions, owners and licences. This section describes how to respond. <a href="#fig-23-2">Figure 23.2</a> follows a tool change from inventory to a staged move.



<a id="fig-23-2"></a>

![Responding to a tool change: inventory, options, decision, staged move](../../assets/diagrams/rendered/ch23-toolchange.png)

*Figure 23.2: Responding to a tool change: inventory, options, decision, staged move*



<a id="sec_23_2_1"></a>

### 23.2.1 Tool Versions

**Definition.** Tool versions are the releases of infrastructure tools that interpret code and manage state.

**Purpose.** New versions bring fixes and features; old ones lose support.

**What it includes.** Version constraints in every root module. Runner images with pinned versions. Release notes and upgrade guides. State format changes. Support windows.

**Why it is needed.** A tool version that differs between laptops and runners causes state conflicts. Pin and match versions.

<a id="sec_23_2_2"></a>

### 23.2.2 Licence Changes

**Definition.** Licence changes alter the terms under which a tool may be used, changed or offered.

**Purpose.** They can change cost, risk and choice of tool.

**What it includes.** Changes from open-source to source-available licences. Community forks. Commercial terms for hosted services. Legal review of use. Decision records on options.

**Why it is needed.** In 2023 a widely used infrastructure tool moved to a source-available licence, and a community fork followed. Estates with inventories could decide calmly; others could not.

<a id="sec_23_2_3"></a>

### 23.2.3 Evaluating a Switch

**Definition.** Evaluating a switch compares staying, upgrading and moving to another tool on cost, risk, features and community.

**Purpose.** It makes tool decisions evidence-based.

**What it includes.** Compatibility of code and state. Provider ecosystem. Support and governance of each project. Migration effort. Exit costs.

**Why it is needed.** Switching tools is a large project. Switch for a clear reason, not because others do.

<a id="sec_23_2_4"></a>

### 23.2.4 Managed Services Around the Tool

**Definition.** Managed services around the tool are hosted platforms that run plans, applies and state for infrastructure code.

**Purpose.** They affect how easily a tool can be changed.

**What it includes.** Hosted run platforms. State storage. Policy integrations. Pricing models. Export of state and history.

**Why it is needed.** A hosted platform can make a tool change harder than the tool itself. Check exit paths before adopting.

<a id="sec_23_2_5"></a>

### 23.2.5 Keeping Options Open

**Definition.** Keeping options open means using tools in ways that limit lock-in.

**Purpose.** It lowers the cost of future changes.

**What it includes.** Standard code without vendor-only features where possible. State in own storage. Policies in independent engines. Pipelines that call tools through wrappers.

**Why it is needed.** Every vendor-only feature used adds to the exit cost. Use them where the value is clear.

**Example.** The retailer recorded its infrastructure tool choice as a decision in year 1. It reviewed the choice yearly, including licence terms and the health of alternatives.

<a id="tbl-23-1"></a>



Table 23.1: Market examples of infrastructure code tools for upgrades (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Infrastructure code tools | <span data-product="terraform">Terraform</span>, <span data-product="opentofu">OpenTofu</span>, <span data-product="pulumi">Pulumi</span> | Language, licence and governance |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Versions that differ by laptop. Engineers run several tool versions locally. One applies with a newer version, upgrading the state format. Pipelines on the older version can no longer read it. Pin versions in code and run applies only in pipelines.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how the infrastructure tool is reviewed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Never, once chosen | Small estates | No effort; surprises when terms change |
> | Yearly review with a decision record | Most estates | Informed choices; small effort |
> | Continuous dual-tool compatibility | Estates needing a ready exit | Fast switch possible; constant extra work |

<a id="sec-deprecations"></a>

## 23.3 Deprecations and Provider Upgrades

Providers change their APIs and resources. This section describes how to keep up. <a href="#fig-23-3">Figure 23.3</a> replaces rare big jumps with steady, tested upgrades in rings.



<a id="fig-23-3"></a>

![Steady upgrades: automated update requests, tests and rings instead of rare big jumps](../../assets/diagrams/rendered/ch23-upgrades.png)

*Figure 23.3: Steady upgrades: automated update requests, tests and rings instead of rare big jumps*



<a id="sec_23_3_1"></a>

### 23.3.1 Providers and Their Versions

**Definition.** Providers are the plugins that let infrastructure tools manage a platform’s resources, each with its own versions.

**Purpose.** Provider versions decide which resources and settings code can use.

**What it includes.** Version constraints per module. Lock files for exact versions. Major versions with breaking changes. Release notes. Support windows.

**Why it is needed.** Unpinned providers change behaviour without a code change. Lock them.

<a id="sec_23_3_2"></a>

### 23.3.2 Deprecation Tracking

**Definition.** Deprecation tracking lists resources, arguments and APIs announced for removal and where code uses them.

**Purpose.** It turns surprise breakages into planned work.

**What it includes.** Warnings collected from plans. Provider and platform announcements. Lists by module and owner. Due dates.

**Why it is needed.** Deprecation warnings in plans are ignored until the removal. Collect them and give them owners.

<a id="sec_23_3_3"></a>

### 23.3.3 Automated Update Requests

**Definition.** Automated update requests open pull requests when new versions of providers, modules or tools are released.

**Purpose.** They keep versions current with little effort.

**What it includes.** Dependency update bots. Grouping of related updates. Schedules. Plans and tests on each request. Auto-merge for low-risk updates.

**Why it is needed.** Update requests that nobody merges pile up and lose value. Assign owners and merge regularly.

<a id="sec_23_3_4"></a>

### 23.3.4 Module Versioning

**Definition.** Module versioning releases modules with version numbers so that users choose when to upgrade.

**Purpose.** It lets module owners change modules without breaking users.

**What it includes.** Semantic versions. Changelogs. Upgrade notes. Support for older major versions for a period. Reports of which versions are used.

**Why it is needed.** A module used at twelve different versions is twelve modules to support. Push users forward and retire old versions.

<a id="sec_23_3_5"></a>

### 23.3.5 Upgrading in Rings

**Definition.** Upgrading in rings applies provider and module upgrades to non-production first, then production.

**Purpose.** It finds breaking changes safely.

**What it includes.** Sandbox and development stacks first. Plans compared before and after. Production after a soak period. Rollback by pinning back.

**Why it is needed.** Upgrades applied everywhere at once spread one breaking change across the estate.

**Example.** The retailer’s repositories received automated update requests for shared modules from year 1, and weekly for every dependency from year 2. Provider upgrades went to non-production stacks first and to production a week later.

<a id="tbl-23-2"></a>



Table 23.2: Market examples of dependency update automation (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Dependency update automation | <span data-product="renovate">Renovate</span>, <span data-product="dependabot">Dependabot</span> | Ecosystems supported, grouping and hosting |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The provider jump. A team stays on an old provider major version for two years. A required feature forces three major versions at once, with hundreds of breaking changes. Upgrade one major version at a time, steadily.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how version updates are merged.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By hand when needed | Small estates | Little noise; big jumps later |
> | Automated requests, merged by owners weekly | Most estates | Current versions; steady review effort |
> | Auto-merge for minor updates with tests | Mature estates | Least effort; strong tests required |

<a id="sec-retiring"></a>

## 23.4 Retiring Infrastructure Safely

Infrastructure that is no longer needed should go. This section describes how to remove it safely. <a href="#fig-23-4">Figure 23.4</a> sets out the steps of safe retirement.



<a id="fig-23-4"></a>

![Safe retirement: find, confirm, isolate, back up, remove, record](../../assets/diagrams/rendered/ch23-retire.png)

*Figure 23.4: Safe retirement: find, confirm, isolate, back up, remove, record*



<a id="sec_23_4_1"></a>

### 23.4.1 Finding Unused Infrastructure

**Definition.** Finding unused infrastructure identifies resources that have no traffic, no owner or no known purpose.

**Purpose.** It reduces cost, risk and maintenance.

**What it includes.** Utilization and traffic data. Missing or stale owner tags. Resources outside code. Old snapshots and images. Idle clusters and accounts.

**Why it is needed.** Unused resources still carry vulnerabilities and costs. They are also forgotten when patching.

<a id="sec_23_4_2"></a>

### 23.4.2 Confirming with Owners

**Definition.** Confirming with owners checks that a resource is truly unused before removal.

**Purpose.** It avoids removing something a rare process needs.

**What it includes.** Notices to owners and users. Waiting periods covering monthly and quarterly cycles. Records of confirmations. Escalation for resources without owners.

**Why it is needed.** Quarterly and yearly jobs look unused most of the time. Wait long enough to cover them, as <a href="ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">Chapter 22</a>’s keys showed.

<a id="sec_23_4_3"></a>

### 23.4.3 Isolate Before Removal

**Definition.** Isolating before removal stops a resource from serving while keeping it recoverable.

**Purpose.** It shows hidden dependencies without data loss.

**What it includes.** Removing routes or access. Scaling to zero. Disabling instead of deleting. Waiting periods. Monitoring for errors.

**Why it is needed.** A deleted resource cannot be switched back on. An isolated one can.

<a id="sec_23_4_4"></a>

### 23.4.4 Removal Through Code

**Definition.** Removal through code deletes resources by removing them from code and applying the plan.

**Purpose.** It keeps code, state and reality aligned.

**What it includes.** Code removal in pull requests. Plans showing only intended destroys. Deletion protection lifted deliberately. Data backups before removal.

**Why it is needed.** Resources deleted in consoles leave state that pipelines try to recreate. Remove through code.

<a id="sec_23_4_5"></a>

### 23.4.5 Records of Retirement

**Definition.** Retirement records document what was removed, when, why and where its data went.

**Purpose.** They answer later questions and audits.

**What it includes.** Inventory updates. Cost savings recorded. Data retention and disposal. Licence releases. Links to decisions.

**Why it is needed.** Without records, nobody can say later whether a missing server was retired or lost.

**Example.** The retailer closed its owned data centre hall by hall, the last in month 30. Each server was migrated or retired with a record, as the *Enterprise Cloud Strategy Handbook*, <a href="ch06-modules-environments-and-repositories.md#sec-modules-environments">Chapter 6</a> (Data Centre Strategy), describes.

> [!WARNING]
>
> ### Common Pitfall
>
> Deleted on a guess. A server with no traffic for 30 days is deleted. It ran the yearly stock count reconciliation. The data and the job are gone. Isolate first, wait through yearly cycles for unclear cases, and back up.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how unused resources are removed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Delete when found | Sandboxes | Fast; risk of losing needed resources |
> | Isolate, wait, then delete | Production | Safe; slower |
> | Owner-confirmed retirement with records | Regulated estates | Traceable; process to run |

<a id="sec-codebase-health"></a>

## 23.5 Keeping the Codebase Healthy

A healthy codebase can change easily. This section describes how to measure and keep it so. <a href="#fig-23-5">Figure 23.5</a> lists the codebase health indicators reviewed regularly.



<a id="fig-23-5"></a>

![Codebase health indicators reviewed regularly](../../assets/diagrams/rendered/ch23-health.png)

*Figure 23.5: Codebase health indicators reviewed regularly*



<a id="sec_23_5_1"></a>

### 23.5.1 Health Indicators

**Definition.** Codebase health indicators are measures that show how easily infrastructure code can change.

**Purpose.** They make decay visible before it blocks work.

**What it includes.** Age of tool and provider versions. Number of module versions in use. Drift rate. Open policy findings and exceptions. Test coverage of modules.

**Why it is needed.** Indicators that nobody reviews do not change anything. Put them in a regular review.

<a id="sec_23_5_2"></a>

### 23.5.2 Module Usage Data

**Definition.** Module usage data shows which modules are used, by whom and at which versions.

**Purpose.** It guides where to invest and what to retire.

**What it includes.** Scans of repositories for module references. Versions per user. Unused modules. Most-used modules. Owners.

**Why it is needed.** Without usage data, module owners cannot know whom an upgrade affects.

<a id="sec_23_5_3"></a>

### 23.5.3 Technical Debt in Infrastructure Code

**Definition.** Technical debt in infrastructure code is the accumulated cost of shortcuts, workarounds and old patterns.

**Purpose.** Naming it lets teams plan its repayment.

**What it includes.** Hand-made resources. Old patterns. Copied code. Exceptions without expiry. A debt list with owners. The *Software Architecture Handbook*, [Chapter 23](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md#sec-evolving-architecture) (Evolving Architecture and Technical Debt), treats debt in general.

**Why it is needed.** Debt that is never scheduled only grows. Reserve capacity for it.

<a id="sec_23_5_4"></a>

### 23.5.4 Documentation That Stays Current

**Definition.** Current documentation for infrastructure code is generated from code or reviewed with it.

**Purpose.** It helps new engineers and agents use modules correctly.

**What it includes.** Generated module documentation. Examples tested in pipelines. Decision records. Change logs. Agent instruction files.

**Why it is needed.** Documentation in a separate wiki drifts. Keep it with the code.

<a id="sec_23_5_5"></a>

### 23.5.5 Health Reviews

**Definition.** Health reviews look at indicators regularly and decide improvement work.

**Purpose.** They keep the codebase changeable over years.

**What it includes.** Quarterly reviews by the platform team. Targets for versions and drift. Debt items chosen. Results reported. Follow-up in the next review.

**Why it is needed.** Health reviews compete with feature work. Agree capacity for them in advance.

**Example.** The retailer’s platform team reviewed infrastructure code health quarterly from year 2. Drift fell from about 6 % of stacks a week to about 2 % by year 3, as <a href="ch05-infrastructure-as-code-foundations.md#sec-iac-foundations">Chapter 5</a> records.

<a id="tbl-23-3"></a>



Table 23.3: Market examples of infrastructure code linting and documentation tools (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Infrastructure code linting and documentation | <span data-product="tflint">TFLint</span>, <span data-product="terraform-docs">terraform-docs</span> | Rules, plugins and output |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Twelve versions of one module. A network module is used at twelve versions across sixty repositories. A security fix must be backported to all of them. Track usage and push users to supported versions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much capacity goes to codebase health.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Only when something breaks | Very small teams | No planned effort; growing decay |
> | A fixed share of each quarter | Most platform teams | Steady health; trade-off with features |
> | Dedicated health sprints | Teams with big backlogs | Fast repayment; features paused |

<a id="sec-moving-600-modules"></a>

## 23.6 Worked Example — Moving 600 Modules to a New Tool Version

**Context and constraints.** In year 3 the retailer’s infrastructure tool released a new major version with a new state format. Support for the old major version was due to end within a year. The estate had about 600 modules and about 1,200 stacks in about 60 solution repositories. Applies had to continue during the move.

**Approach.** The platform team used its inventory of modules, stacks and versions. It first pinned exact versions in every root module and runner image. Module changes were made mechanically, largely by agents through pull requests, as <a href="ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">Chapter 20</a> describes. Stacks moved in rings: sandbox, non-production, then production, by owner.

<a id="tbl-23-4"></a>



Table 23.4: The retailer’s upgrade of its infrastructure code in numbers

| Measure | Value |
|:---|:---|
| Modules changed | About 600, about 70 % of changes drafted by agents |
| Stacks upgraded | About 1,200 in 14 weeks |
| Applies paused | None planned; 1 team blocked for half a day |
| Deprecated arguments removed | About 2,300 |
| Old tool versions left in runners | 0 after week 14 |



**Decisions.** The team made runner images the only place where the tool ran for applies. Root modules declared the exact allowed versions. Upgrading a stack was a pull request with a plan showing no resource changes. <a href="#fig-23-6">Figure 23.6</a> shows the move in rings guarded by version pins and the forgotten runner.



<a id="fig-23-6"></a>

![The move in rings, with version pins as the guard; dashed: the forgotten runner](../../assets/diagrams/rendered/ch23-move600.png)

*Figure 23.6: The move in rings, with version pins as the guard; dashed: the forgotten runner*



**Failure scenario.** In week 6, a team’s scheduled job still ran on an old runner pool outside the standard images. It tried to apply a stack already upgraded, and the old tool could not read the new state. The team’s deployments were blocked for half a day.

**Outcome.** The old runner pool was retired, and the inventory gained runner versions. Every stack ran on the new major version by week 14, ahead of the support deadline. Deprecated arguments removed during the move cut plan warnings by about 90 %.

> [!NOTE]
>
> ### Review Checklist — Evolving Infrastructure Code
>
> - □ Refactorings use moved blocks or scripted state moves, with plans showing no changes.
> - □ Refactoring and behaviour changes go in separate pull requests.
> - □ Tool choice is recorded and reviewed yearly, including licence terms.
> - □ Tool and provider versions are pinned in code and runner images.
> - □ Automated update requests are merged by owners on a schedule.
> - □ Deprecation warnings are collected and owned.
> - □ Unused infrastructure is isolated, confirmed and removed through code, with records.
> - □ Codebase health indicators are reviewed quarterly with agreed capacity.

<a id="sec_23_7"></a>

## 23.7 Chapter Review

<a id="sec_23_7_1"></a>

### 23.7.1 Key Takeaways

- Refactoring changes code structure, not resources, and must prove it with plans.
- Tool versions and licences change; inventories and decision records let teams respond calmly.
- Steady automated upgrades beat rare big jumps for providers and modules.
- Retirement isolates first, confirms with owners and removes through code.
- A healthy codebase is measured and reviewed, with capacity reserved for it.

<a id="sec_23_7_2"></a>

### 23.7.2 Review Questions

1.  Which provider or tool versions in your estate are oldest, and why?
2.  Could you rename a stateful resource in code without recreating it?
3.  What would you do if your infrastructure tool changed its licence tomorrow?
4.  How many versions of your most-used module are in use?
5.  Which resources in your estate have no owner and no traffic?

<a id="sec_23_8"></a>

## 23.8 Further Reading

- *Secure Software Delivery Handbook*, [Chapter 16](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch16-infrastructure-as-code-security.md#sec-iac-security) (Infrastructure as Code Security): security controls for infrastructure code.
- *Software Architecture Handbook*, [Chapter 23](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md#sec-evolving-architecture) (Evolving Architecture and Technical Debt): evolution and debt.
- <span data-source="morris-infrastructure-as-code">Kief Morris</span>, *Infrastructure as Code*: evolving infrastructure code.

---

← [22. Identity, Secrets and Hardening in Practice](ch22-identity-secrets-and-hardening-in-practice.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →
