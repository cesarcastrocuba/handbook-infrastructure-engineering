← [11. Workloads, Scheduling and Autoscaling](ch11-workloads-scheduling-and-autoscaling.md) · [Contents](../../README.md) · [13. Extending and Operating Clusters](ch13-extending-and-operating-clusters.md) →

<a id="sec-k8s-storage-backup"></a>

# 12. Storage, Backup and Restore on Kubernetes

Clusters are rebuilt from code, but data is not. Volumes, databases and the state that operators create must be backed up and restored by other means. This chapter covers how Kubernetes attaches storage, when databases belong in clusters and how clusters are backed up. It then covers restores and the drills that prove them. It closes with the restore of a shared cluster’s workloads into the retailer’s second region.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody knows which pods hold data that exists nowhere else.
> - Volume snapshots exist, but no one has restored one into a new cluster.
> - Databases run on Kubernetes without an agreed backup and restore method.
> - Backups sit in the same account and region as the cluster they protect.
> - A regional recovery plan says “restore the cluster” without steps or timings.

> [!TIP]
>
> ### Key Takeaway
>
> Code rebuilds a cluster; backups restore its data. Storage classes and the Container Storage Interface attach volumes; snapshots copy them. Databases on Kubernetes need operators that handle backup, failover and upgrades. A cluster backup captures objects and volumes, kept away from the cluster. Only drills that restore into a fresh cluster in another region prove that recovery works.

<a id="sec-volumes-csi"></a>

## 12.1 Volumes and the Container Storage Interface

Kubernetes attaches storage to pods through a standard interface. This section describes volumes, claims, storage classes and snapshots. <a href="#fig-12-1">Figure 12.1</a> follows a claim through storage class and CSI driver to a disk.



<a id="fig-12-1"></a>

![From a claim to a disk: storage classes and CSI drivers provision volumes for pods](../../assets/diagrams/rendered/ch12-csi.png)

*Figure 12.1: From a claim to a disk: storage classes and CSI drivers provision volumes for pods*



<a id="sec_12_1_1"></a>

### 12.1.1 Persistent Volumes and Claims

**Definition.** A persistent volume is storage in a cluster that outlives pods; a persistent volume claim is a pod’s request for such storage.

**Purpose.** They separate what an application needs from how storage is provided.

**What it includes.** Size and access modes. Binding of claims to volumes. Reclaim policies that keep or delete data. Volume expansion. Zone placement of block volumes.

**Why it is needed.** A reclaim policy of delete removes data when a claim is deleted. Dynamically provisioned volumes inherit the storage class’s policy, and most classes default to delete. For important data, keep volumes after claims go.

<a id="sec_12_1_2"></a>

### 12.1.2 Storage Classes

**Definition.** A storage class describes a kind of storage that a cluster can provision on demand.

**Purpose.** It lets teams ask for storage by purpose rather than by device.

**What it includes.** Provisioner and parameters. Performance tiers. Zonal or replicated volumes. Encryption settings. Binding that waits for the pod’s zone.

**Why it is needed.** Zonal block volumes pin pods to one zone. A pod cannot move to another zone without its data.

<a id="sec_12_1_3"></a>

### 12.1.3 The Container Storage Interface

**Definition.** The <span data-term="container-storage-interface">Container Storage Interface</span> is the standard API through which Kubernetes asks storage drivers to create, attach and snapshot volumes.

**Purpose.** It lets any storage system work with Kubernetes through a driver.

**What it includes.** Drivers from cloud providers and storage vendors. Provisioning, attachment and mounting. Snapshots and clones. Expansion. Topology awareness for zones.

**Why it is needed.** Driver versions and features differ. A snapshot feature that works in one provider may be missing on premises.

<a id="sec_12_1_4"></a>

### 12.1.4 Volume Snapshots

**Definition.** A volume snapshot is a point-in-time copy of a persistent volume taken through the storage driver.

**Purpose.** It provides fast, consistent copies for backup and cloning.

**What it includes.** Snapshot classes. Crash-consistent copies by default. Application hooks for consistent copies. Copies to other regions or accounts. Retention and clean-up.

**Why it is needed.** Snapshots often live in the same region and account as the volume. A snapshot that dies with its region is not a backup.

<a id="sec_12_1_5"></a>

### 12.1.5 Storage for Clusters on Premises

**Definition.** Storage for clusters on premises is provided by storage arrays with drivers or by software-defined storage running in the cluster.

