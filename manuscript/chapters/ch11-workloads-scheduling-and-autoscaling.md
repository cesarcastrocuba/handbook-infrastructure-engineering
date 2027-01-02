← [10. Kubernetes Internals](ch10-kubernetes-internals.md) · [Contents](../../README.md) · [12. Storage, Backup and Restore on Kubernetes](ch12-storage-backup-and-restore-on-kubernetes.md) →

<a id="sec-workloads-scheduling"></a>

# 11. Workloads, Scheduling and Autoscaling

Kubernetes runs workloads well when it knows what they need and how they should be spread. It scales them well when it has the right signals and room to grow. This chapter covers the workload resources teams use, requests and limits, and the rules that place pods across nodes and zones. It then covers pod autoscaling and node autoscaling. It closes with a peak-day autoscaling failure at the retailer.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Pods are evicted or throttled without obvious reason.
> - One busy workload slows every other workload on its nodes.
> - All replicas of a service land in the same zone.
> - Autoscaling reacts too late or not at all on busy days.
> - Clusters run at low utilization because nobody trusts the numbers.

> [!TIP]
>
> ### Key Takeaway
>
> Workload resources describe how pods are run and replaced. Requests tell the scheduler what pods need; limits cap what they may use. Affinity, taints and topology rules spread pods across nodes and zones. Pod autoscalers add replicas from signals; node autoscalers add capacity for them. Each layer needs correct inputs and spare room to work on busy days.

<a id="sec-workload-resources"></a>

## 11.1 Workload Resources

Kubernetes offers several ways to run pods. This section describes the main workload resources and when each fits. <a href="#fig-11-1">Figure 11.1</a> groups the workload resources by behaviour.



<a id="fig-11-1"></a>

![Workload resources by behaviour: long-running, stateful, per-node and run-to-completion](../../assets/diagrams/rendered/ch11-workloads.png)

*Figure 11.1: Workload resources by behaviour: long-running, stateful, per-node and run-to-completion*



<a id="sec_11_1_1"></a>

### 11.1.1 Deployments

**Definition.** A deployment is a workload resource that keeps a set of identical, stateless pods running and replaces them through rolling updates.

**Purpose.** It runs most web services and workers.

**What it includes.** Replica counts. Pod templates. Rolling update settings for surge and unavailability. Revision history for rollback. Readiness checks that gate traffic.

**Why it is needed.** A deployment without readiness probes sends traffic to pods that are not ready. Probes are part of the workload definition.

<a id="sec_11_1_2"></a>

### 11.1.2 StatefulSets

**Definition.** A StatefulSet is a workload resource for pods that need stable names, ordered start-up and their own persistent volumes.

**Purpose.** It runs databases, queues and clustered software on Kubernetes.

**What it includes.** Stable network identities. One volume per replica. Ordered or parallel start and update. Headless services. Careful scaling and deletion.

**Why it is needed.** Deleting a StatefulSet does not delete its volumes. That protects data, and also leaves storage behind if nobody cleans up.

<a id="sec_11_1_3"></a>

### 11.1.3 DaemonSets

**Definition.** A DaemonSet is a workload resource that runs one pod on each selected node.

**Purpose.** It deploys node-level agents for logging, monitoring, networking and security.

**What it includes.** Node selectors and tolerations. Rolling updates across nodes. Resource requests counted on every node. Priority so they are not evicted first.

**Why it is needed.** DaemonSet requests are paid on every node. A greedy agent reduces capacity across the whole cluster.

<a id="sec_11_1_4"></a>

### 11.1.4 Jobs and CronJobs

**Definition.** Jobs run pods until they complete; CronJobs create jobs on a schedule.

**Purpose.** They run batch, maintenance and scheduled work.

**What it includes.** Completion counts and parallelism. Retry limits and back-off. Deadlines. Concurrency rules for scheduled jobs. Clean-up of finished jobs.

**Why it is needed.** Jobs without resource requests can land on nodes running critical services and crowd them out.

<a id="sec_11_1_5"></a>

### 11.1.5 Probes and Lifecycle

**Definition.** Probes are checks the kubelet runs to decide whether a container is started, ready or alive; lifecycle hooks run at start and stop.

**Purpose.** They let Kubernetes route traffic only to healthy pods and restart broken ones.

**What it includes.** Start-up probes for slow starts. Readiness probes for traffic. Liveness probes for restarts. Graceful termination periods. Pre-stop hooks to drain connections.

