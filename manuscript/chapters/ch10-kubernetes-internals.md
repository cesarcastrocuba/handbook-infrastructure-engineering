← [9. GitOps for Infrastructure](ch09-gitops-for-infrastructure.md) · [Contents](../../README.md) · [11. Workloads, Scheduling and Autoscaling](ch11-workloads-scheduling-and-autoscaling.md) →

<a id="sec-k8s-internals"></a>

# 10. Kubernetes Internals

Kubernetes hides many machines behind one API. When it works, teams rarely think about what happens behind that API. When it slows or fails, engineers need to know. This chapter explains the control plane, etcd and the API server, the scheduler and controllers, and what runs on each node. It then covers versions and upgrades. It closes with the diagnosis of a slow API server in one of the retailer’s shared clusters.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Deployments hang and nobody can say which component is slow.
> - Engineers restart pods without knowing what the kubelet or runtime did.
> - A managed cluster’s control plane throttles requests and teams do not know why.
> - Cluster upgrades are postponed until versions fall out of support.
> - Custom controllers or tools put unknown load on the API server.

> [!TIP]
>
> ### Key Takeaway
>
> Kubernetes is a set of controllers that read and write desired state through one API server, backed by etcd. The scheduler places pods; the kubelet and container runtime run them on nodes. Every client, from engineers to operators, shares the API server’s capacity. Versions move three times a year, so upgrades are a routine, not a project.

<a id="sec-control-plane"></a>

## 10.1 The Control Plane

The control plane decides what should run and where. This section describes its components and how they work together. <a href="#fig-10-1">Figure 10.1</a> arranges the control plane around the API server, with nodes below.



<a id="fig-10-1"></a>

![Kubernetes control plane components around the API server, with nodes below](../../assets/diagrams/rendered/ch10-cp.png)

*Figure 10.1: Kubernetes control plane components around the API server, with nodes below*



<a id="sec_10_1_1"></a>

### 10.1.1 The Control Plane

**Definition.** The Kubernetes <span data-term="control-plane">control plane</span> is the set of components that store desired state, decide placement and drive the cluster towards that state.

**Purpose.** It turns declarations into running workloads.

**What it includes.** The API server. The etcd data store. The scheduler. The controller manager with built-in controllers. Cloud controller integration. The <span data-source="kubernetes-documentation">Kubernetes documentation</span> describes each component.

**Why it is needed.** Every action in a cluster passes through the control plane. When it slows, deployments, scaling and recovery slow with it.

<a id="sec_10_1_2"></a>

### 10.1.2 Declarative Objects

**Definition.** Kubernetes objects are records of desired state, such as deployments, services and config maps, stored through the API.

**Purpose.** They let clients declare what they want instead of how to do it.

**What it includes.** A specification written by users. A status written by controllers. Metadata with names, labels and owners. Versions of each object. Finalizers that delay deletion.

**Why it is needed.** Specifications and status are written by different actors. Reading both shows whether the cluster has caught up with what was asked.

<a id="sec_10_1_3"></a>

### 10.1.3 Managed Control Planes

**Definition.** A managed control plane is a control plane run by a cloud provider as part of a managed Kubernetes service.

**Purpose.** It removes the work of running etcd and API servers.

**What it includes.** Provider-run API servers and etcd. Service levels for the API. Limits on request rates and objects. Version support windows. Limited access to control plane logs and settings.

**Why it is needed.** Managed control planes still have limits. A client that floods the API can throttle every team in the cluster.

<a id="sec_10_1_4"></a>

### 10.1.4 High Availability of the Control Plane

**Definition.** Control plane high availability is the replication of API servers and etcd so that the cluster survives the loss of a machine or zone.

**Purpose.** It keeps the cluster manageable during failures.

**What it includes.** Several API server replicas behind a load balancer. An odd number of etcd members across zones. Quorum rules. Backups of etcd. Provider-managed replication in managed services.

**Why it is needed.** Running workloads continue when the control plane is down, but nothing can change or recover. A cluster without a control plane is frozen.

<a id="sec_10_1_5"></a>

### 10.1.5 Control Plane Observability

**Definition.** Control plane observability is the metrics, logs and audit records that show how the control plane behaves.

**Purpose.** It lets engineers diagnose slowness and misuse.

