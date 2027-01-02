← [12. Storage, Backup and Restore on Kubernetes](ch12-storage-backup-and-restore-on-kubernetes.md) · [Contents](../../README.md) · [14. TCP/IP for Infrastructure Engineers](ch14-tcp-ip-for-infrastructure-engineers.md) →

<a id="sec-extending-clusters"></a>

# 13. Extending and Operating Clusters

A bare cluster runs pods. A useful cluster also issues certificates, manages DNS, syncs secrets, enforces policies and sometimes creates cloud resources. These come from extensions: custom resources, operators and add-ons. This chapter explains how clusters are extended and how cloud resources can be managed from Kubernetes. It then covers add-ons, fleet upgrades and fleet operations. It closes with the retailer upgrading its whole fleet of clusters in one quarter.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody knows which operators run in which clusters, or who owns them.
> - Add-on versions differ between clusters without a reason.
> - Teams ask whether cloud databases should be created from Kubernetes.
> - Each cluster upgrade is a project with its own plan.
> - Store or edge clusters drift because they are upgraded by hand.

> [!TIP]
>
> ### Key Takeaway
>
> Custom resources and operators extend the Kubernetes API with new kinds of objects and the controllers that manage them. Some operators create cloud resources from clusters. A standard add-on set gives every cluster the same base. Fleets are upgraded in rings with the same pipeline. Fleet tools apply one desired state to many clusters and report drift.

<a id="sec-operators"></a>

## 13.1 Custom Resources and Operators

Kubernetes can learn new kinds of objects. This section describes custom resources and the operators that act on them. <a href="#fig-13-1">Figure 13.1</a> shows the definition, resources and controller that make an operator.



<a id="fig-13-1"></a>

![An operator: a custom resource definition, custom resources and a controller that reconciles them](../../assets/diagrams/rendered/ch13-operator.png)

*Figure 13.1: An operator: a custom resource definition, custom resources and a controller that reconciles them*



<a id="sec_13_1_1"></a>

### 13.1.1 Custom Resource Definitions

**Definition.** A custom resource definition adds a new kind of object to the Kubernetes API, with its own schema and versions.

**Purpose.** It lets platforms describe their own concepts, such as certificates or databases, as Kubernetes objects.

**What it includes.** Schemas with validation. Versions and conversion between them. Status sub-resources. Printer columns. Scope by namespace or cluster.

**Why it is needed.** Custom resources are stored in etcd like other objects. Many large custom resources slow the API server for everyone.

<a id="sec_13_1_2"></a>

### 13.1.2 Operators

**Definition.** A <span data-term="kubernetes-operator">Kubernetes operator</span> is a controller that manages an application or service through custom resources, encoding operational knowledge in code.

**Purpose.** It automates install, upgrade, backup and repair of complex software.

**What it includes.** Reconcile loops for custom resources. Management of pods, services and volumes. Calls to external systems. Status and events. Maturity levels from install only to full automation.

**Why it is needed.** An operator runs with broad rights inside the cluster. An abandoned or buggy operator becomes a risk for every workload.

<a id="sec_13_1_3"></a>

### 13.1.3 Choosing Operators

**Definition.** Choosing operators is the review of an operator’s quality, support and risk before installing it.

**Purpose.** It avoids adding fragile automation to shared clusters.

**What it includes.** Project activity and maintainers. Versions supported. Rights it requests. Upgrade path for its custom resources. Backup and restore behaviour. Load it puts on the API server.

**Why it is needed.** <a href="ch10-kubernetes-internals.md#sec-k8s-internals">Chapter 10</a> showed how one tool can slow a cluster. Review the operator’s API use as well as its features.

<a id="sec_13_1_4"></a>

### 13.1.4 Writing Operators

**Definition.** Writing operators is building a custom controller for an internal platform concept.

**Purpose.** It encodes an organization’s own operational rules.

**What it includes.** Frameworks and libraries for controllers. Idempotent reconcile logic. Status conditions. Tests against real clusters. Versioning of custom resources.

**Why it is needed.** Most organizations need few custom operators. A pipeline or a module is often simpler to own.

<a id="sec_13_1_5"></a>

### 13.1.5 Operator Lifecycle

**Definition.** Operator lifecycle is the installation, upgrade and removal of operators and their custom resources.

**Purpose.** It keeps extensions current without breaking the objects they manage.

**What it includes.** Versions pinned in Git. Upgrades of definitions before controllers. Conversion of stored objects. Removal order: custom resources first, then the operator.