**Why it is needed.** Liveness probes that check dependencies restart healthy pods when a database is slow. Keep liveness checks local to the process.

**Example.** The retailer’s shared clusters ran about 180 services from nine of the 14 delivery teams in year 2. About 90 % ran as deployments; the rest were jobs, a few StatefulSets and platform DaemonSets.

> [!WARNING]
>
> ### Common Pitfall
>
> Liveness that checks the database. A liveness probe calls an endpoint that queries the database. The database slows for a minute, and Kubernetes restarts every pod of the service at once. Keep liveness local; use readiness for dependencies.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where stateful software runs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Managed services outside the cluster | Most databases and queues | Least work; provider dependence |
> | StatefulSets with operators | Software without a good managed option, or portability needs | Control and portability; operational skill needed |
> | Virtual machines | Licensed software unfit for containers | Familiar; separate tooling |

<a id="sec-requests-limits"></a>

## 11.2 Requests, Limits and Quality of Service

Requests and limits are the most important numbers in a pod specification. This section describes them and their effects. <a href="#fig-11-2">Figure 11.2</a> shows how requests and limits set the quality-of-service class.



<a id="fig-11-2"></a>

![Requests decide placement, limits cap use; together they set the quality-of-service class](../../assets/diagrams/rendered/ch11-qos.png)

*Figure 11.2: Requests decide placement, limits cap use; together they set the quality-of-service class*



<a id="sec_11_2_1"></a>

### 11.2.1 Resource Requests

**Definition.** A resource request is the amount of CPU and memory the scheduler reserves for a container on a node.

**Purpose.** It decides where pods fit and protects their share under contention.

**What it includes.** CPU in millicores. Memory in bytes. Requests per container. Sum of requests per node. Defaults set by namespace rules.

**Why it is needed.** Requests set too low pack pods until nodes are overloaded. Requests set too high waste capacity. Measure real use and adjust.

<a id="sec_11_2_2"></a>

### 11.2.2 Resource Limits

**Definition.** A resource limit is the maximum CPU or memory a container may use.

**Purpose.** It stops one container from consuming a whole node.

**What it includes.** CPU limits enforced by throttling. Memory limits enforced by killing the container. Limits per container. Namespace rules for defaults and maximums.

**Why it is needed.** CPU limits throttle bursts even when the node is idle, which raises latency. Many teams set memory limits and leave CPU unlimited for latency-sensitive services.

<a id="sec_11_2_3"></a>

### 11.2.3 Quality-of-Service Classes

**Definition.** Quality-of-service classes group pods by their requests and limits, deciding which are evicted first under pressure.

**Purpose.** They protect important pods when nodes run short.

**What it includes.** Guaranteed: requests equal limits. Burstable: requests below limits. Best effort: neither set. Eviction order from best effort to guaranteed. Priority classes that also affect eviction.

**Why it is needed.** Best-effort pods are evicted first. Critical services without requests may be the first to go.

<a id="sec_11_2_4"></a>

### 11.2.4 Namespace Quotas and Defaults

**Definition.** Namespace quotas cap the total resources a namespace may request; limit ranges set defaults and bounds for pods.

**Purpose.** They share a cluster fairly among teams.

**What it includes.** Quotas for CPU, memory, storage and object counts. Default requests for pods that set none. Maximums per container. Reports of use against quota.

**Why it is needed.** Without defaults, pods without requests become best effort and disturb others. Defaults per namespace prevent it.

<a id="sec_11_2_5"></a>

### 11.2.5 Right-Sizing Workloads

**Definition.** Right-sizing sets requests and limits from measured use rather than guesses.

**Purpose.** It raises utilization while keeping services healthy.

**What it includes.** Measured CPU and memory over weeks, including peaks. Recommendations from autoscaler tools in advice mode. Reviews with teams. Changes rolled out gradually.

**Why it is needed.** Requests copied from examples are usually wrong by a factor of several. Measured requests often free a third of a cluster.

**Example.** The retailer set default requests and limits in every namespace after a reporting job without requests evicted order pods in month 15. The *Cloud and Network Architecture Handbook*, <a href="ch06-modules-environments-and-repositories.md#sec-modules-environments">Chapter 6</a> (Kubernetes Platform Architecture), describes that incident.