**What it includes.** API request rates and latencies by verb and resource. etcd latency and size. Scheduler and controller queue depths. Audit logs of who called what. Provider dashboards for managed services.

**Why it is needed.** Without control plane metrics, a slow cluster looks like a slow application. Collect them from the first day.

**Example.** The retailer ran four shared clusters and two dedicated clusters on a managed Kubernetes service. Control plane metrics and audit logs went to the central platform from year 1.

> [!WARNING]
>
> ### Common Pitfall
>
> The frozen cluster. A team runs its own control plane with etcd on one machine. The machine fails, and nothing in the cluster can be changed or scaled for six hours. Run etcd with quorum across zones or use a managed control plane.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who runs the control plane.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Managed service | Most cloud clusters | No etcd to run; provider limits and versions |
> | Self-managed on virtual machines | On-premises or special needs | Full control; etcd and upgrades to run |
> | Hosted control planes for many clusters | Large fleets on premises | Efficient; another platform to run |

<a id="sec-etcd-api-server"></a>

## 10.2 etcd and the API Server

All state lives in etcd and all access goes through the API server. This section describes both and their limits. <a href="#fig-10-2">Figure 10.2</a> follows a request through authentication, authorization and admission to etcd.



<a id="fig-10-2"></a>

![A request through the API server: authentication, authorization, admission, then storage in etcd](../../assets/diagrams/rendered/ch10-api.png)

*Figure 10.2: A request through the API server: authentication, authorization, admission, then storage in etcd*



<a id="sec_10_2_1"></a>

### 10.2.1 etcd

**Definition.** etcd is the distributed key-value store that holds all Kubernetes objects, kept consistent by the Raft consensus protocol, as the <span data-source="etcd-documentation">etcd documentation</span> describes.

**Purpose.** It is the cluster’s single source of truth.

**What it includes.** An odd number of members. Writes confirmed by a majority. Revision history and compaction. Size limits per object and in total. Snapshots for backup.

**Why it is needed.** etcd is sensitive to disk and network latency. Slow disks show up as slow API calls everywhere.

<a id="sec_10_2_2"></a>

### 10.2.2 The API Server

**Definition.** The API server is the front end of the control plane that validates requests, applies rules and stores objects in etcd.

**Purpose.** It is the only path to cluster state.

**What it includes.** REST endpoints per resource. Authentication of users and workloads. Authorization through roles. Admission controllers that change or reject objects. Watches that stream changes to clients.

**Why it is needed.** Every controller, operator, agent and engineer shares the API server. One heavy client affects all.

<a id="sec_10_2_3"></a>

### 10.2.3 Watches and Caches

**Definition.** Watches are long-lived requests that stream changes to clients; caches keep local copies so clients need not list everything.

**Purpose.** They let controllers react quickly without overloading the API server.

**What it includes.** List once, then watch for changes. Informers that cache objects in clients. Resource versions to resume. Bookmarks to reduce reconnect cost.

**Why it is needed.** A client that lists all objects every few seconds instead of watching puts heavy load on the API server and etcd.

<a id="sec_10_2_4"></a>

### 10.2.4 Request Limits and Fairness

**Definition.** API priority and fairness is the API server feature that divides request capacity among clients by priority and flow.

**Purpose.** It stops one client from starving the others.

**What it includes.** Priority levels with shares of capacity. Flow schemas that classify requests by user or group. Queuing and rejection with retry signals. Metrics of rejected and queued requests.

**Why it is needed.** Without fairness rules, a runaway tool can block the controllers that keep workloads running.

<a id="sec_10_2_5"></a>

### 10.2.5 Object Counts and Size

**Definition.** Object counts and size are the number and volume of objects stored in etcd.

**Purpose.** They decide etcd performance and backup size.

**What it includes.** Counts per resource type. Large objects such as config maps with files. Events that expire. Old replica sets kept by deployments. Limits of managed services.

**Why it is needed.** Thousands of unused objects slow lists and backups. Clean them up and limit history.

**Example.** In year 2 one of the retailer’s shared production clusters held about 210,000 objects. Events and old replica sets made up more than half of them.

