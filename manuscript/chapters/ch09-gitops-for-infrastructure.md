← [8. Testing Infrastructure Code](ch08-testing-infrastructure-code.md) · [Contents](../../README.md) · [10. Kubernetes Internals](ch10-kubernetes-internals.md) →

<a id="sec-gitops"></a>

# 9. GitOps for Infrastructure

Pipelines apply changes when someone merges code. GitOps goes further: agents compare the estate with Git continuously and correct any difference. That makes Git the only place to change the estate and turns rebuilding into a routine. This chapter covers reconciliation loops, GitOps tools and promotion between environments. It then covers rebuilding whole environments from code and how to make emergency changes without breaking the model. It closes with the retailer’s rebuild of a test environment in two hours.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Clusters drift from their manifests within days.
> - Engineers change cluster objects by hand during incidents and forget to write them back.
> - Nobody knows whether an environment could be rebuilt from code.
> - Promotion between environments means copying files by hand.
> - Infrastructure pipelines need broad credentials that are hard to protect.

> [!TIP]
>
> ### Key Takeaway
>
> GitOps keeps the desired state in Git and lets agents pull it and reconcile the estate continuously. Changes happen through pull requests; agents correct drift. Promotion moves versions between environment folders, not files between branches. Regular rebuilds prove that code describes everything. Emergency changes have a defined path that ends back in Git.

<a id="sec-reconciliation"></a>

## 9.1 Reconciliation Loops

GitOps rests on a simple loop. This section describes the loop and the principles behind it. <a href="#fig-9-1">Figure 9.1</a> shows the loop that observes, compares with Git and acts.



<a id="fig-9-1"></a>

![A reconciliation loop: observe, compare with Git, act, repeat](../../assets/diagrams/rendered/ch09-loop.png)

*Figure 9.1: A reconciliation loop: observe, compare with Git, act, repeat*



<a id="sec_9_1_1"></a>

### 9.1.1 GitOps

**Definition.** <span data-term="gitops">GitOps</span> is an operating model in which systems are declared in Git and agents continuously reconcile them to match.

**Purpose.** It makes Git the single source of truth and removes drift automatically.

**What it includes.** Declarative definitions in Git. Versioned, immutable history. Agents that pull the desired state. Continuous reconciliation. The four principles published by <span data-source="opengitops-principles">OpenGitOps</span>.

**Why it is needed.** Push pipelines change the estate only when they run. GitOps agents keep correcting it, so manual changes do not last.

<a id="sec_9_1_2"></a>

### 9.1.2 Reconciliation

**Definition.** A <span data-term="reconciliation-loop">reconciliation loop</span> is the repeated comparison of desired and actual state, followed by actions that remove differences.

**Purpose.** It corrects drift without people.

**What it includes.** Observation of actual state. Comparison with desired state. Actions to create, change or delete. Retries with backoff. Status reports per object.

**Why it is needed.** Reconciliation corrects good and bad changes alike. A wrong commit is applied as faithfully as a right one, so reviews remain essential.

<a id="sec_9_1_3"></a>

### 9.1.3 Pull and Push Models

**Definition.** In the pull model, agents inside the target environment fetch the desired state; in the push model, an external pipeline sends changes in.

**Purpose.** The model decides where credentials live and how drift is handled.

**What it includes.** Pull agents with read access to Git and write access to their own environment. Push pipelines with credentials for every target. Hybrids, such as pipelines that render manifests and agents that apply them.

**Why it is needed.** Push pipelines hold keys to every environment, which makes them a prime target. Pull agents keep write credentials inside each environment.

<a id="sec_9_1_4"></a>

### 9.1.4 What GitOps Manages

**Definition.** The scope of GitOps is the set of systems that agents reconcile.

**Purpose.** It shows where the model fits naturally and where it needs help.

**What it includes.** Kubernetes objects, its natural home. Cloud resources through Kubernetes-based control planes. Infrastructure code stacks through controllers that run plans. Network device configuration in some estates.

**Why it is needed.** GitOps outside Kubernetes needs extra components. Start where the tooling is mature and extend carefully.

<a id="sec_9_1_5"></a>

### 9.1.5 Health and Sync Status

**Definition.** Health and sync status report whether each object matches Git and whether it is working.

**Purpose.** They show at a glance where the estate differs from its definition.

**What it includes.** Synced, out of sync and unknown states. Healthy, degraded and progressing states. Alerts for long-running differences. Dashboards per environment and team.