> [!WARNING]
>
> ### Common Pitfall
>
> Requests from the template. Every service requests one CPU and two gigabytes because the template did. The cluster appears full at 20 % real use. Measure, then right-size requests team by team.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how CPU limits are set.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | No CPU limits, requests only | Latency-sensitive services on well-sized nodes | No throttling; relies on requests for fairness |
> | CPU limits above requests | Mixed workloads on shared nodes | Caps noisy neighbours; some throttling |
> | CPU limits equal to requests | Critical, predictable workloads | Guaranteed class; less burst capacity |

<a id="sec-placement"></a>

## 11.3 Affinity, Taints and Topology

Placement rules decide where pods may and should run. This section describes them. <a href="#fig-11-3">Figure 11.3</a> spreads replicas across zones and nodes and keeps special nodes apart.



<a id="fig-11-3"></a>

![Spreading replicas across zones and nodes, and keeping special nodes for special workloads](../../assets/diagrams/rendered/ch11-spread.png)

*Figure 11.3: Spreading replicas across zones and nodes, and keeping special nodes for special workloads*



<a id="sec_11_3_1"></a>

### 11.3.1 Node Selectors and Affinity

**Definition.** Node affinity is a set of rules that require or prefer nodes with given labels for a pod.

**Purpose.** It places pods on nodes with the right hardware, zone or purpose.

**What it includes.** Required and preferred rules. Labels for zone, instance type and accelerator. Operators such as in and not in. Combination with taints.

**Why it is needed.** Required rules that match no node leave pods pending. Prefer soft rules unless the requirement is real.

<a id="sec_11_3_2"></a>

### 11.3.2 Pod Affinity and Anti-Affinity

**Definition.** Pod affinity places pods near other pods; anti-affinity keeps them apart.

**Purpose.** It co-locates chatty components or separates replicas.

**What it includes.** Rules by labels of other pods. Topology keys such as node or zone. Required and preferred forms. Cost of evaluation in large clusters.

**Why it is needed.** Required anti-affinity across nodes stops scaling when nodes run out. Topology spread constraints are often simpler.

<a id="sec_11_3_3"></a>

### 11.3.3 Taints and Tolerations

**Definition.** Taints mark nodes so that only pods with matching tolerations may run on them.

**Purpose.** They reserve special nodes for special workloads.

**What it includes.** Taints for GPU, high-memory or dedicated nodes. Tolerations on allowed pods. Effects: no schedule, prefer no schedule, no execute. Use with affinity so pods also go to those nodes.

**Why it is needed.** A toleration lets a pod onto a node but does not send it there. Pair tolerations with affinity.

<a id="sec_11_3_4"></a>

### 11.3.4 Topology Spread Constraints

**Definition.** Topology spread constraints limit how unevenly pods of a workload may be spread across zones or nodes.

**Purpose.** They keep replicas available when a zone fails.

**What it includes.** Maximum skew between domains. Topology keys for zone and node. Behaviour when constraints cannot be met. Cluster-wide defaults.

**Why it is needed.** Replicas that all land in one zone fail together. The *Cloud and Network Architecture Handbook*, <a href="ch15-linux-and-container-networking.md#sec-linux-container-networking">Chapter 15</a> (Availability and Multi-Zone Design), explains why spread matters.

<a id="sec_11_3_5"></a>

### 11.3.5 Priority and Preemption

**Definition.** Pod priority ranks pods; preemption lets the scheduler evict lower-priority pods to place higher-priority ones.

**Purpose.** It keeps critical workloads running when the cluster is full.

**What it includes.** Priority classes for platform, critical, normal and batch work. Preemption policies. Effects on eviction under node pressure. Limits on who may use high priorities.

**Why it is needed.** If every team marks its pods critical, priority means nothing. Control who may use each class.

**Example.** From year 2, the retailer’s shared clusters applied a default zone spread to every deployment with more than two replicas. GPU node pools carried taints so that only AI workloads used them.

> [!WARNING]
>
> ### Common Pitfall
>
> All in one zone. A service with six replicas lands entirely in one zone after a node pool scale-up. A zone outage takes the service down despite its replicas. Use topology spread constraints, with a cluster default.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how replicas are spread across zones.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | No rule | Development clusters | Simple; replicas may cluster |
> | Preferred spread | Most services | Spreads when possible; may skew under pressure |
> | Required spread | Critical services | Guaranteed spread; pods may stay pending |

<a id="sec-pod-autoscaling"></a>

## 11.4 Pod Autoscaling

Pod autoscalers change the number or size of pods as load changes. This section describes them and their inputs. <a href="#fig-11-4">Figure 11.4</a> shows signals driving pod autoscalers within limits.