> [!WARNING]
>
> ### Common Pitfall
>
> Config maps as file stores. A team stores large files in config maps to avoid a volume. etcd grows, backups slow and API calls lag. Keep large data in object storage or volumes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how heavy API clients are controlled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | No controls | Small clusters with few tools | Simple; one client can slow all |
> | Fairness rules for known tools | Shared clusters | Protects critical controllers; rules to maintain |
> | Fairness rules and review of every new controller | Large shared platforms | Predictable; slower adoption of tools |

*Developed as a case:* [A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/cluster-operations/index.html).

<a id="sec-scheduler-controllers"></a>

## 10.3 Scheduler and Controllers

The scheduler and controllers turn objects into running pods. This section describes how they work. <a href="#fig-10-3">Figure 10.3</a> follows a deployment through controllers, scheduler and kubelet to running pods.



<a id="fig-10-3"></a>

![From a deployment to running pods: controllers create objects, the scheduler places pods, the kubelet starts them](../../assets/diagrams/rendered/ch10-sched.png)

*Figure 10.3: From a deployment to running pods: controllers create objects, the scheduler places pods, the kubelet starts them*



<a id="sec_10_3_1"></a>

### 10.3.1 The Scheduler

**Definition.** The scheduler is the control plane component that assigns each pending pod to a node.

**Purpose.** It places workloads where they fit and where policies allow.

**What it includes.** Filtering nodes by resources, taints and affinity. Scoring the remaining nodes. Binding the pod to the best node. Preemption of lower-priority pods. <a href="ch11-workloads-scheduling-and-autoscaling.md#sec-workloads-scheduling">Chapter 11</a> covers scheduling rules.

**Why it is needed.** Pods stay pending when no node fits. The pod’s events usually say exactly why.

<a id="sec_10_3_2"></a>

### 10.3.2 Controllers

**Definition.** A controller is a loop that watches objects and acts to make actual state match the specification.

**Purpose.** It is how Kubernetes automates everything from scaling to node health.

**What it includes.** Built-in controllers for deployments, replica sets, jobs and nodes. Cloud controllers for load balancers and volumes. Custom controllers from operators. Work queues and retries. Status updates.

**Why it is needed.** Controllers retry forever. A controller stuck in a loop can create load without anyone noticing.

<a id="sec_10_3_3"></a>

### 10.3.3 Owner References and Garbage Collection

**Definition.** Owner references link objects to the objects that created them; garbage collection deletes dependents when owners go.

**Purpose.** They keep the cluster clean when objects are deleted.

**What it includes.** Owner references on replica sets and pods. Foreground and background deletion. Orphaned objects. Finalizers that block deletion until clean-up finishes.

**Why it is needed.** A finalizer whose controller is gone blocks deletion forever. Namespaces stuck in terminating state usually have such finalizers.

<a id="sec_10_3_4"></a>

### 10.3.4 Leader Election

**Definition.** Leader election ensures that only one replica of a controller acts at a time.

**Purpose.** It allows controllers to run with several replicas without conflicting.

**What it includes.** Lease objects in the API. Renewal intervals and timeouts. Failover when the leader stops. Metrics of leader changes.

**Why it is needed.** Frequent leader changes signal API latency or node problems. Watch for them.

<a id="sec_10_3_5"></a>

### 10.3.5 Events

**Definition.** Kubernetes events are short-lived records of what controllers, the scheduler and kubelets did to objects.

**Purpose.** They are the first place to look when something does not happen.

**What it includes.** Events per object. Reasons such as failed scheduling or image pull errors. Expiry after a short time. Export to the central log platform for history.

**Why it is needed.** Events expire after about an hour by default. Export them, or the cause of last night’s failure is gone.

**Example.** The retailer’s platform team exported all cluster events to the log platform from year 1. Most pending-pod questions from delivery teams were answered from events in minutes.

> [!WARNING]
>
> ### Common Pitfall
>
> Stuck finalizers. A team uninstalls an operator before deleting its custom objects. The objects’ finalizers wait for a controller that no longer exists, and the namespace never deletes. Delete custom objects first, then the operator.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how cluster events are kept.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Default expiry only | Small clusters | Nothing to run; history lost within hours |
> | Exported to the log platform | Most clusters | History for diagnosis; log volume |
> | Exported and alerted on key reasons | Shared production clusters | Early warning; rules to tune |

<a id="sec-nodes-runtime"></a>