**Why it is needed.** “Synced” does not mean “working”. A synced deployment can still be crashing; watch health too.

**Example.** The retailer’s Kubernetes platform team adopted GitOps for its shared clusters in year 1. Within a month the agents reverted about 40 hand changes that engineers had made during incidents.

> [!WARNING]
>
> ### Common Pitfall
>
> Reconciling the mistake. An engineer merges a manifest that deletes a namespace by mistake. The agent applies it within a minute, across every cluster that tracks the folder. Protect critical objects from pruning and review deletions carefully.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how changes reach clusters.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Push from pipelines | Few clusters, simple estates | Familiar; broad credentials, drift persists |
> | Pull by agents in each cluster | Most Kubernetes estates | Drift corrected, credentials local; agents to run |
> | Hybrid: pipelines render, agents apply | Estates with heavy templating | Tested output in Git; more moving parts |

*Developed as a case:* [A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/rebuild-and-restore/index.html).

<a id="sec-gitops-tools"></a>

## 9.2 GitOps Tools

Several tools implement GitOps for Kubernetes and beyond. This section describes what they do and how to run them. <a href="#fig-9-2">Figure 9.2</a> shows which kind of agent reconciles clusters, cloud resources and infrastructure code.



<a id="fig-9-2"></a>

![GitOps agents for clusters, control planes for cloud resources, and run controllers for infrastructure code](../../assets/diagrams/rendered/ch09-tools.png)

*Figure 9.2: GitOps agents for clusters, control planes for cloud resources, and run controllers for infrastructure code*



<a id="sec_9_2_1"></a>

### 9.2.1 Cluster GitOps Agents

**Definition.** Cluster GitOps agents are controllers that sync Kubernetes objects from Git repositories into clusters.

**Purpose.** They keep clusters matched to Git.

**What it includes.** Sources: repositories, folders and branches or tags. Rendering of templates and overlays. Sync with pruning of removed objects. Health checks. User interfaces or command lines.

**Why it is needed.** One agent per cluster scales well and limits blast radius. A central agent managing many clusters is simpler but becomes a critical system.

<a id="sec_9_2_2"></a>

### 9.2.2 Templating and Overlays

**Definition.** Templating and overlays produce environment-specific manifests from shared definitions.

**Purpose.** They avoid copying manifests for each environment.

**What it includes.** Package templates with values per environment. Overlays that patch a shared base. Rendering in the agent or in the pipeline. Rendered output reviewed in pull requests.

**Why it is needed.** Templates that nobody renders before merging hide their output. Show the rendered difference in each pull request.

<a id="sec_9_2_3"></a>

### 9.2.3 Infrastructure Code Run Controllers

**Definition.** Infrastructure code run controllers execute plans and applies of infrastructure code in response to Git changes.

**Purpose.** They bring pull-request workflows and policy checks to infrastructure stacks.

**What it includes.** Plans posted in pull requests. Applies after approval or merge. Locks per stack. Policy checks before apply. Audit trails of runs.

**Why it is needed.** Run controllers are push systems with broad credentials. Give each stack its own narrow identity.

<a id="sec_9_2_4"></a>

### 9.2.4 Multi-Cluster Management

**Definition.** Multi-cluster management is the distribution of configuration to many clusters from one place.

**Purpose.** It keeps fleets of clusters consistent.

**What it includes.** Cluster inventories and labels. Rules that select which configuration goes where. Staged rollouts across clusters. Status per cluster. <a href="ch13-extending-and-operating-clusters.md#sec-extending-clusters">Chapter 13</a> covers fleet operations.

**Why it is needed.** A change sent to every cluster at once fails everywhere at once. Roll out in waves.

<a id="sec_9_2_5"></a>

### 9.2.5 Securing GitOps

**Definition.** Securing GitOps protects the repositories, agents and credentials that control the estate.

**Purpose.** Whoever controls the repository controls the estate.

**What it includes.** Protected branches and required reviews. Signed commits where supported. Least-privilege agent permissions. Separation of repositories by environment and team. Audit of who merged what. No plaintext secrets in Git: references resolved by a secrets operator, or encrypted files, as <a href="ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">Chapter 22</a> describes.

**Why it is needed.** A GitOps repository with weak protection is a production console open to anyone with write access.