**Purpose.** It gives on-premises clusters persistent volumes without cloud disks.

**What it includes.** Array drivers. Software-defined storage across node disks. Replication between nodes. Capacity and failure planning. Operations skills for the storage layer.

**Why it is needed.** Software-defined storage in the cluster adds a demanding system to run. Use it only with the skills to operate it.

**Example.** The retailer’s shared clusters offered three storage classes: zonal standard, zonal fast and regional replicated. The *Cloud and Network Architecture Handbook*, <a href="ch07-configuration-management-and-image-pipelines.md#sec-config-images">Chapter 7</a> (Storage and Stateful Workloads), describes them.

<a id="tbl-12-1"></a>



Table 12.1: Market examples of software-defined storage for clusters (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Software-defined storage for clusters | <span data-product="rook">Rook</span>, <span data-product="longhorn">Longhorn</span>, <span data-product="openebs">OpenEBS</span>, <span data-product="portworx">Portworx</span> | Architecture, replication and support |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The deleted claim. A team deletes a namespace it believes is a test. It holds a production volume, and the storage class uses reclaim policy delete, so the data goes too. Use retain for data that matters, and protect production namespaces from deletion.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where cluster volumes are replicated.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Zonal volumes only | Stateless services and caches | Cheapest; pod tied to a zone |
> | Regional replicated volumes | Stateful workloads that must survive a zone | Zone failure covered; higher cost and latency |
> | Replication by the application | Databases with their own replication | Best control; application must support it |

<a id="sec-databases-on-k8s"></a>

## 12.2 Databases on Kubernetes

Databases can run in clusters, but should they? This section describes the options and what operators bring. <a href="#fig-12-2">Figure 12.2</a> shows one custom resource driving instances, backups and failover.



<a id="fig-12-2"></a>

![A database operator: one custom resource drives instances, backups and failover](../../assets/diagrams/rendered/ch12-dbops.png)

*Figure 12.2: A database operator: one custom resource drives instances, backups and failover*



<a id="sec_12_2_1"></a>

### 12.2.1 Managed Databases or Databases in Clusters

**Definition.** The choice between managed databases and databases in clusters decides who runs backup, failover and upgrades.

**Purpose.** It sets the operational burden of stateful data.

**What it includes.** Managed services with built-in backup and failover. Databases on Kubernetes with operators. Databases on virtual machines. Portability, cost and skills. The *Data Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery) (Backup, Restore and Disaster Recovery), covers data recovery design.

**Why it is needed.** Running a database in a cluster moves the provider’s work to the team. Choose it for a reason, not by default.

<a id="sec_12_2_2"></a>

### 12.2.2 Database Operators

**Definition.** A <span data-term="database-operator">database operator</span> is a controller that runs a database on Kubernetes, handling deployment, replication, backup and failover.

**Purpose.** It encodes the knowledge of a database administrator in software.

**What it includes.** Custom resources for clusters, backups and users. Automated failover. Continuous archiving of logs. Point-in-time recovery. Rolling upgrades.

**Why it is needed.** An operator is only as good as its tested recovery. Run its restore before trusting its backups.

<a id="sec_12_2_3"></a>

### 12.2.3 Stateful Workload Placement

**Definition.** Stateful workload placement spreads database replicas across zones and nodes with their own volumes.

**Purpose.** It keeps a database available when a node or zone fails.

**What it includes.** Anti-affinity between replicas. Zonal volumes per replica. Pod disruption budgets. Dedicated node pools. Priority classes.

**Why it is needed.** Two replicas on one node, or in one zone, fail together. Placement rules matter more for databases than for stateless services.

<a id="sec_12_2_4"></a>

### 12.2.4 Logical and Physical Backups

**Definition.** Logical backups export data as statements or records; physical backups copy the database’s files and logs.

**Purpose.** They support different restores: one table, or a whole database at a point in time.

**What it includes.** Logical exports for small databases and migrations. Physical base backups plus continuous logs for point-in-time recovery. Backups to object storage. Encryption and retention.

**Why it is needed.** Volume snapshots alone may capture a database mid-write. Use the database’s own backup method, or quiesce it first.

<a id="sec_12_2_5"></a>

### 12.2.5 Message Brokers and Search in Clusters

**Definition.** Message brokers and search engines in clusters are stateful systems whose data can often be rebuilt or replayed.

