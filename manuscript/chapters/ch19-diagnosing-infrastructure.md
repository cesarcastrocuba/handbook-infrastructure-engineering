← [18. Network Monitoring and Troubleshooting](ch18-network-monitoring-and-troubleshooting.md) · [Contents](../../README.md) · [20. AI-Assisted Infrastructure Engineering](ch20-ai-assisted-infrastructure-engineering.md) →

<a id="sec-diagnosing-infrastructure"></a>

# 19. Diagnosing Infrastructure

<a href="ch18-network-monitoring-and-troubleshooting.md#sec-network-troubleshooting">Chapter 18</a> dealt with networks. This chapter deals with the rest of the infrastructure: hosts, nodes, clusters and the cloud services under them. The same discipline applies, with other signals. This chapter describes a diagnostic method for infrastructure and the metrics, logs and traces it needs. It then covers telemetry collectors managed as code, monitoring tools and AI-assisted diagnosis. It closes with a node pool that kept restarting.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Incidents end with “restarted it, it works now” and no cause.
> - Node and host metrics exist but nobody knows which to look at first.
> - Each cluster ships telemetry differently.
> - Engineers jump between five tools to answer one question.
> - Teams want AI assistants for diagnosis but do not trust their answers.

> [!TIP]
>
> ### Key Takeaway
>
> Infrastructure is diagnosed by checking resources and components systematically, then correlating signals with changes. Metrics show utilization, saturation and errors; logs and events show what happened; traces show where time went. Collectors managed as code ship the same telemetry from every system. AI assistants can speed diagnosis when they read real telemetry and when people verify their conclusions.

<a id="sec-diagnostic-method"></a>

## 19.1 A Diagnostic Method

A method keeps diagnosis systematic under pressure. This section adapts <a href="ch18-network-monitoring-and-troubleshooting.md#sec-network-troubleshooting">Chapter 18</a>’s method to hosts, nodes and clusters. <a href="#fig-19-1">Figure 19.1</a> sets out the diagnosis steps from what changed to verification.



<a id="fig-19-1"></a>

![Infrastructure diagnosis: what changed, resource checks, component checks, correlate, verify](../../assets/diagrams/rendered/ch19-diag.png)

*Figure 19.1: Infrastructure diagnosis: what changed, resource checks, component checks, correlate, verify*



<a id="sec_19_1_1"></a>

### 19.1.1 Start with Change

**Definition.** Starting with change means listing what changed in and around the failing system before the symptom began.

**Purpose.** Most infrastructure incidents follow a change.

**What it includes.** Deployments and image rollouts. Configuration and policy changes. Add-on upgrades. Provider maintenance. Certificate rotations. A timeline from pipelines and audit logs.

**Why it is needed.** Without a change timeline, engineers search everywhere. With one, they often find the cause in minutes.

<a id="sec_19_1_2"></a>

### 19.1.2 The USE Method

**Definition.** The USE method checks each resource for utilization, saturation and errors, as described by <span data-source="gregg-use-method">Brendan Gregg</span>.

**Purpose.** It finds resource bottlenecks quickly and completely.

**What it includes.** CPU, memory, disk, network and file descriptors. Utilization: how busy. Saturation: how much work waits. Errors: failures reported. A checklist per host type.

**Why it is needed.** High utilization alone may be fine. Saturation and errors show real trouble.

<a id="sec_19_1_3"></a>

### 19.1.3 Service Signals

**Definition.** Service signals are the latency, traffic, errors and saturation of a service, the four golden signals in <span data-source="beyer-2016-site-reliability-engineering">Site Reliability Engineering</span>.

**Purpose.** They show whether infrastructure problems reach users.

**What it includes.** Request latency by percentile. Request rate. Error rate. Saturation of the service’s key resource. Comparison with service level objectives.

**Why it is needed.** Infrastructure alarms that do not affect service signals can wait. Those that do cannot.

<a id="sec_19_1_4"></a>

### 19.1.4 Component Checks

**Definition.** Component checks examine each infrastructure component on the path: kernel, runtime, kubelet, agents, network plugin and cloud services.

**Purpose.** They locate faults inside a node or cluster.

**What it includes.** Component health endpoints. Kernel logs. Runtime and kubelet logs. Agent versions and resource use. Cloud service health. <a href="ch10-kubernetes-internals.md#sec-k8s-internals">Chapter 10</a> describes the cluster components.