<a id="fig-11-4"></a>

![Pod autoscaling: signals feed autoscalers, which change replicas within limits](../../assets/diagrams/rendered/ch11-hpa.png)

*Figure 11.4: Pod autoscaling: signals feed autoscalers, which change replicas within limits*



<a id="sec_11_4_1"></a>

### 11.4.1 Horizontal Pod Autoscaling

**Definition.** <span data-term="horizontal-pod-autoscaling">Horizontal pod autoscaling</span> changes the number of replicas of a workload based on observed metrics.

**Purpose.** It matches capacity to load automatically.

**What it includes.** Target values for metrics. Minimum and maximum replicas. Scale-up and scale-down behaviour. Stabilization windows. Multiple metrics with the highest recommendation winning.

**Why it is needed.** An autoscaler with a low maximum stops scaling exactly when load is highest. Set maximums from the peak plan, not from habit.

<a id="sec_11_4_2"></a>

### 11.4.2 Metrics for Scaling

**Definition.** Metrics for scaling are the signals that best predict a workload’s need for capacity.

**Purpose.** The right signal scales before users notice slowness.

**What it includes.** CPU for CPU-bound services. Requests per second for web services. Queue depth or lag for workers. Custom metrics through adapters. Scheduled targets for known events.

**Why it is needed.** CPU rises after latency for many services. Request rate or queue depth often scales earlier.

<a id="sec_11_4_3"></a>

### 11.4.3 Event-Driven Scaling

**Definition.** Event-driven scaling adjusts replicas from external event sources, including scaling to zero.

**Purpose.** It suits workers that process queues and streams.

**What it includes.** Scalers for queues, streams and databases. Scaling to zero when idle. Activation thresholds. Credentials for reading sources.

**Why it is needed.** Scaling to zero saves cost but adds start-up delay for the first event. Keep a minimum where latency matters.

<a id="sec_11_4_4"></a>

### 11.4.4 Vertical Pod Autoscaling

**Definition.** Vertical pod autoscaling recommends or sets requests and limits from observed use.

**Purpose.** It right-sizes pods without manual analysis.

**What it includes.** Recommendation mode for advice. Automatic mode that restarts pods with new values. Conflicts with horizontal scaling on the same metric. Bounds on recommendations.

**Why it is needed.** Automatic vertical scaling restarts pods. Use it in recommendation mode for services and automatically only for tolerant workloads.

<a id="sec_11_4_5"></a>

### 11.4.5 Scaling Ahead of Known Events

**Definition.** Scheduled scaling raises minimum replicas before predictable peaks.

**Purpose.** It removes the delay of reactive scaling when load jumps.

**What it includes.** Calendars of campaigns and seasonal peaks. Raised minimums hours before. Return to normal after. Coordination with node capacity. Tests at the planned level.

**Why it is needed.** Reactive scaling needs minutes; a sale starts in seconds. Raise capacity before known peaks.

**Example.** The retailer’s order platform scaled its web pods on requests per second and its workers on queue depth from year 2. The *Cloud and Network Architecture Handbook*, <a href="ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">Chapter 17</a> (Performance, Capacity and Observability), describes the design.

> [!WARNING]
>
> ### Common Pitfall
>
> The metric that disappears. An autoscaler depends on a custom metric from one adapter pod. The adapter fails, the autoscaler has no data and freezes replicas at their current count during a peak. Run adapters with several replicas and add a fallback metric.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what signal drives a service’s scaling.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | CPU utilization | CPU-bound services | Built in; often late for web traffic |
> | Requests per second or latency | Web services | Scales earlier; needs metrics adapters |
> | Queue depth or lag | Workers | Matches backlog directly; needs scaler for the source |

*Developed as a case:* [A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/cluster-operations/index.html).

<a id="sec-node-autoscaling"></a>

## 11.5 Node Autoscaling

Pods need nodes. This section describes how clusters add and remove nodes. <a href="#fig-11-5">Figure 11.5</a> shows pending pods adding nodes and idle nodes drained and removed.



<a id="fig-11-5"></a>

![Node autoscaling: pending pods trigger new nodes; idle nodes are drained and removed](../../assets/diagrams/rendered/ch11-nodes.png)

*Figure 11.5: Node autoscaling: pending pods trigger new nodes; idle nodes are drained and removed*



<a id="sec_11_5_1"></a>

### 11.5.1 Node Autoscalers