## 10.4 Nodes and the Container Runtime

Nodes run the pods the scheduler assigns. This section describes the kubelet, the container runtime and node health. <a href="#fig-10-4">Figure 10.4</a> stacks the node components from kubelet to containers.



<a id="fig-10-4"></a>

![Components on a Kubernetes node, from kubelet to containers](../../assets/diagrams/rendered/ch10-node.png)

*Figure 10.4: Components on a Kubernetes node, from kubelet to containers*



<a id="sec_10_4_1"></a>

### 10.4.1 The Kubelet

**Definition.** The kubelet is the agent on each node that starts, watches and reports on the pods assigned to that node.

**Purpose.** It turns pod specifications into running containers.

**What it includes.** Pod start and stop through the runtime. Health probes. Resource limits through control groups. Volume mounts. Status reports to the API server. Eviction under pressure.

**Why it is needed.** When a node is slow to report, the control plane may mark it unready and move its pods. Kubelet health matters as much as application health.

<a id="sec_10_4_2"></a>

### 10.4.2 Container Runtimes

**Definition.** A container runtime is the software that pulls images and runs containers on a node through the container runtime interface.

**Purpose.** It isolates containers using kernel features.

**What it includes.** Runtimes such as containerd and CRI-O. Image pulls and caches. Namespaces and control groups. Sandboxed runtime classes for untrusted workloads. <a href="ch04-virtualization-in-practice.md#sec-virtualization">Chapter 4</a> covers sandboxed runtimes.

**Why it is needed.** Image pulls are a common cause of slow starts. Cache images on nodes and keep them small.

<a id="sec_10_4_3"></a>

### 10.4.3 Node Resources and Eviction

**Definition.** Node eviction is the kubelet’s removal of pods when a node runs short of memory, disk or process identifiers.

**Purpose.** It protects the node from failing completely.

**What it includes.** Eviction thresholds. Reserved resources for the system and kubelet. Pod priority and quality of service in eviction order. Disk pressure from images and logs.

**Why it is needed.** Nodes without reserved resources can be pushed until the kubelet itself fails. Reserve resources for the system.

<a id="sec_10_4_4"></a>

### 10.4.4 Node Health

**Definition.** Node health is the set of conditions that show whether a node can run pods.

**Purpose.** It lets the cluster avoid and replace bad nodes.

**What it includes.** Ready, memory pressure, disk pressure and network conditions. Node problem detectors for kernel and hardware issues. Automatic repair in managed services. Cordon and drain for maintenance.

**Why it is needed.** A node that is ready but broken in ways the kubelet does not report keeps receiving pods. Problem detectors fill that gap.

<a id="sec_10_4_5"></a>

### 10.4.5 Debugging Nodes and Pods

**Definition.** Debugging nodes and pods is the diagnosis of problems on nodes without permanent changes.

**Purpose.** It finds causes while keeping nodes identical.

**What it includes.** Ephemeral debug containers in pods. Debug pods on nodes with host access, for engineers with elevated roles. Node logs from the central platform. Replacing suspect nodes instead of repairing them.

**Why it is needed.** Logging in to nodes to fix things makes them unique. Diagnose with debug containers, then replace the node.

**Example.** The retailer’s shared clusters reserved about 8 % of each node’s memory for the system and kubelet from year 2. Node failures from memory pressure stopped after that.

<a id="tbl-10-1"></a>