**Why it is needed.** Removing an operator before its custom resources leaves stuck finalizers, as <a href="ch10-kubernetes-internals.md#sec-k8s-internals">Chapter 10</a> described.

**Example.** In year 2 the retailer’s shared clusters ran 14 operators. The platform team owned 11; three were owned by data and AI teams with a named contact each.

> [!WARNING]
>
> ### Common Pitfall
>
> The orphaned operator. A team installs an operator for a trial and leaves. Two years later it runs with cluster-wide rights, three versions behind, and nobody knows what depends on it. Give every operator an owner and a review date.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide when to adopt an operator.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Never; use managed services | Small platforms | Least risk; less automation in clusters |
> | Well-supported operators for real needs | Most platforms | Useful automation; owners and reviews required |
> | Operators for everything, including own | Large platform teams | Strong automation; significant code to own |

<a id="sec-cloud-from-k8s"></a>

## 13.2 Managing Cloud Resources from Kubernetes

Some teams want to create databases and buckets the same way they deploy services. This section describes the options and their trade-offs. <a href="#fig-13-2">Figure 13.2</a> compares a code pipeline and a cluster controller for a cloud database.



<a id="fig-13-2"></a>

![Two ways to manage a cloud database: an infrastructure code pipeline or a cluster controller](../../assets/diagrams/rendered/ch13-cloudops.png)

*Figure 13.2: Two ways to manage a cloud database: an infrastructure code pipeline or a cluster controller*



<a id="sec_13_2_1"></a>

### 13.2.1 Cloud Resource Controllers

**Definition.** Cloud resource controllers are operators that create and manage cloud provider resources from custom resources in a cluster.

**Purpose.** They let teams declare cloud resources next to their workloads.

**What it includes.** Provider-specific controllers. Cross-provider control planes. Custom resources for databases, buckets and queues. Credentials for the controller. Continuous reconciliation of drift.

**Why it is needed.** The cluster becomes a control plane for cloud resources. If it is lost, so is the management of those resources until it is rebuilt.

<a id="sec_13_2_2"></a>

### 13.2.2 Compositions and Platform APIs

**Definition.** Compositions are higher-level custom resources that bundle several cloud resources into one approved offering.

**Purpose.** They give teams simple, safe platform APIs.

**What it includes.** A team-facing resource such as “database”. Composed resources underneath with defaults and guardrails. Versions of compositions. Policies on allowed parameters.

**Why it is needed.** Compositions are a product. They need versions, documentation and owners like modules do.

<a id="sec_13_2_3"></a>

### 13.2.3 Pipelines or Controllers

**Definition.** The choice between pipelines and controllers decides whether cloud resources are created by planned runs or by continuous reconciliation.

**Purpose.** It sets how changes are reviewed and how drift is handled.

**What it includes.** Pipelines with plans reviewed before apply. Controllers that apply continuously. State in files or in the cluster. Skills of the teams. Mixed models by resource type.

**Why it is needed.** Mixing both for the same resource causes fights over ownership. Choose one owner per resource.

<a id="sec_13_2_4"></a>

### 13.2.4 Credentials for Controllers

**Definition.** Controller credentials are the cloud identities that controllers use to create resources.

**Purpose.** They decide the blast radius of a compromised cluster.

**What it includes.** Workload identities instead of keys. Rights limited to resource types and accounts. Separate controllers per team or environment. Audit of controller actions.

**Why it is needed.** A controller with administrator rights turns any cluster compromise into a cloud compromise. Scope it narrowly.

<a id="sec_13_2_5"></a>

### 13.2.5 Deletion and Protection

**Definition.** Deletion protection stops cloud resources from being removed when their custom resources are deleted by mistake.

**Purpose.** It prevents data loss from cluster mistakes.

**What it includes.** Policies that orphan resources on deletion. Provider deletion protection. Backups before deletion. Admission rules on who may delete.

**Why it is needed.** Deleting a namespace can delete every database its custom resources created. Set deletion policies before production use.

**Example.** The retailer kept cloud databases and networks in infrastructure code pipelines. In year 3 it allowed one controller for queues and buckets in development accounts only.

<a id="tbl-13-1"></a>