**Example.** By year 2 the retailer ran one GitOps agent per cluster for its four shared and two dedicated clusters. Store edge clusters received configuration through a fleet tool from the same repositories.

<a id="tbl-9-1"></a>



Table 9.1: Market examples of GitOps agents and run controllers (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Cluster GitOps agents | <span data-product="argo-cd">Argo CD</span>, <span data-product="flux">Flux</span> | Interface, multi-cluster model and extensions |
| Infrastructure code run controllers | <span data-product="atlantis">Atlantis</span>, <span data-product="hcp-terraform">HCP Terraform</span>, <span data-product="spacelift">Spacelift</span> | Hosting, policies, supported tools and licence |
| Fleet distribution | Rancher <span data-product="rancher-fleet">Fleet</span>, <span data-product="open-cluster-management">Open Cluster Management</span> | Scale, targeting and edge support |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Repository open to all. The GitOps repository allows any developer to push to the main branch. A mistyped value goes live in every production cluster. Protect branches, require reviews and split repositories by environment.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how GitOps agents are deployed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One central agent for all clusters | Few clusters in one network | One place to manage; large blast radius |
> | One agent per cluster | Most estates | Isolated failures and credentials; more agents to run |
> | Agents per cluster with central visibility | Large fleets | Isolation with oversight; more tooling |

*Developed as a case:* [A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/rebuild-and-restore/index.html).

<a id="sec-promotion"></a>

## 9.3 Promotion between Environments

Changes must move from test to production in a controlled way. This section describes how promotion works in GitOps. <a href="#fig-9-3">Figure 9.3</a> promotes by changing the version in each environment’s folder.



<a id="fig-9-3"></a>

![Promotion as a change of version in each environment’s folder, one pull request at a time](../../assets/diagrams/rendered/ch09-promotion.png)

*Figure 9.3: Promotion as a change of version in each environment’s folder, one pull request at a time*



<a id="sec_9_3_1"></a>

### 9.3.1 Environment Folders

**Definition.** Environment folders hold the desired state of each environment in separate paths of a repository.

**Purpose.** They make the state of every environment visible at once.

**What it includes.** A folder per environment with values or overlays. Shared bases. Version references for each component. Owners per folder. Agents tracking their own folder.

**Why it is needed.** Branches per environment hide differences in merge histories. Folders show them in one view.

<a id="sec_9_3_2"></a>

### 9.3.2 Promotion by Pull Request

**Definition.** Promotion by pull request moves a component version from one environment folder to the next through a reviewed change.

**Purpose.** It records who promoted what and when.

**What it includes.** Automated pull requests after success in the previous environment. Required checks and approvals. Batching of components when needed. Rollback by reverting the change.

**Why it is needed.** Manual edits to production folders skip earlier environments. Automated promotion requests keep the order.

<a id="sec_9_3_3"></a>

### 9.3.3 Promotion Checks

**Definition.** Promotion checks are the conditions a version must meet before moving to the next environment.

**Purpose.** They stop bad versions early.

**What it includes.** Health in the previous environment for a set time. Test results. No new alerts. Policy results. Change windows for production.

**Why it is needed.** Time alone is a weak check. Combine it with health signals and tests.

<a id="sec_9_3_4"></a>

### 9.3.4 Progressive Delivery

**Definition.** <span data-term="progressive-delivery">Progressive delivery</span> releases a change to a small part of users or capacity first and widens it as checks pass.

**Purpose.** It limits the impact of a bad change.

**What it includes.** Canary releases. Traffic splitting by percentage. Automated analysis of metrics. Automatic rollback. Waves across clusters and regions.

**Why it is needed.** Progressive delivery needs good metrics. Without them, the canary has nothing to judge.

<a id="sec_9_3_5"></a>

### 9.3.5 Versions and Rollbacks

**Definition.** Versions and rollbacks in GitOps are the references to component versions and the reverts that restore earlier ones.

**Purpose.** They make recovery a Git operation.

**What it includes.** Pinned versions or digests in folders. Reverts of promotion commits. Agents applying the earlier state. Data changes handled separately, since Git cannot revert them.

**Why it is needed.** Reverting a manifest does not revert a database migration. Plan data changes so that older versions still work.

**Example.** The retailer’s shared cluster add-ons moved through four folders: sandbox, non-production, production in the second region and production in the primary region. Each step waited 24 hours without new alerts.

> [!WARNING]
>
> ### Common Pitfall
>
> Promotion by copy and paste. An engineer copies the test folder to production and misses a file that differed on purpose. Production loses a setting it needed. Promote versions, not whole folders.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how changes move to production.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Manual edits by engineers | Small estates | Flexible; skipped steps and mistakes |
> | Automated promotion pull requests | Most estates | Ordered and recorded; needs good checks |
> | Progressive delivery with automated analysis | High-traffic services | Safest; needs metrics and tooling |

*Developed as a case:* [A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/rebuild-and-restore/index.html).

<a id="sec-rebuilding"></a>

## 9.4 Rebuilding an Environment from Code

If an environment cannot be rebuilt from code, something lives outside it. This section describes how rebuilds work and how to test them. <a href="#fig-9-4">Figure 9.4</a> rebuilds foundations, platforms, add-ons, then workloads and data, in that order.



<a id="fig-9-4"></a>

![Rebuilding an environment: foundations, platforms, add-ons, then workloads and data, all from code and backups](../../assets/diagrams/rendered/ch09-rebuild.png)

*Figure 9.4: Rebuilding an environment: foundations, platforms, add-ons, then workloads and data, all from code and backups*



<a id="sec_9_4_1"></a>

### 9.4.1 Rebuild Order

**Definition.** The rebuild order is the sequence in which layers of an environment are created from code.

**Purpose.** It handles dependencies so a rebuild runs without manual steps.

**What it includes.** Accounts and identity. Networks and DNS. Clusters and node pools. GitOps agents. Add-ons. Workloads. Data restores. Verification.

**Why it is needed.** A rebuild that stalls on an undocumented dependency is a lesson, not a failure. Each stall shows something to bring into code.

<a id="sec_9_4_2"></a>

### 9.4.2 Bootstrapping

**Definition.** Bootstrapping is the minimal set of steps that starts the automation which builds everything else.

**Purpose.** It breaks the circular dependency between automation and what it runs on.

**What it includes.** A small script or pipeline for the first cluster and agent. Credentials for the first steps. Documentation of the bootstrap. Tests of the bootstrap itself.

**Why it is needed.** Bootstraps that exist only in someone’s memory fail during a real disaster. Write and test them.

<a id="sec_9_4_3"></a>

### 9.4.3 Data in Rebuilds

**Definition.** Data in rebuilds is the restoration of databases, volumes and objects that code cannot recreate.

**Purpose.** It completes the rebuild with the information that matters.

**What it includes.** Backups in a separate account or vault. Restore order and consistency. Synthetic data for test environments. Verification of restored data. <a href="ch12-storage-backup-and-restore-on-kubernetes.md#sec-k8s-storage-backup">Chapter 12</a> covers restoring clusters.

**Why it is needed.** An environment rebuilt without its data is an empty shell. Practise restores as part of rebuilds.

<a id="sec_9_4_4"></a>

### 9.4.4 Regular Rebuild Tests

**Definition.** Regular rebuild tests destroy and recreate environments on a schedule.

**Purpose.** They prove code describes everything and keep rebuilds fast.

**What it includes.** Weekly or monthly rebuilds of test environments. Timed runs with targets. Lists of manual steps found. Tasks to remove each step. Yearly rebuilds of production layers in isolation.

**Why it is needed.** The first rebuild of an environment always finds manual steps. The tenth finds none, which is the point.

<a id="sec_9_4_5"></a>

### 9.4.5 Rebuilds and Recovery

**Definition.** Rebuilds for recovery use the same code and process to recover from destructive incidents.

**Purpose.** They make disaster recovery a practised routine.

**What it includes.** Code and images in a vault that production cannot alter. Bootstraps that work without production systems. Targets aligned with recovery objectives. Links to the recovery plan. The *Cloud and Network Architecture Handbook*, <a href="ch16-networks-as-code.md#sec-networks-as-code">Chapter 16</a> (Disaster Recovery and Multi-Region Architecture), describes the design.

**Why it is needed.** Rebuild code that depends on production registries or repositories fails when those are the casualty. Keep copies in the vault.

**Example.** In year 2 the retailer’s first full rebuild of a test environment took about two days. It stopped at 14 manual steps, including a DNS zone delegation and a certificate created by hand.

> [!WARNING]
>
> ### Common Pitfall
>
> The production dependency. Rebuild code pulls images and modules from production registries. An attack encrypts those registries, and the rebuild cannot start. Keep copies of everything a rebuild needs in the vault.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how often environments are rebuilt.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Never, rebuild only when needed | Static estates | No effort; rebuilds untested |
> | Test environments monthly | Most estates | Proves code; catches manual steps early |
> | Test environments weekly and production layers yearly | Estates with strict recovery targets | Highest confidence; time and cost |

*Developed as a case:* [A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/rebuild-and-restore/index.html).

<a id="sec-emergency-changes"></a>

## 9.5 Emergency Changes

Incidents sometimes need changes faster than a review. This section describes how to make them without breaking the model. <a href="#fig-9-5">Figure 9.5</a> shows an emergency change that ends back in Git.



<a id="fig-9-5"></a>

![An emergency change path that ends back in Git](../../assets/diagrams/rendered/ch09-emergency.png)

*Figure 9.5: An emergency change path that ends back in Git*



<a id="sec_9_5_1"></a>

### 9.5.1 Fast-Track Changes

**Definition.** Fast-track changes are urgent pull requests with a shortened review path.

**Purpose.** They keep urgent changes in Git and visible.

**What it includes.** One reviewer from an on-call rota. Automated checks still required. Labels for emergency changes. Review after the incident.

**Why it is needed.** Fast-track paths used for convenience become the normal path. Track their use and review the reasons.

<a id="sec_9_5_2"></a>

### 9.5.2 Break-Glass Changes

**Definition.** A break-glass change is a direct change to the estate when Git or pipelines are unavailable or too slow.

**Purpose.** It allows recovery when the normal path is broken.

**What it includes.** Elevated roles with alerts. Pausing reconciliation for the affected objects. The change made and recorded. Rewriting into Git before resuming. Review after use.

**Why it is needed.** If agents are not paused, they undo the break-glass change within minutes. If they are paused and forgotten, drift grows. Both need a checklist.

<a id="sec_9_5_3"></a>

### 9.5.3 Pausing Reconciliation

**Definition.** Pausing reconciliation stops agents from applying Git to selected objects for a time.

**Purpose.** It protects deliberate temporary differences during incidents.

**What it includes.** Pause annotations or settings per object or application. Time limits. Alerts on long pauses. Reports of paused objects.

**Why it is needed.** A pause without a time limit becomes permanent drift. Every pause needs an owner and an expiry.

<a id="sec_9_5_4"></a>

### 9.5.4 Writing Back to Git

**Definition.** Writing back to Git records an emergency change in code after the fact.

**Purpose.** It keeps Git the source of truth.

**What it includes.** A pull request within a set time, such as two working days. Links to the incident. Removal of the pause. Checks that the agent shows no difference.

**Why it is needed.** Emergency changes not written back are reverted at the next sync or become hidden drift.

<a id="sec_9_5_5"></a>

### 9.5.5 Learning from Emergencies

**Definition.** Learning from emergencies reviews why the normal path was not enough.

**Purpose.** It reduces future emergency changes.

**What it includes.** Reviews of each break-glass use. Faster pipelines where they were the bottleneck. Missing runbook steps. New automation for repeated emergency fixes.

**Why it is needed.** Frequent emergency changes signal slow or fragile pipelines. Fix the path, not only the incident.

**Example.** In year 2 the retailer recorded 19 break-glass changes to clusters. All were written back to Git within two working days, and three led to pipeline improvements.

> [!WARNING]
>
> ### Common Pitfall
>
> The forgotten pause. An engineer pauses reconciliation during an incident and never resumes it. Months later the application still ignores Git, and a security fix never arrives. Give pauses expiries and alert on them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how emergency changes are made.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fast-track pull requests only | Estates with fast, reliable pipelines | Everything in Git; depends on pipeline availability |
> | Break-glass with agent pause | Estates needing a fallback | Recovery when Git fails; needs discipline |
> | Both, with reviews of every use | Most estates | Flexible and controlled; more process |

*Developed as a case:* [A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/rebuild-and-restore/index.html).

<a id="sec-test-rebuild"></a>

## 9.6 Worked Example — Rebuilding the Test Environment in Two Hours

**Context and constraints.** In year 2 the retailer’s order platform had a test environment with one cluster, a managed database, queues and DNS. The resilience team wanted proof that the platform could be rebuilt from code. The first attempt took about two days and stopped at 14 manual steps.

**Approach.** The Kubernetes platform team and the order platform team rebuilt the test environment every month. After each rebuild, they removed the manual steps that cost most time: seven after the first, then two or three each month. The bootstrap became a pipeline stored in the vault.

<a id="tbl-9-2"></a>



Table 9.2: The retailer’s rebuild drills

| Rebuild | Month | Duration | Manual steps | Main fix after |
|:---|:---|:---|:---|:---|
| 1 | 14 | About 2 days | 14 | DNS delegation and certificates into code |
| 2 | 15 | 9 hours | 7 | Database restore automated |
| 3 | 16 | 5 hours | 4 | Secrets bootstrap from the vault |
| 4 | 17 | 3 hours | 2 | Node pools pre-sized for restore |
| 5 | 18 | 2 hours | 0 | None |



**Decisions.** The rebuild used only code, images and backups from the vault. Test data came from a masked copy refreshed weekly. The rebuild ran on the first Monday of each month and its duration was a team measure. <a href="#fig-9-6">Figure 9.6</a> shows the monthly rebuild from the vault and the hidden dependency found in month 16.



<a id="fig-9-6"></a>

![The retailer’s monthly test rebuild from the vault. Dashed: the hidden dependency found in month 16](../../assets/diagrams/rendered/ch09-testrebuild.png)

*Figure 9.6: The retailer’s monthly test rebuild from the vault. Dashed: the hidden dependency found in month 16*



**Failure scenario.** In month 16 the rebuild passed, but a check found that two add-ons had pulled images from the production registry. Their manifests named the registry directly instead of using the environment setting. In a real recovery after an attack on production, those add-ons would not have started.

**Outcome.** The manifests of every environment moved to an environment-specific registry setting, and an admission policy in rebuild environments rejected images from production registries. From month 18, the monthly rebuild took about two hours with no manual steps. The same method shaped the order platform’s rebuild exercises of months 27 and 33. The *Cloud and Network Architecture Handbook*, <a href="ch16-networks-as-code.md#sec-networks-as-code">Chapter 16</a> (Disaster Recovery and Multi-Region Architecture), describes those exercises. Their month 27 finding, manifests in the vault still pointing to the production registry, showed that the vault copies had been missed.

> [!NOTE]
>
> ### Review Checklist — GitOps for Infrastructure
>
> - □ Desired state lives in Git, and agents reconcile it continuously.
> - □ Agents run per cluster with least-privilege credentials; repositories are protected.
> - □ Rendered manifests are shown in pull requests before merge.
> - □ Promotion moves versions between environment folders through automated pull requests with checks.
> - □ Critical objects are protected from accidental pruning.
> - □ Test environments are rebuilt from code on a schedule, and manual steps are tracked to zero.
> - □ Rebuilds use only code, images and backups from the vault.
> - □ Emergency changes have a fast-track path and a break-glass path, and all end back in Git.

*Developed as a case:* [A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/rebuild-and-restore/index.html).

<a id="sec_9_7"></a>

## 9.7 Chapter Review

<a id="sec_9_7_1"></a>

### 9.7.1 Key Takeaways

- GitOps declares desired state in Git and lets agents reconcile the estate continuously.
- Pull agents keep write credentials inside each environment and correct drift.
- Promotion moves versions between environment folders through reviewed, automated changes.
- Regular rebuilds prove that code describes everything and turn recovery into routine.
- Emergency changes need a defined path that pauses agents and ends with the change in Git.

<a id="sec_9_7_2"></a>

### 9.7.2 Review Questions

1.  Could you rebuild your test environment from code today, and how long would it take?
2.  How many objects in your clusters differ from Git right now?
3.  Who can merge to the repository that controls production clusters?
4.  Which of your rebuild steps depend on production systems?
5.  How many break-glass changes were never written back to Git?

<a id="sec_9_8"></a>

## 9.8 Further Reading

- *Secure Software Delivery Handbook*, [Chapter 15](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd) (Securing the CI/CD System): protecting pipelines and GitOps controllers.
- *Solutions Architecture Handbook*, [Chapter 15](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch15-deployment-and-operations.md#sec_ch_15) (Deployment and Operations): deployment strategies at solution level.
- <span data-source="opengitops-principles">OpenGitOps</span>: the four principles of GitOps.

---

← [8. Testing Infrastructure Code](ch08-testing-infrastructure-code.md) · [Contents](../../README.md) · [10. Kubernetes Internals](ch10-kubernetes-internals.md) →
