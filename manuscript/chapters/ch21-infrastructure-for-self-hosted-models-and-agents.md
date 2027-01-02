← [20. AI-Assisted Infrastructure Engineering](ch20-ai-assisted-infrastructure-engineering.md) · [Contents](../../README.md) · [22. Identity, Secrets and Hardening in Practice](ch22-identity-secrets-and-hardening-in-practice.md) →

<a id="sec-self-hosted-ai-infrastructure"></a>

# 21. Infrastructure for Self-Hosted Models and Agents

Most organizations use models through cloud services. Some also run models themselves: open-weight models for cost, control or data reasons, and agents that need isolated places to run code. Both put new demands on infrastructure engineers: accelerators, drivers, very large files and strong isolation. This chapter covers accelerator nodes, serving engines on Kubernetes and agent sandboxes. It then covers model storage and distribution and capacity planning for accelerators. It closes with the retailer serving an open-weight model in its cloud.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A team asks to run an open-weight model on the platform.
> - Accelerator nodes sit idle or are missing when needed.
> - Model pods take many minutes to start because weights download each time.
> - Agents need to run generated code, and nobody knows where.
> - Accelerator costs grow without a capacity plan.

> [!TIP]
>
> ### Key Takeaway
>
> Self-hosted models need accelerator nodes with matching drivers, a serving engine tuned for the model, and fast access to large weight files. Agents that run code need sandboxes with strong isolation and narrow access. Capacity for accelerators is scarce and expensive, so it is planned, shared and measured. All model traffic still passes through the model gateway.

<a id="sec-accelerator-nodes"></a>

## 21.1 Accelerator Drivers, Operators and Nodes

Accelerators need special nodes and software. This section describes how they are provided on Kubernetes. <a href="#fig-21-1">Figure 21.1</a> stacks the hardware, driver, toolkit and device plugin of an accelerator node.



<a id="fig-21-1"></a>

![An accelerator node: hardware, driver, container toolkit and device plugin, managed by an operator](../../assets/diagrams/rendered/ch21-gpu.png)

*Figure 21.1: An accelerator node: hardware, driver, container toolkit and device plugin, managed by an operator*



<a id="sec_21_1_1"></a>

### 21.1.1 Accelerator Node Pools

**Definition.** Accelerator node pools are groups of nodes with GPUs or other accelerators, separated from general nodes.

**Purpose.** They keep expensive hardware for the workloads that need it.

**What it includes.** Instance types with accelerators. Taints so only allowed pods run there. Labels by accelerator type. Autoscaling with care for start times. Spot capacity for interruptible work.

**Why it is needed.** Without taints, ordinary pods fill accelerator nodes and leave no room for model workloads.

<a id="sec_21_1_2"></a>

### 21.1.2 Drivers and Toolkits

**Definition.** Accelerator drivers and container toolkits let containers use accelerators through the host kernel.

**Purpose.** Workloads cannot use accelerators without matching drivers.

**What it includes.** Kernel drivers matched to the node kernel. Container runtime integration. Libraries in images matched to drivers. Version matrices. Testing in the image pipeline.

**Why it is needed.** A driver that does not match the kernel or the image’s libraries fails at runtime. Pin and test combinations.

<a id="sec_21_1_3"></a>

### 21.1.3 Operators for Accelerators

**Definition.** Accelerator operators install and manage drivers, toolkits, device plugins and monitoring on accelerator nodes.

**Purpose.** They make accelerator nodes reproducible.

**What it includes.** Driver containers or pre-installed drivers. Device plugins. Monitoring exporters. Partitioning settings. Upgrades through the operator.

**Why it is needed.** Operators and pre-installed drivers can conflict. Choose one way and document it.

<a id="sec_21_1_4"></a>

### 21.1.4 Sharing and Partitioning

**Definition.** Accelerator sharing divides one device among several workloads by time slicing or hardware partitions.

**Purpose.** It raises utilization for small workloads.

**What it includes.** Hardware partitions with isolated memory. Time slicing without isolation. Dynamic resource allocation in Kubernetes for flexible requests. Queues for batch jobs.

**Why it is needed.** Time slicing shares memory without isolation. Use hardware partitions when workloads must not affect each other.

<a id="sec_21_1_5"></a>

### 21.1.5 Accelerator Health

**Definition.** Accelerator health monitoring tracks device errors, temperature, memory and utilization.

**Purpose.** Faulty devices produce wrong results or crashes.