Table 13.1: Market examples of tools that manage cloud resources from Kubernetes (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Cloud resources from Kubernetes | <span data-product="crossplane">Crossplane</span>, <span data-product="aws-controllers-for-kubernetes">AWS Controllers for Kubernetes</span>, <span data-product="azure-service-operator">Azure Service Operator</span>, <span data-product="config-connector">Config Connector</span> | Providers covered, composition and maturity |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The namespace that took the database. A team cleans up a namespace in a cluster that manages cloud resources. The controller deletes the production database whose custom resource lived there. Orphan cloud resources on deletion and protect production namespaces.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how cloud resources for teams are created.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Infrastructure code pipelines | Most organizations | Reviewed plans; separate workflow |
> | Cluster controllers with compositions | Platforms with strong Kubernetes skills | One workflow for teams; cluster becomes critical |
> | Both, by resource type | Large platforms | Flexible; ownership rules required |

<a id="sec-add-ons"></a>

## 13.3 Cluster Add-ons

Every cluster needs the same base services. This section describes the standard add-on set and how it is managed. <a href="#fig-13-3">Figure 13.3</a> stacks the standard add-ons installed before workloads.



<a id="fig-13-3"></a>

![A standard add-on set in layers, installed on every cluster before workloads](../../assets/diagrams/rendered/ch13-addons.png)

*Figure 13.3: A standard add-on set in layers, installed on every cluster before workloads*



<a id="sec_13_3_1"></a>

### 13.3.1 The Standard Add-on Set

**Definition.** A standard add-on set is the list of components that every cluster of a kind runs, with pinned versions.

**Purpose.** It gives every cluster the same base so that workloads behave the same everywhere.

**What it includes.** Network plugin and DNS. Gateway or ingress. Storage drivers. Certificate and secret operators. Policy engine. Collectors. GitOps agent. Autoscalers.

**Why it is needed.** Clusters with different add-ons behave differently. A standard set lets one runbook work everywhere.

<a id="sec_13_3_2"></a>

### 13.3.2 Certificates and DNS Add-ons

**Definition.** Certificate and DNS add-ons issue certificates and publish DNS records for services automatically.

**Purpose.** They remove manual work that causes outages when forgotten.

**What it includes.** Certificate operators with issuers. Automatic renewal. DNS controllers that publish records from gateways. Limits on which zones each cluster may change.

**Why it is needed.** A DNS controller with rights to every zone can overwrite another team’s records. Limit zones per cluster.

<a id="sec_13_3_3"></a>

### 13.3.3 Secrets Add-ons

**Definition.** Secrets add-ons fetch secrets from an external store into the cluster or mount them into pods.

**Purpose.** They keep secrets out of Git and in a managed store.

**What it includes.** Synchronization operators. Volume drivers for secrets. Workload identity to the store. Refresh intervals. <a href="ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">Chapter 22</a> covers secrets in depth.

**Why it is needed.** Synced secrets become Kubernetes secrets that cluster administrators can read. Mount directly where the risk matters.

<a id="sec_13_3_4"></a>

### 13.3.4 Add-on Versions and Compatibility

**Definition.** Add-on compatibility is the set of versions of each add-on that work with each Kubernetes version.

**Purpose.** It decides the order of upgrades.

**What it includes.** Compatibility matrices. Pinned versions in Git. Upgrade notes. Tests in sandbox clusters. Records of the add-on set per cluster version.

**Why it is needed.** Add-ons often break before workloads in an upgrade. Check every add-on against the target version.

<a id="sec_13_3_5"></a>

### 13.3.5 Add-on Ownership

**Definition.** Add-on ownership names the team responsible for each add-on’s configuration, upgrades and incidents.

**Purpose.** It ensures someone acts when an add-on fails.

**What it includes.** Owner per add-on. Runbooks. Alerts routed to the owner. Review dates. Removal of unused add-ons.

**Why it is needed.** An add-on without an owner is upgraded by nobody until it blocks a cluster upgrade.

**Example.** The retailer’s standard set for regional clusters had 16 add-ons in year 2, pinned in one Git folder per cluster version. Store clusters ran a reduced set of 7.

<a id="tbl-13-2"></a>



Table 13.2: Market examples of certificate, DNS and secret add-ons (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Certificates and DNS | <span data-product="cert-manager">cert-manager</span>, <span data-product="externaldns">ExternalDNS</span> | Issuers and DNS providers supported |
| Secrets from external stores | <span data-product="external-secrets-operator">External Secrets Operator</span>, <span data-product="secrets-store-csi-driver">Secrets Store CSI Driver</span> | Sync or mount, stores supported |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The add-on that blocked the upgrade. A policy engine two major versions behind does not support the new Kubernetes version. The cluster upgrade waits a month while the policy rules are migrated. Keep add-ons current between cluster upgrades.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how add-on versions are managed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Per cluster | Few, different clusters | Flexible; drift and repeated work |
> | One set per cluster kind and version | Most fleets | Same base everywhere; set to maintain |
> | Provider-managed add-ons where offered | Managed services | Less work; provider pace and choices |

*Developed as a case:* [A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/cluster-operations/index.html).

<a id="sec-fleet-upgrades"></a>

## 13.4 Upgrading Clusters

<a href="ch10-kubernetes-internals.md#sec-k8s-internals">Chapter 10</a> described one cluster’s upgrade. This section describes upgrades across a fleet. <a href="#fig-13-4">Figure 13.4</a> shows each ring staying healthy before the next one starts.



<a id="fig-13-4"></a>

![Upgrade rings: each ring must stay healthy for a set time before the next starts](../../assets/diagrams/rendered/ch13-rings.png)

*Figure 13.4: Upgrade rings: each ring must stay healthy for a set time before the next starts*



<a id="sec_13_4_1"></a>

### 13.4.1 Upgrade Rings

**Definition.** Upgrade rings are ordered groups of clusters that receive an upgrade one after another, with a soak period between.

**Purpose.** They find problems on less important clusters first.

**What it includes.** Sandbox, non-production and production rings. Soak periods with health criteria. Store or edge clusters in waves. Rules for pausing and rollback.

**Why it is needed.** Upgrading all clusters at once turns one bug into a fleet-wide outage. Rings limit the blast radius.

<a id="sec_13_4_2"></a>

### 13.4.2 Upgrade Pipelines

**Definition.** An upgrade pipeline runs the same upgrade steps for every cluster from code.

**Purpose.** It makes upgrades repeatable and fast.

**What it includes.** Deprecated API scans. Control plane upgrade. Add-on updates from the new set. Node pool replacement. Checks after each step. Evidence stored.

**Why it is needed.** Hand-run upgrades differ every time. A pipeline makes the twentieth cluster as safe as the first.

<a id="sec_13_4_3"></a>

### 13.4.3 Health Criteria for Promotion

**Definition.** Health criteria for promotion are the measurable signals that allow an upgrade to move to the next ring.

**Purpose.** They replace opinion with evidence.

**What it includes.** No new alerts for a set period. Error rates and latency of key services. Node and pod restarts. Add-on health. Sign-off from service owners for production rings.

**Why it is needed.** A soak period without criteria is just waiting. Define what healthy means.

<a id="sec_13_4_4"></a>

### 13.4.4 Workload Readiness for Upgrades

**Definition.** Workload readiness is the state in which services survive node drains during upgrades.

**Purpose.** It lets upgrades run without coordinating with every team.

**What it includes.** Several replicas. Disruption budgets. Graceful shutdown. No pods pinned to one node. Reports of services that block drains.

**Why it is needed.** One service with a strict disruption budget and one replica can block a drain for hours. Report and fix such services before upgrades.

<a id="sec_13_4_5"></a>

### 13.4.5 Rollback and Recovery

**Definition.** Upgrade rollback restores a cluster to a working state when an upgrade fails.

**Purpose.** It limits the damage of a bad upgrade.

**What it includes.** Control planes usually cannot be downgraded. Node pools kept until verified. Add-on versions reverted from Git. Rebuild from code and backups as the last resort.

**Why it is needed.** Most control planes cannot go back. The real rollback is a tested rebuild, which <a href="ch12-storage-backup-and-restore-on-kubernetes.md#sec-k8s-storage-backup">Chapter 12</a> covers.

**Example.** From year 2 the retailer upgraded clusters three times a year in five rings, each healthy for 48 hours before the next.

> [!WARNING]
>
> ### Common Pitfall
>
> The drain that never finished. A node pool replacement stalls for six hours because one service has one replica and a budget of zero disruptions. The upgrade window closes. Report blocking services in advance and require fixes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how long each ring soaks.
>
> | Option          | Choose when                  | Consequences                  |
> |:----------------|:-----------------------------|:------------------------------|
> | Hours           | Small fleets with good tests | Fast upgrades; less evidence  |
> | One to two days | Most fleets                  | Balanced; upgrades take weeks |
> | A week or more  | Regulated or fragile estates | Strong evidence; versions lag |

*Developed as a case:* [A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/cluster-operations/index.html).

<a id="sec-fleet-operations"></a>

## 13.5 Fleet Operations

Many clusters need one way of working. This section describes how fleets are managed. <a href="#fig-13-5">Figure 13.5</a> drives regional and store clusters from one Git repository.



<a id="fig-13-5"></a>

![One Git repository drives regional and store clusters through fleet tools and agents](../../assets/diagrams/rendered/ch13-fleet.png)

*Figure 13.5: One Git repository drives regional and store clusters through fleet tools and agents*



<a id="sec_13_5_1"></a>

### 13.5.1 Fleet Inventory

**Definition.** A fleet inventory lists every cluster with its purpose, location, versions, owner and add-on set.

**Purpose.** It answers what runs where.

**What it includes.** Cluster names and labels. Kubernetes and add-on versions. Regions and stores. Owners. Support dates. Generated from the clusters, not typed.

**Why it is needed.** A fleet inventory kept by hand is wrong within weeks. Generate it.

<a id="sec_13_5_2"></a>

### 13.5.2 Targeting by Labels

**Definition.** Targeting by labels applies configuration to groups of clusters chosen by their labels.

**Purpose.** It manages hundreds of clusters without listing each one.

**What it includes.** Labels for environment, region, country and hardware. Overlays per group. Waves of stores by label. Exceptions recorded as labels.

**Why it is needed.** Ad hoc exceptions per cluster defeat fleet management. Express differences as labels and overlays.

<a id="sec_13_5_3"></a>

### 13.5.3 Edge and Store Clusters

**Definition.** Edge clusters are small clusters in stores, factories or branches that run local services near users and devices.

**Purpose.** They keep local services running when wide-area links fail.

**What it includes.** Lightweight Kubernetes distributions. One to three nodes. Limited bandwidth and remote hands. Pull-based configuration. Local data with sync.

**Why it is needed.** Edge clusters cannot be visited easily. Updates must be safe to apply remotely, and failures must recover alone.

<a id="sec_13_5_4"></a>

### 13.5.4 Drift and Compliance Reports

**Definition.** Drift reports show clusters whose state differs from the fleet repository or standards.

**Purpose.** They keep a fleet consistent.

**What it includes.** Sync status per cluster. Version reports. Policy compliance. Clusters offline for long periods. Alerts on drift beyond limits.

**Why it is needed.** Offline store clusters miss updates and come back old. Report and catch them up when they return.

<a id="sec_13_5_5"></a>

### 13.5.5 Fleet Cost and Capacity

**Definition.** Fleet cost and capacity management tracks what each cluster uses and costs.

**Purpose.** It finds waste and plans growth across the fleet.

**What it includes.** Utilization per cluster and node pool. Costs by team through labels. Idle clusters. Planned growth. Links to FinOps reports.

**Why it is needed.** Clusters created for projects outlive them. Review the fleet for idle clusters every quarter.

**Example.** The retailer’s 220 store clusters ran a lightweight distribution on one node each, two in the 12 largest stores. One fleet tool applied the same repository to them in store rings: the lab, the 12 pilot stores, then waves by country. The *Enterprise Cloud Strategy Handbook*, <a href="ch08-testing-infrastructure-code.md#sec-testing-iac">Chapter 8</a> (Edge, Stores and Workplace Infrastructure), uses the same rings.

<a id="tbl-13-3"></a>



Table 13.3: Market examples of fleet management and lightweight distributions (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Fleet management | Rancher <span data-product="rancher-fleet">Fleet</span>, <span data-product="open-cluster-management">Open Cluster Management</span>, <span data-product="azure-kubernetes-fleet-manager">Azure Kubernetes Fleet Manager</span> | Scope, targeting and edge support |
| Lightweight distributions | <span data-product="k3s">K3s</span> | Footprint and packaging |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The store that came back old. A store cluster is offline for three weeks during a refit. When it reconnects it receives four updates at once, and one migration fails. Apply catch-up updates in order and test the path.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how edge clusters are updated.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By hand on site | A few sites | No tooling; slow and inconsistent |
> | Pull-based fleet updates in waves | Many sites | Consistent; needs offline handling |
> | Replace whole devices with new images | Very simple edge services | Clean state; device logistics |

*Developed as a case:* [A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/cluster-operations/index.html).

<a id="sec-fleet-upgrade"></a>

## 13.6 Worked Example — Upgrading the Fleet in One Quarter

**Context and constraints.** In year 3 a new Kubernetes minor version reached the managed service. The retailer had to upgrade two sandbox clusters, six regional clusters and 220 store clusters within one quarter, avoiding the December freeze. Store upgrades could only run between 22:00 and 06:00 local time.

**Approach.** The platform team, with the store and edge team for the store waves, ran the upgrade pipeline through five rings. Store clusters went in waves by country, starting with the two smallest.

<a id="tbl-13-4"></a>



Table 13.4: The retailer’s upgrade rings

| Ring | Clusters | Started | Result |
|:---|:---|:---|:---|
| 0 Sandbox | 2 | Week 1 | Two add-ons updated for the new version |
| 1 Non-production | 2 | Week 2 | 6 services blocked drains; fixed by teams |
| 2 Production, second region, and data | 2 | Week 4 | Healthy after 48 h |
| 3 Production, primary region, and AI | 2 | Week 5 | Healthy after 48 h |
| 4 Stores, five waves | 220 | Weeks 6–10 | 3 stores failed; recovered by rebuild |



**Decisions.** Ring 1 found six services with one replica or strict disruption budgets. Their teams fixed them before production. In the stores, the team kept the previous node image on each device so that a failed upgrade could boot the old one. <a href="#fig-13-6">Figure 13.6</a> shows the store upgrade waves and the fallback used by three stores.



<a id="fig-13-6"></a>

![Store upgrade waves with automatic fallback; dashed: path used by three stores](../../assets/diagrams/rendered/ch13-storeup.png)

*Figure 13.6: Store upgrade waves with automatic fallback; dashed: path used by three stores*



**Failure scenario.** In wave 2, three stores failed to come back because their disks were nearly full with old images. The fallback image booted, but local sync had stopped. The stores took card payments through their fallback path until a rebuild at 05:10.

**Outcome.** All 228 clusters were on the new version in ten weeks, two before the freeze. The pipeline gained a disk space check and image clean-up before store upgrades. The upgrade took about 60 engineer-hours, against about 400 for the year 1 upgrade.

> [!NOTE]
>
> ### Review Checklist — Extending and Operating Clusters
>
> - □ Every operator and add-on has an owner, a pinned version and a review date.
> - □ Cloud resources have one owner each: a pipeline or a controller.
> - □ Controllers that create cloud resources have narrow rights and deletion protection.
> - □ Each cluster kind runs a standard add-on set from Git.
> - □ Upgrades run through a pipeline in rings with health criteria.
> - □ Services that block drains are reported and fixed before upgrades.
> - □ The fleet inventory is generated from clusters, with versions and owners.
> - □ Edge clusters update in waves with a fallback and a catch-up path.

*Developed as a case:* [A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/cluster-operations/index.html).

<a id="sec_13_7"></a>

## 13.7 Chapter Review

<a id="sec_13_7_1"></a>

### 13.7.1 Key Takeaways

- Custom resources and operators extend Kubernetes; each operator brings automation and risk.
- Managing cloud resources from clusters makes the cluster a control plane; choose it deliberately.
- A standard add-on set gives every cluster the same base and makes runbooks portable.
- Fleet upgrades run in rings through one pipeline, with health criteria between rings.
- Fleet tools apply one desired state to many clusters and report drift, including at the edge.

<a id="sec_13_7_2"></a>

### 13.7.2 Review Questions

1.  Which operators run in your clusters, and who owns each?
2.  Which cloud resources could a cluster mistake delete?
3.  How many different add-on versions run across your fleet?
4.  How many engineer-hours did your last fleet upgrade take?
5.  What happens to an edge cluster that is offline during an upgrade?

<a id="sec_13_8"></a>

## 13.8 Further Reading

- *Cloud and Network Architecture Handbook*, Chapter 6 (Kubernetes Platform Architecture): fleet design and store clusters.
- *Solutions Architecture Handbook*, [Chapter 17](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch17-platform-architecture.md#sec_ch_17) (Platform Architecture): platforms for delivery teams.
- <span data-source="kubernetes-documentation">Kubernetes documentation</span>: custom resources and the operator pattern.

---

← [12. Storage, Backup and Restore on Kubernetes](ch12-storage-backup-and-restore-on-kubernetes.md) · [Contents](../../README.md) · [14. TCP/IP for Infrastructure Engineers](ch14-tcp-ip-for-infrastructure-engineers.md) →