**Why it is needed.** Agents installed on every node, such as security and monitoring tools, cause more node faults than many expect. Include them in checks.

<a id="sec_19_1_5"></a>

### 19.1.5 Correlation and Verification

**Definition.** Correlation links symptoms to changes and signals across systems; verification proves the cause.

**Purpose.** It separates causes from coincidences.

**What it includes.** Timelines that combine events, metrics and changes. Comparison of affected and unaffected nodes. Reproduction in a test environment. Rollback as a test. Evidence in the incident record.

**Why it is needed.** Two things that happen together are not always cause and effect. Verify by reversing or reproducing.

**Example.** From year 2 the retailer’s incident template began with a change timeline generated from pipelines, cluster audit logs and the provider’s maintenance feed.

> [!WARNING]
>
> ### Common Pitfall
>
> The cause that was a coincidence. Nodes fail just after a monitoring dashboard is changed, and the team blames the dashboard. The real cause, a node image rolled out the same hour, keeps failing nodes. Verify causes by comparison or reversal.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how changes are tracked for diagnosis.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Ask around in the incident | Small teams | No tooling; slow and incomplete |
> | Change logs from pipelines | Most teams | Reliable for code changes; misses others |
> | Generated timelines from pipelines, audit logs and providers | Large estates | Complete; integration work |

<a id="sec-signals"></a>

## 19.2 Metrics, Logs and Traces for Infrastructure

Each kind of signal answers different questions. This section describes what infrastructure teams collect. <a href="#fig-19-2">Figure 19.2</a> pairs each telemetry signal with its question.



<a id="fig-19-2"></a>

![Telemetry signals for infrastructure and the question each answers](../../assets/diagrams/rendered/ch19-signals.png)

*Figure 19.2: Telemetry signals for infrastructure and the question each answers*



<a id="sec_19_2_1"></a>

### 19.2.1 Infrastructure Metrics

**Definition.** Infrastructure metrics are numeric measurements of hosts, nodes, clusters and cloud services over time.

**Purpose.** They show trends, saturation and anomalies.

**What it includes.** Node CPU, memory, disk and network. Pressure metrics from the kernel. Kubelet and runtime metrics. Control plane metrics. Cloud service metrics. Cardinality limits.

**Why it is needed.** Metrics with unbounded labels, such as pod names, multiply storage cost. Choose labels deliberately.

<a id="sec_19_2_2"></a>

### 19.2.2 Logs and Events

**Definition.** Infrastructure logs and events are records from kernels, system services, agents, clusters and cloud audit trails.

**Purpose.** They explain what happened and when.

**What it includes.** Kernel and system journals. Container runtime and kubelet logs. Kubernetes events. Cloud audit logs. Structured formats with common fields. Retention by purpose.

**Why it is needed.** Logs without timestamps in one time zone and format are hard to correlate. Normalize at collection.

<a id="sec_19_2_3"></a>

### 19.2.3 Traces for Infrastructure

**Definition.** Traces for infrastructure follow requests through gateways, meshes, proxies and services, showing time spent in each.

**Purpose.** They show whether time goes into infrastructure or application code.

**What it includes.** Spans from gateways and meshes. Context propagation. Database and cache spans. Sampling. Links from traces to node metrics.

**Why it is needed.** Without spans from gateways and meshes, infrastructure delays look like application delays.

<a id="sec_19_2_4"></a>

### 19.2.4 Continuous Profiling

**Definition.** Continuous profiling samples where processes spend CPU and memory over time.

**Purpose.** It shows which code or component uses resources.

**What it includes.** Low-overhead sampling, often with eBPF. Profiles per process and container. Comparison over time and versions. Links to metrics.

**Why it is needed.** Profiles explain high CPU that metrics only show. Use them for agents and system components too.

<a id="sec_19_2_5"></a>

### 19.2.5 Common Context

**Definition.** Common context is the shared set of attributes, such as cluster, node, namespace and service, attached to every signal.

**Purpose.** It lets engineers move from a metric to the related logs and traces.

**What it includes.** Standard attribute names. Resource detection by collectors. Same names in metrics, logs and traces. Semantic conventions from the <span data-source="opentelemetry-specification">OpenTelemetry</span> project.

**Why it is needed.** Signals that name the same node differently cannot be joined. Agree on attribute names.