**Definition.** A node autoscaler adds nodes when pods cannot be scheduled and removes nodes that are underused.

**Purpose.** It matches cluster capacity to the pods that need it.

**What it includes.** Triggers from pending pods. Node pools or flexible instance selection. Scale-down of underused nodes after draining. Limits on pool sizes. Respect for disruption budgets.

**Why it is needed.** Node autoscaling takes minutes: provisioning, boot, join and image pulls. Pod autoscaling that depends on new nodes inherits that delay.

<a id="sec_11_5_2"></a>

### 11.5.2 Flexible Node Provisioning

**Definition.** Flexible node provisioning chooses instance types for each scale-up from the pending pods’ needs.

**Purpose.** It improves fit and availability of capacity.

**What it includes.** Lists of allowed instance families. Mixed on-demand and spot capacity. Consolidation that replaces nodes with cheaper fits. Interruption handling for spot nodes.

**Why it is needed.** Consolidation moves pods to save cost. For latency-sensitive services, limit how often it may disrupt them.

<a id="sec_11_5_3"></a>

### 11.5.3 Headroom and Over-Provisioning

**Definition.** Headroom is spare node capacity kept ready so that new pods start without waiting for nodes.

**Purpose.** It removes node provisioning delay from scale-ups.

**What it includes.** Placeholder pods with low priority that hold capacity. Preempted when real pods need room. Sized for expected bursts. Larger before known peaks.

**Why it is needed.** Without headroom, every burst waits minutes for nodes. A little reserved capacity costs less than slow checkouts.

<a id="sec_11_5_4"></a>

### 11.5.4 Quotas and Capacity Limits

**Definition.** Quotas and capacity limits are the provider caps and stock shortages that can stop node autoscaling.

**Purpose.** They must be planned before peaks.

**What it includes.** Instance and accelerator quotas per region. Address space in node subnets. Spot capacity variability. Requests to raise quotas weeks ahead. Alerts when near limits.

**Why it is needed.** An autoscaler cannot create nodes the provider will not give. Quota checks belong in the peak plan.

<a id="sec_11_5_5"></a>

### 11.5.5 Scale-Down Safety

**Definition.** Scale-down safety is the set of rules that stop the autoscaler from removing nodes in ways that hurt services.

**Purpose.** It keeps scale-down from causing outages.

**What it includes.** Pod disruption budgets. Annotations that protect pods from eviction. Delays before scale-down. Limits on nodes removed at once. Quiet periods during peaks.

**Why it is needed.** Aggressive scale-down after a peak can evict pods while load is still high. Add delays and protect critical pods.

**Example.** The retailer’s shared clusters added nodes in about seven minutes from the scaling decision. Placeholder pods held about 10 % headroom in production, raised to 25 % for December.

<a id="tbl-11-1"></a>