Table 10.1: Market examples of container runtimes and managed Kubernetes (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Container runtimes | <span data-product="containerd">containerd</span>, <span data-product="cri-o">CRI-O</span> | Scope, defaults and ecosystem |
| Managed Kubernetes | <span data-product="amazon-eks">Amazon EKS</span>, <span data-product="azure-kubernetes-service">Azure Kubernetes Service</span>, <span data-product="google-kubernetes-engine">Google Kubernetes Engine</span>, <span data-product="oracle-kubernetes-engine">OCI Kubernetes Engine</span> | Control plane limits, upgrade model and integrations |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> No room for the kubelet. Nodes are packed to 100 % of their memory with pods. Under load, the kubelet and runtime are starved, the node goes unready, and its pods move and overload the next node. Reserve system resources on every node.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how broken nodes are handled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Repair in place | Few, special nodes | Keeps the node; makes it unique |
> | Cordon, drain and replace | Most cloud nodes | Clean result; needs spare capacity |
> | Automatic repair by the platform | Managed node pools | No manual work; less control over timing |

<a id="sec-upgrades"></a>

## 10.5 Upgrades and Versions

Kubernetes changes quickly. This section describes versions, support windows and how to upgrade safely. <a href="#fig-10-5">Figure 10.5</a> sets the upgrade order within the version skew limits.



<a id="fig-10-5"></a>

![A cluster upgrade in order: control plane first, then add-ons and node pools, within version skew limits](../../assets/diagrams/rendered/ch10-versions.png)

*Figure 10.5: A cluster upgrade in order: control plane first, then add-ons and node pools, within version skew limits*



<a id="sec_10_5_1"></a>

### 10.5.1 Release Cadence and Support

**Definition.** The Kubernetes release cadence is the schedule of new minor versions, about three a year, each supported for about a year upstream.

**Purpose.** It sets how often clusters must be upgraded.

**What it includes.** Minor versions every few months. Patch releases for fixes. Upstream support windows. Longer support from some providers, sometimes at extra cost. End-of-support dates in the inventory.

**Why it is needed.** Skipping upgrades for a year means two or three upgrades in a hurry. A steady rhythm is cheaper.

<a id="sec_10_5_2"></a>

### 10.5.2 Version Skew

**Definition.** Version skew rules set how far apart the versions of control plane, kubelets and clients may be.

**Purpose.** They define the order and pace of upgrades.

**What it includes.** Control plane upgraded first. Kubelets up to a few minor versions behind the API server. One minor version at a time for the control plane. Client tools within one minor version.

**Why it is needed.** Upgrading nodes before the control plane, or skipping minor versions, breaks the supported path.

<a id="sec_10_5_3"></a>

### 10.5.3 Deprecated APIs

**Definition.** Deprecated APIs are API versions that Kubernetes announces for removal in a later release.

**Purpose.** Finding them before an upgrade avoids broken deployments.

**What it includes.** Deprecation notices in release notes. Scanners for manifests and live objects. Metrics of deprecated API calls. Updates of charts and operators. Checks in pipelines.

**Why it is needed.** Manifests using removed APIs fail to apply after the upgrade. Scan both Git and live clusters.

<a id="sec_10_5_4"></a>

### 10.5.4 Node Pool Replacement

**Definition.** Node pool replacement upgrades nodes by creating new nodes at the new version and draining the old ones.

**Purpose.** It upgrades nodes without changing them in place.

**What it includes.** Surge capacity for new nodes. Pod disruption budgets that limit evictions. Draining with timeouts. Workloads with several replicas. Rollback by keeping the old pool until verified.

**Why it is needed.** Workloads with one replica and no disruption budget go down during drains. Fix them before the upgrade.

<a id="sec_10_5_5"></a>

### 10.5.5 Upgrade Rehearsals

**Definition.** Upgrade rehearsals run the upgrade first on non-production clusters with the same add-ons and workloads.

**Purpose.** They find problems before production.

**What it includes.** Same versions of add-ons and charts. Automated checks after upgrade. A written runbook. Timing measured. <a href="ch13-extending-and-operating-clusters.md#sec-extending-clusters">Chapter 13</a> covers fleet upgrades.

**Why it is needed.** A rehearsal on an empty cluster proves little. Use clusters that run real workloads.

**Example.** In year 1 the retailer’s clusters were two minor versions behind. From year 2 they were upgraded three times a year without emergency, in the rings that <a href="ch13-extending-and-operating-clusters.md#sec-extending-clusters">Chapter 13</a> describes. Each upgrade finished within two months of a new version reaching the managed service.

> [!WARNING]
>
> ### Common Pitfall
>
> The upgrade cliff. A team postpones upgrades until the provider forces one. Three minor versions must be crossed in weeks, and two removed APIs break production charts. Upgrade every release or two, on a schedule.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how often clusters are upgraded.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | When forced by end of support | Very small teams | Least effort until the cliff; risky rushes |
> | Every second minor version | Most estates | Balanced; two hops each time |
> | Every minor version | Large platforms with automation | Small steps; frequent work |

<a id="sec-slow-api"></a>

## 10.6 Worked Example — Diagnosing a Slow API Server

**Context and constraints.** In month 19 the retailer’s primary production cluster became slow. GitOps syncs timed out, deployments took minutes to start and engineers’ commands lagged. Workloads kept running. The cluster ran on a managed service with limited control plane access.

**Approach.** The platform team followed the request path. It read API request latency by verb and resource from control plane metrics, then the audit log to find heavy clients. It checked etcd size and the provider’s throttling metrics.

<a id="tbl-10-2"></a>



Table 10.2: Control plane signals during the incident

| Signal                              | Normal        | During the incident  |
|:------------------------------------|:--------------|:---------------------|
| API latency, 99th percentile        | About 0.3 s   | About 4 s            |
| List requests per minute            | About 900     | About 14,000         |
| Requests rejected by fairness rules | Near zero     | About 2,000 a minute |
| Objects in the cluster              | About 210,000 | About 210,000        |



**Decisions.** The audit log showed that a cost-reporting tool installed two days earlier ran an agent on every node. Each copy listed all pods and config maps, page by page, in every namespace every 30 seconds. It used no watches. The team scaled the tool to zero, which brought latency back to normal within ten minutes. <a href="#fig-10-6">Figure 10.6</a> follows the diagnosis from symptoms to the heavy client and the fixes.



<a id="fig-10-6"></a>

![The diagnosis path: from symptoms to the heavy client, then the fixes](../../assets/diagrams/rendered/ch10-slowapi.png)

*Figure 10.6: The diagnosis path: from symptoms to the heavy client, then the fixes*



**Failure scenario.** The tool had passed review as a “read-only reporting tool”. Nobody had checked how it read. Because it shared the default priority level with GitOps agents and controllers, its requests starved them. A checkout fix waited 25 minutes for its deployment.

**Outcome.** The team gave reporting and inventory tools their own low-priority level in the fairness rules. The vendor’s watch-based mode was enabled. New controllers and tools now required a load test against a non-production cluster and a review of their API use. Events and old replica sets were cleaned, cutting objects to about 120,000.

> [!NOTE]
>
> ### Review Checklist — Kubernetes Internals
>
> - □ Control plane metrics, events and audit logs go to the central platform.
> - □ etcd runs with quorum across zones, or the control plane is managed.
> - □ Fairness rules give critical controllers priority over tools and reporting.
> - □ New controllers and tools are reviewed for how they read the API.
> - □ Large data stays out of config maps; events and old objects are cleaned.
> - □ Nodes reserve resources for the system, kubelet and runtime.
> - □ Broken nodes are cordoned, drained and replaced, not repaired by hand.
> - □ Clusters are upgraded on a schedule, after scanning for deprecated APIs and rehearsing.

*Developed as a case:* [A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/cluster-operations/index.html).

<a id="sec_10_7"></a>

## 10.7 Chapter Review

<a id="sec_10_7_1"></a>

### 10.7.1 Key Takeaways

- Kubernetes is controllers reading and writing desired state through one API server backed by etcd.
- Every client shares the API server, so heavy clients must be controlled with watches and fairness rules.
- The scheduler places pods; the kubelet and runtime run them and evict under pressure.
- Events and control plane metrics explain most failures if they are kept.
- Upgrades are a routine: control plane first, add-ons next, node pools replaced, within skew rules.

<a id="sec_10_7_2"></a>

### 10.7.2 Review Questions

1.  Which clients make the most API requests in your busiest cluster?
2.  How long are your cluster events kept, and where?
3.  How far behind the newest supported version are your clusters?
4.  Which workloads would go down during a node drain today?
5.  Who reviews how a new operator or tool uses the API?

<a id="sec_10_8"></a>

## 10.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture): Kubernetes in solution designs.
- *Cloud and Network Architecture Handbook*, Chapter 6 (Kubernetes Platform Architecture): cluster topology and tenancy decisions.
- <span data-source="kubernetes-documentation">Kubernetes documentation</span>: components, API and version skew policy.
- <span data-source="etcd-documentation">etcd documentation</span>: operation, tuning and recovery of etcd.

---

← [9. GitOps for Infrastructure](ch09-gitops-for-infrastructure.md) · [Contents](../../README.md) · [11. Workloads, Scheduling and Autoscaling](ch11-workloads-scheduling-and-autoscaling.md) →