**Example.** The retailer’s platform kept node and cluster metrics for 13 months and detailed logs for 30 days from year 2. Checkout traces were sampled at 10 %, with all errors kept.

> [!WARNING]
>
> ### Common Pitfall
>
> The label explosion. A team adds a request identifier as a metric label. Metric series multiply by millions, the metrics store slows and the bill triples. Keep identifiers in logs and traces, not metric labels.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how long infrastructure telemetry is kept.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Days | Small estates | Cheap; no trends or comparisons |
> | Weeks for detail, a year for aggregates | Most estates | Comparisons and capacity history; moderate cost |
> | Long retention of everything | Regulated estates | Full evidence; high cost |

<a id="sec-collectors"></a>

## 19.3 OpenTelemetry Collectors as Code

Telemetry should be collected the same way everywhere. This section describes collectors managed as code. <a href="#fig-19-3">Figure 19.3</a> shows one configuration source, agents on nodes and gateways per region.



<a id="fig-19-3"></a>

![Collectors as code: one configuration source, agents on nodes, gateways per region](../../assets/diagrams/rendered/ch19-otel.png)

*Figure 19.3: Collectors as code: one configuration source, agents on nodes, gateways per region*



<a id="sec_19_3_1"></a>

### 19.3.1 The OpenTelemetry Collector

**Definition.** The OpenTelemetry Collector is a vendor-neutral service that receives, processes and exports metrics, logs and traces, following the <span data-source="opentelemetry-specification">OpenTelemetry</span> specification.

**Purpose.** It decouples where telemetry comes from and where it goes.

**What it includes.** Receivers for many formats. Processors for filtering, batching and enrichment. Exporters to backends. Pipelines per signal. Extensions for health and authentication.

**Why it is needed.** A collector lets teams change backends without changing every source. That avoids lock-in to one tool.

<a id="sec_19_3_2"></a>

### 19.3.2 Agents and Gateways

**Definition.** Collector agents run on each node; collector gateways run centrally and aggregate, process and route telemetry.

**Purpose.** Together they scale collection and keep processing central.

**What it includes.** DaemonSets or system services for agents. Gateway deployments per region. Load balancing between them. Buffers for backend outages. Resource limits.

**Why it is needed.** Heavy processing on every node takes capacity from workloads. Keep agents light and process in gateways.

<a id="sec_19_3_3"></a>

### 19.3.3 Configuration as Code

**Definition.** Collector configuration as code keeps collector pipelines in version control, delivered through GitOps or images.

**Purpose.** It makes telemetry consistent and reviewable across clusters and hosts.

**What it includes.** Base configuration for every node. Overlays per environment. Validation in pipelines. Rollout through rings. Version pinning.

**Why it is needed.** A collector configuration edited on one cluster makes that cluster’s data different from all others.

<a id="sec_19_3_4"></a>

### 19.3.4 Processing and Cost Control

**Definition.** Telemetry processing filters, samples and enriches data before it is stored.

**Purpose.** It controls cost and improves usefulness.

**What it includes.** Dropping noisy logs. Sampling traces with errors kept. Adding resource attributes. Removing sensitive fields. Routing by value.

**Why it is needed.** Storing everything is costly and slow to query. Decide at the collector what is worth keeping.

<a id="sec_19_3_5"></a>

### 19.3.5 Collector Health

**Definition.** Collector health monitoring checks that collectors run, keep up and deliver data.

**Purpose.** Lost telemetry is found before an incident needs it.

**What it includes.** Collector metrics on accepted, refused and dropped data. Queue sizes. Exporter errors. Alerts on silence from a node or cluster.

**Why it is needed.** When collectors fail, dashboards go quiet, which looks like calm. Alert on missing data.

**Example.** The retailer ran one collector standard on every cluster from year 2. The *Cloud and Network Architecture Handbook*, <a href="ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">Chapter 17</a> (Performance, Capacity and Observability), records it. The collector configuration lived in the fleet repository.

<a id="tbl-19-1"></a>