**What it includes.** Device metrics exporters. Error counters. Utilization and memory use per pod. Automatic cordoning of failing devices. Alerts to the platform team.

**Why it is needed.** Low utilization of expensive devices is a cost problem; errors are a correctness problem. Watch both.

**Example.** The retailer bought no accelerators. Its AI cluster used cloud accelerator node pools, tainted and labelled by type, as the *Cloud and Network Architecture Handbook*, <a href="ch08-testing-infrastructure-code.md#sec-testing-iac">Chapter 8</a> (Infrastructure for AI: Accelerators and Agent Sandboxes), describes.

<a id="tbl-21-1"></a>



Table 21.1: Market examples of accelerator operators and batch queues (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Accelerator operators | <span data-product="nvidia-gpu-operator">NVIDIA GPU Operator</span> | Accelerators supported and components managed |
| Batch queues for accelerators | <span data-product="kueue">Kueue</span> | Quotas, fair sharing and preemption |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The driver upgrade that stopped inference. A node image update brings a new kernel, and the accelerator driver fails to load. Model pods crash on every new node. Test driver, kernel and library combinations in the image pipeline.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how accelerators are shared.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One workload per device | Large models and production serving | Simple and isolated; low utilization for small jobs |
> | Hardware partitions | Several small production workloads | Isolation with better use; supported devices only |
> | Time slicing and queues | Development and batch | High utilization; no isolation |

<a id="sec-serving-engines"></a>

## 21.2 Serving Engines on Kubernetes

Models are served by specialized engines. This section describes how they run on clusters. <a href="#fig-21-2">Figure 21.2</a> follows a request through the gateway to serving pods that load weights from storage.



<a id="fig-21-2"></a>

![Serving an open-weight model: gateway, serving engine pods on accelerator nodes, weights from storage](../../assets/diagrams/rendered/ch21-serve.png)

*Figure 21.2: Serving an open-weight model: gateway, serving engine pods on accelerator nodes, weights from storage*



<a id="sec_21_2_1"></a>

### 21.2.1 Serving Engines

**Definition.** A model serving engine loads model weights onto accelerators and answers <span data-term="inference">inference</span> requests efficiently.

**Purpose.** It turns a model file into a fast, shared service.

**What it includes.** Batching of requests. Memory management for attention caches. Quantized formats. Compatible APIs. Metrics on tokens and latency. Engines such as those in the market table.

**Why it is needed.** Serving efficiency varies widely between engines and settings. Benchmark with real prompts before choosing.

<a id="sec_21_2_2"></a>

### 21.2.2 Serving Platforms

**Definition.** Serving platforms manage model deployments on Kubernetes: scaling, routing, versions and rollouts.

**Purpose.** They give model teams a standard way to deploy.

**What it includes.** Custom resources for model services. Autoscaling on queue length or tokens. Canary rollouts. Routing that uses cache state. Scale to zero for rare models.

**Why it is needed.** Model pods are slow to start. Scaling to zero saves cost but adds minutes to the first request.

<a id="sec_21_2_3"></a>

### 21.2.3 Model Gateway Integration

**Definition.** Model gateway integration routes requests to self-hosted models through the same gateway as cloud models.

**Purpose.** It applies the same identity, limits, logging and fallbacks to all models.

**What it includes.** Routes per model. Keys and quotas per application. Fallback to a cloud model. Logs and cost attribution. Content filters.

**Why it is needed.** A self-hosted model reached directly bypasses limits and logs. Put it behind the gateway.

<a id="sec_21_2_4"></a>

### 21.2.4 Scaling Signals for Models

**Definition.** Scaling signals for models are the metrics that predict the need for more serving capacity.

**Purpose.** CPU says little about model load.

**What it includes.** Requests waiting in the queue. Tokens per second. Accelerator memory use. Time to first token. Scheduled scaling for known batches.

**Why it is needed.** CPU-based autoscaling of model pods does not react to model load. Scale on queue and token metrics.

<a id="sec_21_2_5"></a>

### 21.2.5 Limits and Safety

**Definition.** Serving limits bound request size, context length and concurrency to protect the service.

**Purpose.** They stop one request from exhausting accelerator memory.

**What it includes.** Maximum context length. Maximum output tokens. Concurrency per replica. Timeouts. Rejection with clear errors.

**Why it is needed.** A few very long requests can exhaust accelerator memory and crash a replica for everyone. Set limits from tests.

**Example.** The retailer’s model gateway routed to cloud catalogue models from year 2. The *Enterprise Cloud Strategy Handbook*, <a href="ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">Chapter 22</a> (AI and Accelerated Infrastructure Strategy), records the design. Self-hosted models were added to the same gateway in year 3.

<a id="tbl-21-2"></a>



Table 21.2: Market examples of model serving engines and platforms (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Serving engines | <span data-product="vllm">vLLM</span>, <span data-product="sglang">SGLang</span> | Model support, performance features and APIs |
| Serving platforms on Kubernetes | <span data-product="kserve">KServe</span>, <span data-product="llm-d">llm-d</span> | Routing, scaling and model management |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Scaled on CPU. A model deployment autoscales on CPU. Requests queue for minutes while CPU stays low, because the accelerators are the bottleneck. Scale on queue length and tokens.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how open-weight models are served.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cloud catalogue only | Most organizations | No serving to run; provider choice and cost |
> | Self-hosted on own clusters | High volume, control or data needs | Control and possible savings; operations work |
> | Managed serving of open models | Teams without serving skills | Less work; provider dependence |

<a id="sec-agent-sandboxes-k8s"></a>

## 21.3 Agent Sandboxes on Kubernetes and MicroVMs

Agents that run code need isolation. This section describes sandboxes for agents on clusters and microVMs. <a href="#fig-21-3">Figure 21.3</a> orders the isolation options for agent code from weakest to strongest.



<a id="fig-21-3"></a>

![Isolation options for agent code, from weakest to strongest](../../assets/diagrams/rendered/ch21-sandbox.png)

*Figure 21.3: Isolation options for agent code, from weakest to strongest*



<a id="sec_21_3_1"></a>

### 21.3.1 Why Agents Need Sandboxes

**Definition.** Agent sandboxes are isolated environments where agents run generated code and tools.

**Purpose.** Generated code may be wrong or steered by injected instructions.

**What it includes.** Code execution for analysis. Tool use. File access. Network access. Credentials. <a href="ch04-virtualization-in-practice.md#sec-agent-sandboxes">Section 4.4</a> covers sandbox controls in depth; this section adds the Kubernetes options.

**Why it is needed.** An agent that runs code in a shared container can reach whatever that container reaches. Isolate each session.

<a id="sec_21_3_2"></a>

### 21.3.2 Sandboxed Runtimes on Kubernetes

**Definition.** Sandboxed runtimes on Kubernetes run pods under stronger isolation than standard containers, selected by runtime class.

**Purpose.** They let clusters host untrusted code.

**What it includes.** User-space kernels. MicroVM-based runtimes. Runtime classes per workload. Node pools for sandboxed pods. Performance costs.

**Why it is needed.** Not every runtime supports every feature. Test volumes, networking and start times.

<a id="sec_21_3_3"></a>

### 21.3.3 MicroVM Sandbox Services

**Definition.** MicroVM sandbox services start a small virtual machine for each task, often from snapshots in under two seconds.

**Purpose.** They give strong isolation with fast start.

**What it includes.** MicroVM monitors. Snapshots for fast start. Time limits. Clean-up after each task. Pools for bursts. <a href="ch04-virtualization-in-practice.md#sec-virtualization">Chapter 4</a> describes the retailer’s service.

**Why it is needed.** Snapshots must not contain secrets. Inject credentials per task at start.

<a id="sec_21_3_4"></a>

### 21.3.4 Network and Credential Limits

**Definition.** Network and credential limits restrict what a sandbox can reach and with which rights.

**Purpose.** They contain mistakes and attacks.

**What it includes.** Egress allow lists through a proxy. No access to link-local metadata endpoints. Tokens scoped to one task. No standing cloud rights. Logs of every connection.

**Why it is needed.** The cloud metadata endpoint is a common path to host credentials. Block it from sandboxes.

<a id="sec_21_3_5"></a>

### 21.3.5 Sandbox Operations

**Definition.** Sandbox operations cover capacity, monitoring and security testing of sandbox services.

**Purpose.** They keep sandboxes available and safe.

**What it includes.** Concurrency limits. Start-time metrics. Host capacity. Regular security tests. Incident procedures.

**Why it is needed.** Sandboxes are security controls. Test them like controls, not like features.

**Example.** The retailer’s store operations agent ran scripts in a microVM per session from year 3. The analysis agent ran in a sandboxed runtime on the AI cluster.

<a id="tbl-21-3"></a>



Table 21.3: Market examples of sandboxed runtimes for agents (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Sandboxed runtimes | <span data-product="gvisor">gVisor</span>, <span data-product="kata-containers">Kata Containers</span>, <span data-product="firecracker">Firecracker</span> | Isolation model, performance and integration |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The sandbox with a way out. A sandbox allows calls to the cloud metadata endpoint. Code run by an agent reads the host’s credentials. Block link-local addresses and give hosts minimal rights.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where agents run code.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Standard containers | Trusted, internal code only | Simple; weak isolation |
> | Sandboxed runtime classes | Agents on shared clusters | Better isolation; feature limits |
> | MicroVM per session | Untrusted or generated code | Strong isolation; service to run |

*Developed as a case:* [A sandbox that could read its host’s credentials, an agent that removed a deletion protection, and a model that cost less after its first week](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/agents-and-models/index.html).

<a id="sec-model-storage"></a>

## 21.4 Model Storage and Distribution

Model weights are large files. This section describes how to store and distribute them. <a href="#fig-21-4">Figure 21.4</a> moves weights from the registry through regional storage to a node cache.



<a id="fig-21-4"></a>

![Getting weights to serving pods quickly: registry, regional storage, node cache](../../assets/diagrams/rendered/ch21-weights.png)

*Figure 21.4: Getting weights to serving pods quickly: registry, regional storage, node cache*



<a id="sec_21_4_1"></a>

### 21.4.1 Model Registries

**Definition.** A model registry records approved models with versions, licences, checksums and evaluation results.

**Purpose.** It controls which models may run and proves what ran.

**What it includes.** Model cards and licences. Checksums of weight files. Evaluation records. Approval status. Links to the inventory of AI systems.

**Why it is needed.** A model pulled from the internet at start-up can change or disappear. Serve only registered versions.

<a id="sec_21_4_2"></a>

### 21.4.2 Licences of Open-Weight Models

**Definition.** Open-weight model licences set the terms under which weights may be used, changed and served.

**Purpose.** They decide whether a model may be used commercially and how.

**What it includes.** Permissive licences. Licences with use restrictions. Attribution duties. Limits on user numbers. Review by legal teams. The *Enterprise AI Governance Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch18-sourcing-models-and-vendors.md#sec-sourcing-models-vendors) (Sourcing Models and Vendors), covers sourcing.

**Why it is needed.** “Open” does not always mean free for any use. Review the licence before deployment.

<a id="sec_21_4_3"></a>

### 21.4.3 Storage and Formats

**Definition.** Storage and formats decide where weights live and how they are packaged.

**Purpose.** They affect start time, integrity and cost.

**What it includes.** Object storage in each region. Packaging as files or as OCI artifacts in registries. Safe weight formats. Quantized variants. Encryption at rest.

**Why it is needed.** Some weight formats can run code when loaded. Prefer formats that store only data.

<a id="sec_21_4_4"></a>

### 21.4.4 Distribution to Nodes

**Definition.** Distribution to nodes moves weights to where serving pods run.

**Purpose.** It sets how fast new replicas can serve.

**What it includes.** Caches on node disks. Pre-pulling on new nodes. Shared read-only volumes. Parallel downloads. Streaming weights into memory.

**Why it is needed.** Downloading a large model on each pod start makes scaling take many minutes. Cache close to nodes.

<a id="sec_21_4_5"></a>

### 21.4.5 Integrity and Supply Chain

**Definition.** Model supply chain integrity ensures that weights are the ones approved and unaltered.

**Purpose.** It protects against tampered models.

**What it includes.** Checksums verified at load. Signatures. Scanning of formats. Provenance records. Access control on the registry.

**Why it is needed.** A swapped weight file can change behaviour silently. Verify checksums at every load.

**Example.** In year 3 the retailer’s AI platform kept approved models in an internal registry with checksums and licence reviews. Weights sat in object storage in both EU regions.

> [!WARNING]
>
> ### Common Pitfall
>
> The model from the internet. A serving pod downloads weights from a public hub at start. One day the hub is slow, and replicas cannot start during a peak. Mirror approved weights into your own regional storage.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how weights reach serving nodes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Download at every start | Experiments | Simple; slow and fragile |
> | Regional storage with node caches | Production serving | Fast scale-up; storage and cache to manage |
> | Weights baked into images | Small models | Simple distribution; very large images |

*Developed as a case:* [A sandbox that could read its host’s credentials, an agent that removed a deletion protection, and a model that cost less after its first week](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/agents-and-models/index.html).

<a id="sec-accelerator-capacity"></a>

## 21.5 Capacity Planning for Accelerators

Accelerators are scarce and expensive. This section describes how capacity is planned. <a href="#fig-21-5">Figure 21.5</a> matches committed, on-demand and spot capacity to steady load, peaks and batch.



<a id="fig-21-5"></a>

![Accelerator capacity: committed for steady load, on-demand for peaks, spot for batch](../../assets/diagrams/rendered/ch21-capacity.png)

*Figure 21.5: Accelerator capacity: committed for steady load, on-demand for peaks, spot for batch*



<a id="sec_21_5_1"></a>

### 21.5.1 Demand Forecasts

**Definition.** Accelerator demand forecasts estimate the devices needed for serving and batch work over time.

**Purpose.** They allow capacity and quotas to be arranged in time.

**What it includes.** Requests and tokens expected per model. Batch schedules. Growth plans. Seasonal peaks. Model changes that alter demand.

**Why it is needed.** A new, larger model can double demand overnight. Include planned model changes in forecasts.

<a id="sec_21_5_2"></a>

### 21.5.2 Capacity Types

**Definition.** Accelerator capacity types are committed, on-demand and spot capacity, each with different cost and availability.

**Purpose.** Mixing them balances cost and reliability.

**What it includes.** Commitments for steady load. On-demand for peaks. Spot with checkpoints for batch. Reserved blocks for known events. Capacity in more than one region.

**Why it is needed.** Spot accelerators can disappear in minutes. Use them only for work that can resume.

<a id="sec_21_5_3"></a>

### 21.5.3 Quotas and Availability

**Definition.** Accelerator quotas and availability limit how many devices can be obtained in a region at a time.

**Purpose.** They are often the real constraint.

**What it includes.** Regional quotas. Requests weeks in advance. Availability differences between regions. Alternatives in a second region. Alerts near limits.

**Why it is needed.** Quota requests for accelerators can take days or weeks. Request ahead of known peaks.

<a id="sec_21_5_4"></a>

### 21.5.4 Utilization and Cost

**Definition.** Accelerator utilization and cost measure how well expensive devices are used.

**Purpose.** Idle accelerators waste money fast.

**What it includes.** Utilization per device and workload. Cost per request or token. Idle detection. Rightsizing models and quantization. Sharing for small jobs.

**Why it is needed.** A smaller or quantized model on fewer devices often meets the need at a fraction of the cost. Test it.

<a id="sec_21_5_5"></a>

### 21.5.5 Capacity Reviews

**Definition.** Capacity reviews compare forecasts, use and costs regularly and decide changes.

**Purpose.** They keep capacity aligned with demand.

**What it includes.** Quarterly reviews. Commitments adjusted. Quotas renewed. Models rightsized. Reports to finance.

**Why it is needed.** Commitments made for last year’s model can outlive it. Review before renewing.

**Example.** The retailer’s AI platform team reviewed accelerator capacity quarterly and requested quotas six weeks before December. The *Enterprise Cloud Strategy Handbook*, <a href="ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">Chapter 22</a> (AI and Accelerated Infrastructure Strategy), sets the quarterly reviews and early quota requests. Demand forecasting retrained weekly on spot accelerators with checkpoints.

> [!WARNING]
>
> ### Common Pitfall
>
> Committed to the old model. A team commits to a year of large accelerators for a model. Three months later a smaller model does the job on a quarter of the devices. Keep commitments short until demand is stable.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how accelerator capacity for serving is bought.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | On-demand only | New or uncertain workloads | Flexible; highest unit cost |
> | Committed for the base, on-demand for peaks | Stable serving | Lower cost; forecast needed |
> | Reserved blocks for events | Known peaks | Guaranteed capacity; paid even if unused |

*Developed as a case:* [A sandbox that could read its host’s credentials, an agent that removed a deletion protection, and a model that cost less after its first week](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/agents-and-models/index.html).

<a id="sec-serving-open-weight"></a>

## 21.6 Worked Example — Serving an Open-Weight Model in the Retailer’s Cloud

**Context and constraints.** In year 3 the retailer translated product texts into the languages of nine countries with a catalogue model. Volume had reached about 1.8 million texts a month, and cost was rising. The AI platform team proposed an open-weight model, self-hosted on the AI cluster, for this batch-heavy work. Legal approved the model’s licence.

**Approach.** The team registered the model with checksums and evaluation results. It ran a serving engine on four accelerator nodes in the primary region, behind the model gateway, with the catalogue model as fallback. The plan mirrored weights to regional object storage, but the first replicas still pulled them from the public hub.

<a id="tbl-21-4"></a>



Table 21.4: Catalogue model and self-hosted model compared

| Measure | Catalogue model | Self-hosted (fourth month of service) |
|:---|:---|:---|
| Cost per 1,000 texts | 100 (index) | About 45 |
| Translation quality score (sampled review) | 4.3 of 5 | 4.2 of 5 |
| Time for a new replica to serve | Not applicable | 25 min, then 3 min after caching |
| Requests sent to fallback | Not applicable | About 2 % |



**Decisions.** The team kept the catalogue model as fallback through the gateway. It scaled serving on queue length and ran large batches at night on spot capacity with checkpoints. <a href="#fig-21-6">Figure 21.6</a> shows the model serving path and the first start that was too slow.



<a id="fig-21-6"></a>

![Serving the open-weight model; dashed: the first start path that was too slow](../../assets/diagrams/rendered/ch21-openweight.png)

*Figure 21.6: Serving the open-weight model; dashed: the first start path that was too slow*



**Failure scenario.** In the first week, replicas downloaded weights from the public hub at each start, taking 25 minutes. A Monday batch scaled up, new replicas were still downloading, and the gateway sent most traffic to the fallback. That day cost more than the catalogue model alone. A long product description later exhausted accelerator memory and crashed a replica.

**Outcome.** Weights moved to regional storage with node caches, cutting replica start to three minutes. Maximum input length was set from tests. Cost per thousand texts settled at about 45 % of the catalogue model. Online customer-facing models stayed on the catalogue service.

> [!NOTE]
>
> ### Review Checklist — Infrastructure for Self-Hosted Models and Agents
>
> - □ Accelerator nodes are tainted, labelled and built from tested driver combinations.
> - □ Accelerators are shared only with the isolation each workload needs.
> - □ Serving engines are benchmarked with real prompts and run behind the model gateway.
> - □ Model services scale on queue and token metrics, with request limits.
> - □ Agents run code in sandboxes with no metadata access and task-scoped tokens.
> - □ Approved weights are registered with licences and checksums and stored regionally.
> - □ Weights reach nodes through caches, not internet downloads.
> - □ Accelerator capacity is forecast, mixed by type and reviewed quarterly.

*Developed as a case:* [A sandbox that could read its host’s credentials, an agent that removed a deletion protection, and a model that cost less after its first week](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/agents-and-models/index.html).

<a id="sec_21_7"></a>

## 21.7 Chapter Review

<a id="sec_21_7_1"></a>

### 21.7.1 Key Takeaways

- Self-hosted models need accelerator nodes with matching drivers, managed by operators.
- Serving engines run behind the model gateway and scale on model metrics, not CPU.
- Agent code runs in sandboxes with strong isolation and narrow network and credential access.
- Model weights are large: register, verify and cache them close to nodes.
- Accelerator capacity is scarce; plan it, mix capacity types and review it often.

<a id="sec_21_7_2"></a>

### 21.7.2 Review Questions

1.  Which models in your estate could be self-hosted, and why would you?
2.  How long does a new model replica take to serve?
3.  Where do agents in your estate run generated code?
4.  Who reviews the licence of an open-weight model before deployment?
5.  How much accelerator capacity sits idle each week?

<a id="sec_21_8"></a>

## 21.8 Further Reading

- *Cloud and Network Architecture Handbook*, Chapter 8 (Infrastructure for AI: Accelerators and Agent Sandboxes): AI infrastructure design.
- *AI Systems Architecture Handbook*, [Chapter 4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing) (Model Selection and Sourcing): choosing between hosted and self-hosted models.
- *Enterprise AI Governance Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch18-sourcing-models-and-vendors.md#sec-sourcing-models-vendors) (Sourcing Models and Vendors): sourcing and licences.
- <span data-source="kubernetes-documentation">Kubernetes documentation</span>: device plugins, runtime classes and resource allocation.

---

← [20. AI-Assisted Infrastructure Engineering](ch20-ai-assisted-infrastructure-engineering.md) · [Contents](../../README.md) · [22. Identity, Secrets and Hardening in Practice](ch22-identity-secrets-and-hardening-in-practice.md) →