**Purpose.** Knowing what can be rebuilt reduces what must be backed up.

**What it includes.** Retention and replication in brokers. Search indexes rebuilt from sources. Caches that warm on start. Documentation of which data is the system of record.

**Why it is needed.** Backing up rebuildable data wastes time in a restore. Back up only what cannot be rebuilt, and test the rebuild.

**Example.** The order database stayed on a managed service. The shared clusters ran a message broker with three replicas. Product search never ran in them: it used 12 virtual machines until month 20, then a managed search service. Its index was rebuilt in recovery, as Chapters <a href="ch03-base-images-for-servers-and-containers.md#sec-base-images">3</a> and <a href="ch16-networks-as-code.md#sec-networks-as-code">16</a> of the *Cloud and Network Architecture Handbook* record.

<a id="tbl-12-2"></a>



Table 12.2: Market examples of database operators (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Database operators | <span data-product="cloudnativepg">CloudNativePG</span>, <span data-product="percona-operators">Percona Operators</span> | Engines supported, backup methods and licences |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The snapshot of a busy database. A team protects a database in a cluster with nightly volume snapshots only. The restored database will not start, because the snapshot caught files mid-write. Use the database’s own backup with logs, and test it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where a production database runs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Managed database service | Most databases in cloud | Least work; provider limits and cost |
> | Database operator in a cluster | Portability or unsupported engines | Control; team runs recovery |
> | Virtual machines | Licensed engines | Familiar tools; separate estate |

<a id="sec-backing-up-clusters"></a>

## 12.3 Backing up Clusters

A cluster holds more than volumes. This section describes what to back up and where to keep it. <a href="#fig-12-3">Figure 12.3</a> shows what a cluster backup holds and where it goes.



<a id="fig-12-3"></a>

![What a cluster backup contains and where it goes](../../assets/diagrams/rendered/ch12-backup.png)

*Figure 12.3: What a cluster backup contains and where it goes*



<a id="sec_12_3_1"></a>

### 12.3.1 What to Back Up

**Definition.** A cluster backup inventory lists the objects and data that cannot be recreated from code.

**Purpose.** It focuses backups on what matters.

**What it includes.** Volumes of stateful workloads. Objects created by controllers rather than Git. Secrets not held in an external store. Custom resources of operators. Certificates issued inside the cluster. For self-managed clusters, scheduled etcd snapshots, encrypted and copied to the vault, and restored only into a cluster of the same version.

**Why it is needed.** With GitOps, most objects come back from Git. The backup covers what Git does not hold.

<a id="sec_12_3_2"></a>

### 12.3.2 Cluster Backup Tools

**Definition.** A cluster backup tool captures Kubernetes objects and volume data and restores them into the same or another cluster.

**Purpose.** It makes cluster-level backup and restore repeatable.

**What it includes.** Backups by namespace or label. Volume snapshots or file-level copies. Schedules and retention. Hooks for application consistency. Restore with mapping of storage classes and namespaces.

**Why it is needed.** A restore into another cluster needs mappings for storage classes, regions and images. Define them before they are needed.

<a id="sec_12_3_3"></a>

### 12.3.3 Backup Location and Immutability

**Definition.** Backup location and immutability decide whether backups survive the failure or attack they protect against.

**Purpose.** They keep backups out of reach of the incident.

**What it includes.** Another account with separate credentials. Another region. Object lock or immutable retention. Copies of images and charts. Access only for the backup service.

**Why it is needed.** Backups the production administrator can delete do not survive a compromise. Store them in a vault the cluster cannot change.

<a id="sec_12_3_4"></a>

### 12.3.4 Consistency and Hooks

**Definition.** Backup consistency is the guarantee that copies reflect a state the application can start from.

**Purpose.** It turns copies into usable restores.

**What it includes.** Pre-backup hooks that flush or pause writes. Database-native backups instead of snapshots. Ordering across related volumes. Volume group snapshots, generally available since Kubernetes 1.36, which copy a labelled set of claims at one crash-consistent point; check driver support first. Records of what each backup contains.

**Why it is needed.** A set of volumes copied minutes apart may not match. Group related data and take it together.

<a id="sec_12_3_5"></a>

### 12.3.5 Backup Monitoring

**Definition.** Backup monitoring checks that backups ran, completed and can be read.

**Purpose.** It finds failed backups before a restore needs them.

**What it includes.** Alerts on failed or missing backups. Size and duration trends. Periodic test restores. Reports per workload. Owners for each backup.

**Why it is needed.** A backup job that fails quietly for weeks is found during the incident. Alert on every failure.

**Example.** From year 2, the retailer’s backup tool copied cluster objects and volume snapshots daily to the backup vault in a separate cloud organization, in the primary region. Copies were immutable for 35 days. Until month 25, copies to the second region left out the zonal fast class.

<a id="tbl-12-3"></a>



Table 12.3: Market examples of Kubernetes backup and restore tools (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Kubernetes backup and restore | <span data-product="velero">Velero</span>, <span data-product="veeam-kasten">Veeam Kasten</span> | Scope, policies, integrations and licences |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The backup next to the cluster. Volume snapshots stay in the production account. An attacker with production rights deletes the cluster and the snapshots together. Copy backups to a separate vault with immutable retention.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how often cluster data is backed up.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Daily | Most workloads with data | Simple; up to a day of loss |
> | Hourly or continuous | Important data | Lower loss; more storage and cost |
> | Continuous log archiving | Databases | Point-in-time recovery; operator support needed |

*Developed as a case:* [A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/rebuild-and-restore/index.html).

<a id="sec-restoring-clusters"></a>

## 12.4 Restoring Clusters

A restore is more than reversing a backup. This section describes the order and the pieces of a cluster restore. <a href="#fig-12-4">Figure 12.4</a> sets the restore order, from cluster code to workloads and data.



<a id="fig-12-4"></a>

![Restore order: build the cluster from code, then platform add-ons, then data and workloads](../../assets/diagrams/rendered/ch12-restore.png)

*Figure 12.4: Restore order: build the cluster from code, then platform add-ons, then data and workloads*



<a id="sec_12_4_1"></a>

### 12.4.1 Restore Order

**Definition.** Restore order is the sequence in which a cluster’s layers are brought back.

**Purpose.** It avoids workloads starting before their dependencies exist.

**What it includes.** Cluster and networks from code. Add-ons such as storage drivers, certificates and secret operators. Secrets and identities. Volumes and databases. Workloads. Checks and traffic.

**Why it is needed.** Workloads restored before storage drivers or secrets fail and retry until engineers intervene. Order matters.

<a id="sec_12_4_2"></a>

### 12.4.2 Restoring into Another Cluster

**Definition.** Restoring into another cluster brings workloads and data into a new cluster, often in another region.

**Purpose.** It is how regional and destructive-attack recovery works.

**What it includes.** Mappings of storage classes and zones. Image registries reachable in the target region. DNS and certificates for new endpoints. Quotas in the target region. Network access to dependencies.

**Why it is needed.** Region-specific settings hide in manifests: registries, endpoints and key references. Find them in drills, not in incidents.

<a id="sec_12_4_3"></a>

### 12.4.3 Secrets and Identities in a Restore

**Definition.** Secrets and identities in a restore are the credentials and roles that restored workloads need to run.

**Purpose.** Without them, restored workloads cannot reach anything.

**What it includes.** External secret stores reachable from the target region. Workload identities bound to the new cluster. Keys replicated to the recovery region. Break-glass access for the restore team.

**Why it is needed.** Secrets tied to one region’s key service cannot be read elsewhere. Plan key and secret replication with the backup.

<a id="sec_12_4_4"></a>

### 12.4.4 Partial Restores

**Definition.** Partial restores bring back one namespace, workload or volume rather than a whole cluster.

**Purpose.** They fix most real incidents, which are local.

**What it includes.** Restores by namespace or label. Restores to a new namespace for inspection. Volume clones. Database point-in-time restores.

**Why it is needed.** Most restores are partial: a deleted namespace, a corrupted volume. Practise them as often as full restores.

<a id="sec_12_4_5"></a>

### 12.4.5 Verifying a Restore

**Definition.** Restore verification checks that restored workloads run and their data is complete and correct.

**Purpose.** It proves recovery instead of assuming it.

**What it includes.** Health and readiness of workloads. Data counts and checksums against records. Business tests such as an order placed. Timings for each step. Records of gaps.

**Why it is needed.** A cluster that is green is not proof. Check the data and a real transaction.

**Example.** The retailer’s recovery runbook placed volumes and databases after secrets and storage drivers. That order came from the drill described in the worked example.

> [!WARNING]
>
> ### Common Pitfall
>
> The region in the manifest. Manifests point at the primary region’s registry and key service. In a regional restore, images will not pull and secrets will not decrypt. Use per-region settings and test them by restoring elsewhere.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how regional restores of clusters are prepared.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Restore when needed | Low-tier workloads | Least effort; slow and uncertain |
> | Documented and drilled restore | Most production workloads | Known timings; drill effort |
> | Warm standby cluster | Tier 1 workloads | Fast recovery; continuous cost |

*Developed as a case:* [A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/rebuild-and-restore/index.html).

<a id="sec-restore-drills"></a>

## 12.5 Restore Drills

Only a restore proves a backup. This section describes how drills are run and what they measure. <a href="#fig-12-5">Figure 12.5</a> shows the drill cycle: plan, restore, verify, measure, fix.



<a id="fig-12-5"></a>

![A restore drill cycle: plan, restore, verify, measure, fix](../../assets/diagrams/rendered/ch12-drill.png)

*Figure 12.5: A restore drill cycle: plan, restore, verify, measure, fix*



<a id="sec_12_5_1"></a>

### 12.5.1 Drill Scope

**Definition.** Drill scope sets what each restore drill covers: a volume, a namespace, a cluster or a region.

**Purpose.** It builds confidence step by step.

**What it includes.** Monthly partial restores. Quarterly cluster restores. Yearly regional restores. Destructive-attack rebuilds. A calendar shared with service owners.

**Why it is needed.** Drills that only cover one volume do not prove a regional plan. Cover each level at its own rhythm.

<a id="sec_12_5_2"></a>

### 12.5.2 Measuring Against Objectives

**Definition.** Measuring against objectives compares drill timings and data loss with the recovery point and time objectives.

**Purpose.** It shows whether the design meets its promise.

**What it includes.** Time for each restore step. Data loss measured from the last backup. Comparison with <span data-term="recovery-time-objective">recovery time objective</span> and <span data-term="recovery-point-objective">recovery point objective</span>. Trends across drills.

**Why it is needed.** An objective that is never measured is a hope. Record the numbers every time.

<a id="sec_12_5_3"></a>

### 12.5.3 Automating Restores

**Definition.** Restore automation scripts or pipelines the steps of a restore so they run the same each time.

**Purpose.** It shortens restores and removes manual errors.

**What it includes.** Pipelines that create the cluster, add-ons and restores. Parameters for region and scope. Checks after each step. Logs as evidence.

**Why it is needed.** Manual restore steps are slow under stress. Automate the steps found in drills.

<a id="sec_12_5_4"></a>

### 12.5.4 Drills Without Harm

**Definition.** Drills without harm run restores in isolated environments so production is not affected.

**Purpose.** They allow frequent drills safely.

**What it includes.** Separate accounts or networks for restored clusters. No production traffic or credentials. Masked data where needed. Clean-up after the drill.

**Why it is needed.** A restored cluster that connects to production systems can send duplicate messages. Isolate it.

<a id="sec_12_5_5"></a>

### 12.5.5 Drill Findings

**Definition.** Drill findings are the problems a drill exposes, with owners and dates.

**Purpose.** They turn drills into improvements.

**What it includes.** A list of gaps by step. Owners and due dates. Re-test in the next drill. Reports to service owners and risk teams.

**Why it is needed.** Findings without owners recur in the next drill. Track them like incidents.

**Example.** From year 2 the retailer restored one volume and one namespace each month, and the shared production cluster each quarter. Restore results went to the risk team.

> [!WARNING]
>
> ### Common Pitfall
>
> The drill that changed nothing. A team runs a yearly drill, notes six gaps and files the report. A year later the same six gaps fail the same steps. Give every finding an owner and a date.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how often full cluster restores are drilled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Yearly | Low-tier clusters | Low effort; long gaps |
> | Quarterly | Shared production clusters | Regular evidence; moderate effort |
> | Monthly, automated | Critical clusters with automation | Strong evidence; needs pipelines |

*Developed as a case:* [A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/rebuild-and-restore/index.html).

<a id="sec-regional-restore"></a>

## 12.6 Worked Example — Restoring a Cluster into Another Region

**Context and constraints.** In month 22 the retailer drilled the restore of its primary shared production cluster into the second EU region. The order platform had its own warm standby and was out of scope. The drill covered the other 31 namespaces, 9 of them with persistent data, about 2.4 TB. The target was the four-hour regional recovery objective.

**Approach.** The platform team built a fresh cluster from code in an isolated account in the second region. It synced add-ons from Git and restored objects and volumes from the backup vault. It then ran each service’s checks.

<a id="tbl-12-4"></a>



Table 12.4: Steps of the retailer’s regional restore drills

| Step | Planned | First drill (month 22) | Second drill (month 25) |
|:---|:---|:---|:---|
| Cluster and add-ons from code | 45 min | 1 h 05 min | 50 min |
| Secrets and identities | 15 min | 1 h 40 min | 10 min |
| Volumes and objects restored | 1 h 30 min | 3 h 20 min | 1 h 15 min |
| Checks and fixes | 30 min | 1 h 05 min | 25 min |
| Total | 3 h | 7 h 10 min | 2 h 40 min |



**Decisions.** The first drill took 7 h 10 min. Three gaps explained most of it. Secrets in two namespaces were encrypted with a key held only in the primary region. Snapshots from the zonal fast class were not copied to the second region, so two volumes came from file-level backups. The restore started workloads before the storage driver was ready. <a href="#fig-12-6">Figure 12.6</a> shows the regional restore after the fixes and the early workload start.



<a id="fig-12-6"></a>

![The regional restore after fixes; dashed: the early workload start. Key replication and snapshot copies closed the other two gaps](../../assets/diagrams/rendered/ch12-regional.png)

*Figure 12.6: The regional restore after fixes; dashed: the early workload start. Key replication and snapshot copies closed the other two gaps*



**Failure scenario.** Had the region failed that month, two namespaces could not have been decrypted until the primary region returned. One was the store replenishment service, so stores would have ordered stock by hand until then.

**Outcome.** Keys for cluster secrets were replicated to the second region. Every storage class gained cross-region snapshot copies. The restore pipeline waited for add-on readiness before workloads. The second drill, in month 25, took 2 h 40 min within the four-hour objective. Both drills restored from the latest daily copy, so up to 24 hours of data could be lost. That met the 24-hour recovery point objective of these services. Quarterly cluster restores since stayed below three hours.

> [!NOTE]
>
> ### Review Checklist — Storage, Backup and Restore on Kubernetes
>
> - □ Every stateful workload is listed, with what can be rebuilt and what must be restored.
> - □ Storage classes keep important volumes after claims are deleted.
> - □ Databases use their own backup methods with logs, not snapshots alone.
> - □ Backups go to a vault in another account and region, immutable for a set period.
> - □ Keys and secrets needed in a restore are available in the recovery region.
> - □ The restore order is written and automated: cluster, add-ons, secrets, data, workloads.
> - □ Partial restores are drilled monthly; full cluster restores quarterly.
> - □ Drill timings are compared with recovery objectives, and findings have owners.

*Developed as a case:* [A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/rebuild-and-restore/index.html).

<a id="sec_12_7"></a>

## 12.7 Chapter Review

<a id="sec_12_7_1"></a>

### 12.7.1 Key Takeaways

- Code rebuilds clusters; only backups bring back data.
- Storage classes and the Container Storage Interface attach volumes; snapshots alone are not backups until copied away.
- Databases in clusters need operators and their own backup methods.
- Restores follow an order and need keys, registries and settings in the target region.
- Drills into fresh clusters in another region are the only proof that recovery works.

<a id="sec_12_7_2"></a>

### 12.7.2 Review Questions

1.  Which volumes in your clusters hold data that exists nowhere else?
2.  Where are your cluster backups stored, and who can delete them?
3.  Could your secrets be decrypted in another region today?
4.  When did you last restore a whole cluster, and how long did it take?
5.  Which findings from your last drill are still open?

<a id="sec_12_8"></a>

## 12.8 Further Reading

- *Data Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery) (Backup, Restore and Disaster Recovery): recovery design for data.
- *Cloud and Network Architecture Handbook*, Chapter 16 (Disaster Recovery and Multi-Region Architecture): recovery objectives and the vault.
- <span data-source="kubernetes-documentation">Kubernetes documentation</span>: persistent volumes, storage classes and snapshots.

---

← [11. Workloads, Scheduling and Autoscaling](ch11-workloads-scheduling-and-autoscaling.md) · [Contents](../../README.md) · [13. Extending and Operating Clusters](ch13-extending-and-operating-clusters.md) →