Table 19.1: Market examples of telemetry collectors (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Telemetry collectors | <span data-product="opentelemetry-collector">OpenTelemetry Collector</span>, <span data-product="fluent-bit">Fluent Bit</span>, <span data-product="vector">Vector</span> | Signals, processing and footprint |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Silence mistaken for calm. A collector configuration change fails on one cluster, and its telemetry stops. Dashboards look quiet, and a real fault goes unseen for hours. Alert on missing telemetry from every source.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how telemetry is collected.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Each tool’s own agent | Small estates with one tool | Simple; several agents and lock-in |
> | One collector standard, as code | Most estates | Consistent and portable; collectors to run |
> | Provider-managed collection | Single-cloud estates | Little work; provider dependence |

<a id="sec-monitoring-tools"></a>

## 19.4 Monitoring Tools

Many tools store and show telemetry. This section describes the categories and how to choose. <a href="#fig-19-4">Figure 19.4</a> groups the monitoring tools behind the collectors.



<a id="fig-19-4"></a>

![Monitoring tool categories behind the collectors](../../assets/diagrams/rendered/ch19-montools.png)

*Figure 19.4: Monitoring tool categories behind the collectors*



<a id="sec_19_4_1"></a>

### 19.4.1 Metrics Stores

**Definition.** Metrics stores keep time series and answer queries over them.

**Purpose.** They power dashboards, alerts and capacity analysis.

**What it includes.** Pull or push collection. Query languages. Long-term storage. Downsampling. High availability. Cardinality limits.

**Why it is needed.** A metrics store sized for today fails when clusters double. Plan for growth in series, not just hosts.

<a id="sec_19_4_2"></a>

### 19.4.2 Log Stores

**Definition.** Log stores index or store log records for search and analysis.

**Purpose.** They let engineers search what happened.

**What it includes.** Full-text indexing or label-based storage. Retention tiers. Query languages. Access control. Costs per volume.

**Why it is needed.** Indexing every field of every log is expensive. Store cheaply and index what you search.

<a id="sec_19_4_3"></a>

### 19.4.3 Trace Stores

**Definition.** Trace stores keep spans and assemble them into traces for analysis.

**Purpose.** They show the path and timing of requests.

**What it includes.** Storage of sampled traces. Search by attributes. Service maps. Links from traces to logs and metrics.

**Why it is needed.** Traces are useful only with enough sampling of the right requests. Keep all errors and slow requests.

<a id="sec_19_4_4"></a>

### 19.4.4 Dashboards and Alerting

**Definition.** Dashboards show telemetry visually; alerting notifies people when conditions need action.

**Purpose.** They turn data into attention.

**What it includes.** Dashboards per service and component. Alerts on symptoms users feel. Routing to owners. Runbook links. Reviews of noisy alerts.

**Why it is needed.** Alerts on every metric train people to ignore alerts. Alert on symptoms and on a few key causes.

<a id="sec_19_4_5"></a>

### 19.4.5 Choosing Tools

**Definition.** Choosing monitoring tools weighs open-source stacks, commercial platforms and provider services against cost, skills and scale.

**Purpose.** It sets the cost and capability of operations for years.

**What it includes.** Open-source stacks for metrics, logs and traces. Commercial full platforms. Cloud provider services. Costs by volume. Portability through collectors.

**Why it is needed.** Collectors that speak open protocols make tools replaceable. Choose tools that accept them.

**Example.** The retailer’s central platform used an open-source metrics store and a commercial log and trace platform in year 2. Collectors fed both, so a later change of log platform needed no change on nodes.

<a id="tbl-19-2"></a>



Table 19.2: Market examples of telemetry stores and platforms (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Open-source stores | <span data-product="prometheus">Prometheus</span>, <span data-product="grafana-loki">Grafana Loki</span>, <span data-product="jaeger">Jaeger</span> | Signal, scale and query model |
| Commercial platforms | <span data-product="datadog">Datadog</span>, <span data-product="dynatrace">Dynatrace</span>, <span data-product="grafana-cloud">Grafana Cloud</span> | Scope, pricing and automation |
| Cloud provider services | <span data-product="amazon-cloudwatch">Amazon CloudWatch</span>, <span data-product="azure-monitor">Azure Monitor</span>, <span data-product="google-cloud-observability">Google Cloud Observability</span> | Integration and cost model |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Five tools, no answer. Metrics are in one tool, logs in another, traces in a third, and each names clusters differently. During an incident, engineers spend 30 minutes matching names. Use common context and links between tools.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where infrastructure telemetry is stored.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Open-source stack run by the platform team | Teams with operations skills | Low licence cost; work to run |
> | Commercial platform | Teams wanting speed | Rich features; volume-based cost |
> | Cloud provider services | Single-cloud estates | Integrated; harder across clouds |

<a id="sec-ai-diagnosis"></a>

## 19.5 AI-Assisted Diagnosis

AI assistants can read telemetry faster than people. This section describes how to use them safely. <a href="#fig-19-5">Figure 19.5</a> shows the assistant reading telemetry through tools while people verify and act.



<a id="fig-19-5"></a>

![AI-assisted diagnosis: the assistant reads telemetry through tools; people verify and act](../../assets/diagrams/rendered/ch19-aidiag.png)

*Figure 19.5: AI-assisted diagnosis: the assistant reads telemetry through tools; people verify and act*



<a id="sec_19_5_1"></a>

### 19.5.1 What AI Assistants Do Well

**Definition.** AI assistants for diagnosis summarize telemetry, correlate events and propose hypotheses in natural language.

**Purpose.** They shorten the time from symptom to likely cause.

**What it includes.** Summaries of events and logs. Correlation of changes with symptoms. Explanations of errors. Suggested commands and queries. Drafts of incident notes.

**Why it is needed.** Assistants are good at reading a lot quickly. They are not reliable judges of cause without evidence.

<a id="sec_19_5_2"></a>

### 19.5.2 Grounding in Real Telemetry

**Definition.** Grounding means the assistant answers from telemetry and documents it can read, not from general knowledge alone.

**Purpose.** It makes answers specific and checkable.

**What it includes.** Read-only tools for metrics, logs, events and change history. Runbooks and past incidents. Citations of evidence in answers. Limits on data scope.

**Why it is needed.** An assistant without access to telemetry guesses plausible causes. Give it read-only tools and require evidence.

<a id="sec_19_5_3"></a>

### 19.5.3 Cluster Diagnosis Tools

**Definition.** Cluster diagnosis tools scan Kubernetes clusters for problems and explain them, often with language models.

**Purpose.** They help engineers less familiar with Kubernetes find common faults.

**What it includes.** Analysers for pods, nodes, services and events. Explanations in plain language. Integrations with chat and incident tools. Choice of model provider or self-hosted models.

**Why it is needed.** These tools find common faults well. Unusual faults still need engineers who understand the components.

<a id="sec_19_5_4"></a>

### 19.5.4 Guardrails for Diagnosis Agents

**Definition.** Guardrails for diagnosis agents limit what agents may read and do.

**Purpose.** They keep diagnosis from becoming an uncontrolled change.

**What it includes.** Read-only access by default. No secrets in prompts or answers. Actions only through reviewed runbooks with approval. Logs of every tool call. <a href="ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">Chapter 20</a> covers agents with infrastructure access.

**Why it is needed.** An agent that can restart pods or drain nodes “to test a hypothesis” can cause an outage. Keep diagnosis read-only.

<a id="sec_19_5_5"></a>

### 19.5.5 Measuring Usefulness

**Definition.** Measuring usefulness compares diagnosis with and without assistants.

**Purpose.** It shows whether assistants help or mislead.

**What it includes.** Time to likely cause. Share of correct first hypotheses. False leads. Engineer feedback. Review of answers in incident records.

**Why it is needed.** A confident wrong answer wastes more time than no answer. Track wrong hypotheses, not just speed.

**Example.** From year 2 the retailer gave on-call engineers an assistant with read-only access to metrics, logs, events and the change timeline. It had no rights to change anything. In year 3 it gained six approved actions in production through an actions service. The *Cloud and Network Architecture Handbook*, <a href="#sec-diagnosing-infrastructure">Chapter 19</a> (Identity, Access and Security by Design), describes them.

<a id="tbl-19-3"></a>



Table 19.3: Market examples of AI cluster diagnosis tools (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| AI cluster diagnosis | <span data-product="k8sgpt">K8sGPT</span>, <span data-product="holmesgpt">HolmesGPT</span> | Data sources, models and integrations |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The confident wrong answer. An assistant reads pod restarts and recommends higher memory limits. Engineers apply the change across the cluster. The real cause was a kernel issue, and the change only wasted capacity. Verify hypotheses before acting.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what AI assistants may do during incidents.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Nothing; engineers only | Teams without telemetry access for tools | No risk; no help |
> | Read-only diagnosis with evidence | Most teams | Faster diagnosis; verification needed |
> | Run approved runbook actions with approval | Mature teams with guardrails | Faster recovery; strict controls required |

<a id="sec-restarting-node-pool"></a>

## 19.6 Worked Example — A Node Pool That Kept Restarting

**Context and constraints.** In month 31, nodes began to go unready and reboot. They were in the general node pool of the production shared cluster in the second region. The pool had 36 nodes. Pods were rescheduled each time, and batch jobs failed. Customer traffic was mostly unaffected because the primary region carried it.

**Approach.** The on-call engineer started with the change timeline and asked the diagnosis assistant for a summary. The assistant reported memory pressure events and pod restarts. It suggested raising pod memory limits.

<a id="tbl-19-4"></a>



Table 19.4: The steps of the node reboot diagnosis

| Time from start | Finding | Source |
|:---|:---|:---|
| 0 h | 18 node reboots in 24 hours, all in one pool | Node events |
| 0.5 h | Assistant suggests pod memory limits | Assistant summary |
| 1 h | Only nodes on the new node image fail; old-image nodes stable | Comparison by image label |
| 2 h | Kernel logs show memory held by a kernel module of the security agent | Kernel journal via collectors |
| 3 h | Agent version changed in the new image; known issue with the new kernel | Change timeline, vendor notes |



**Decisions.** The engineer compared failing and stable nodes rather than following the first suggestion. Every failing node ran the new node image with a new kernel and a new security agent version. The team rolled the pool back to the previous image. <a href="#fig-19-6">Figure 19.6</a> shows how comparison by image found the cause the summary missed.



<a id="fig-19-6"></a>

![From symptom to cause: comparison by image found what the summary missed](../../assets/diagrams/rendered/ch19-restart.png)

*Figure 19.6: From symptom to cause: comparison by image found what the summary missed*



**Failure scenario.** Had the assistant’s suggestion been applied, pods would have requested more memory, and fewer would have fit. The pool would have grown by about a third, and nodes would have kept rebooting. The same image was scheduled for the primary region two days later.

**Outcome.** The image pipeline gained a canary node pool that ran each new image for 72 hours under real workloads before promotion. The assistant gained access to node image labels and kernel logs, and its answers now listed which nodes differed. The primary region never received the faulty image.

> [!NOTE]
>
> ### Review Checklist — Diagnosing Infrastructure
>
> - □ Incidents start with a generated change timeline.
> - □ Resources are checked for utilization, saturation and errors; services for the golden signals.
> - □ Agents on nodes are included in component checks.
> - □ Metrics, logs, events and traces share common attributes.
> - □ Collectors are standard, managed as code and alert on missing data.
> - □ Monitoring tools accept open protocols, so they can be replaced.
> - □ AI assistants have read-only access and must show evidence.
> - □ New node images soak on canary pools before wide rollout.

<a id="sec_19_7"></a>

## 19.7 Chapter Review

<a id="sec_19_7_1"></a>

### 19.7.1 Key Takeaways

- Diagnosis starts with what changed, then checks resources and components systematically.
- Metrics, logs, traces and profiles answer different questions; common context joins them.
- Collectors managed as code make telemetry consistent and tools replaceable.
- Monitoring tools should be chosen for cost, skills and open protocols.
- AI assistants help when grounded in telemetry, kept read-only and verified by people.

<a id="sec_19_7_2"></a>

### 19.7.2 Review Questions

1.  How long does it take to build a change timeline for an incident in your estate?
2.  Which agents run on every node, and who checks their resource use?
3.  Would you notice if one cluster stopped sending telemetry?
4.  How many tools must an engineer open to follow one slow request?
5.  How do you check that an assistant’s diagnosis is right?

<a id="sec_19_8"></a>

## 19.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_ch_14) (Observability, Reliability and SRE): observability and reliability in solution design.
- *Cloud and Network Architecture Handbook*, Chapter 17 (Performance, Capacity and Observability): telemetry architecture.
- <span data-source="beyer-2016-site-reliability-engineering">Site Reliability Engineering</span>: monitoring and the golden signals.
- <span data-source="opentelemetry-specification">OpenTelemetry</span>: the specification behind the collectors.

---

← [18. Network Monitoring and Troubleshooting](ch18-network-monitoring-and-troubleshooting.md) · [Contents](../../README.md) · [20. AI-Assisted Infrastructure Engineering](ch20-ai-assisted-infrastructure-engineering.md) →