Table 11.1: Market examples of node and pod autoscalers (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Node autoscalers | <span data-product="kubernetes-cluster-autoscaler">Cluster Autoscaler</span>, <span data-product="karpenter">Karpenter</span> | Pool model, instance selection and consolidation |
| Event-driven pod scaling | <span data-product="keda">KEDA</span> | Event sources supported and scaling to zero |
| Vertical pod sizing | <span data-product="kubernetes-vertical-pod-autoscaler">Vertical Pod Autoscaler</span> | Modes and integration with horizontal scaling |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Scaling into a quota. A cluster’s autoscaler requests nodes on a peak morning, and the provider refuses because the regional quota is reached. Pods stay pending for an hour. Check and raise quotas before every planned peak.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much node headroom to keep.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | None | Development and batch clusters | Cheapest; bursts wait for nodes |
> | A small fixed share | Most production clusters | Fast bursts; modest cost |
> | Raised before known peaks | Retail and seasonal services | Fast at peaks; needs a calendar |

*Developed as a case:* [A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/cluster-operations/index.html).

<a id="sec-peak-autoscaling"></a>

## 11.6 Worked Example — Peak Day Autoscaling That Did Not Scale

**Context and constraints.** On the first Saturday of December in year 2, the retailer ran a one-day sale. The order platform’s web pods scaled on requests per second through a custom metrics adapter. The cluster kept 25 % node headroom for December. Load was expected to reach about three times a normal Saturday.

**Approach.** The platform and order platform teams had raised minimum replicas the evening before and checked quotas. They had load-tested the scaling path a week earlier, with the metrics adapter running normally.

<a id="tbl-11-2"></a>



Table 11.2: Timeline of the sale morning

| Time | Event | Web pods |
|:---|:---|:---|
| 08:00 | Sale opens, load rising | 24 (raised minimum) |
| 08:40 | Node with the single adapter replica replaced by consolidation | 24, frozen |
| 08:40–09:15 | Autoscaler reports missing metric; latency rises to 2.1 s | 24 |
| 09:15 | Engineer switches autoscaler to CPU metric | 24 to 52 in 6 minutes |
| 09:30 | Latency back below 800 ms | 52 |



**Decisions.** The incident review traced the freeze to two settings. The metrics adapter ran with one replica and no disruption budget. The autoscaler had only the custom metric, so when it failed the autoscaler kept the current count. <a href="#fig-11-6">Figure 11.6</a> follows the scaling path on the sale morning and the single point that froze it.



<a id="fig-11-6"></a>

![The scaling path on the sale morning. Dashed: the single point that froze scaling](../../assets/diagrams/rendered/ch11-peak.png)

*Figure 11.6: The scaling path on the sale morning. Dashed: the single point that froze scaling*



**Failure scenario.** For 35 minutes during the busiest morning of the month, web pods stayed at 24. Checkout latency reached 2.1 seconds at the 95th percentile, and about 3 % of checkouts were abandoned at the payment step. Headroom was available the whole time; nothing asked for it.

**Outcome.** The adapter moved to three replicas with a disruption budget and a higher priority class. Every autoscaler gained CPU as a second metric. Consolidation was paused for the order platform from mid-November to early January. On Black Friday of year 3, checkout ran at 620 ms at the 95th percentile. The *Cloud and Network Architecture Handbook*, <a href="ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">Chapter 17</a> (Performance, Capacity and Observability), records the result. The next day a regional outage moved checkout to the second region, as the *Enterprise Cloud Strategy Handbook*, <a href="ch19-diagnosing-infrastructure.md#sec-diagnosing-infrastructure">Chapter 19</a> (Infrastructure Resilience Strategy), describes.

> [!NOTE]
>
> ### Review Checklist — Workloads, Scheduling and Autoscaling
>
> - □ Workloads use the resource that fits: deployments, StatefulSets, DaemonSets or jobs.
> - □ Readiness and liveness probes are set, and liveness checks stay local.
> - □ Every namespace has default requests and limits, and quotas for shared clusters.
> - □ Requests are set from measured use and reviewed.
> - □ Replicas spread across zones by default; special nodes are tainted.
> - □ Autoscalers have realistic maximums and a fallback metric.
> - □ Metrics adapters run with several replicas and disruption budgets.
> - □ Node headroom and quotas are planned before known peaks.

*Developed as a case:* [A slow API server, an autoscaler that froze on sale day, and 228 clusters upgraded in ten weeks](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/cluster-operations/index.html).

<a id="sec_11_7"></a>

## 11.7 Chapter Review

<a id="sec_11_7_1"></a>

### 11.7.1 Key Takeaways

- Workload resources describe how pods are run, updated and replaced.
- Requests drive placement and limits cap use; together they decide who is evicted first.
- Affinity, taints and spread constraints put pods where they should be and keep replicas apart.
- Pod autoscalers need early signals, realistic limits and reliable metrics paths.
- Node autoscalers need headroom, quotas and safe scale-down to keep up on busy days.

<a id="sec_11_7_2"></a>

### 11.7.2 Review Questions

1.  Which pods in your clusters have no requests?
2.  Where would all replicas of your most critical service be after a zone failure?
3.  What happens to your autoscalers if their metrics source fails?
4.  How many minutes does a new node take to run its first pod?
5.  When did you last check quotas before a peak?

<a id="sec_11_8"></a>

## 11.8 Further Reading

- *Cloud and Network Architecture Handbook*, Chapter 17 (Performance, Capacity and Observability): capacity design and the order platform’s load model.
- *Software Architecture Handbook*, [Chapter 19](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch19-performance-concurrency.md#sec-performance-concurrency) (Performance and Concurrency by Design): designing software for load.
- <span data-source="kubernetes-documentation">Kubernetes documentation</span>: workload resources, scheduling and autoscaling.

---

← [10. Kubernetes Internals](ch10-kubernetes-internals.md) · [Contents](../../README.md) · [12. Storage, Backup and Restore on Kubernetes](ch12-storage-backup-and-restore-on-kubernetes.md) →
