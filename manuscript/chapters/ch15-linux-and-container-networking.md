← [14. TCP/IP for Infrastructure Engineers](ch14-tcp-ip-for-infrastructure-engineers.md) · [Contents](../../README.md) · [16. Networks as Code](ch16-networks-as-code.md) →

<a id="sec-linux-container-networking"></a>

# 15. Linux and Container Networking

Container networking is Linux networking with more automation. Every pod address, service address and policy ends up as kernel objects: namespaces, virtual interfaces, routes, filter rules or eBPF programs. Engineers who can read those objects can diagnose any cluster network. This chapter covers namespaces and virtual interfaces, packet filtering with nftables and eBPF in the network path. It then covers container network interfaces, Kubernetes services and network policies. It closes with the retailer moving its shared clusters to an eBPF network plugin.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Pod-to-pod traffic fails and nobody can say where packets stop.
> - Service changes take seconds to reach every node in large clusters.
> - Network policies exist but no one can see which flows they block.
> - Engineers still edit firewall rules on hosts by hand.
> - The network plugin is the provider’s default and nobody chose it.

> [!TIP]
>
> ### Key Takeaway
>
> Linux isolates container networks in namespaces joined by virtual interfaces. Filters in netfilter, managed through nftables, or eBPF programs decide what passes. A container network interface plugin wires pods into the network; services and policies become kernel rules or programs on every node. Reading those kernel objects is how cluster networks are diagnosed.

<a id="sec-namespaces-interfaces"></a>

## 15.1 Network Namespaces and Virtual Interfaces

Containers get their own network stacks from Linux namespaces. This section describes namespaces and the virtual interfaces that connect them. <a href="#fig-15-1">Figure 15.1</a> connects a pod’s namespace to the node through a virtual Ethernet pair.



<a id="fig-15-1"></a>

![A pod’s network namespace connected to the node through a virtual Ethernet pair](../../assets/diagrams/rendered/ch15-netns.png)

*Figure 15.1: A pod’s network namespace connected to the node through a virtual Ethernet pair*



<a id="sec_15_1_1"></a>

### 15.1.1 Network Namespaces

**Definition.** A network namespace is a Linux feature that gives a set of processes their own interfaces, routes, filter rules and sockets.

**Purpose.** It isolates the network of each container or pod.

**What it includes.** One namespace per pod, shared by its containers. Separate loopback, routes and filter rules. Tools to enter a namespace for diagnosis. Host-network pods that share the node’s namespace.

**Why it is needed.** Diagnosis inside a pod sees the pod’s view. Diagnosis on the node sees another. Know which namespace a command runs in.

<a id="sec_15_1_2"></a>

### 15.1.2 Virtual Ethernet Pairs

**Definition.** A virtual Ethernet pair is two linked interfaces: packets sent into one come out of the other.

**Purpose.** It connects a pod’s namespace to the node.

**What it includes.** One end in the pod, one on the node. Attached to a bridge or routed directly. MTU settings on both ends. Names that map to pods.

**Why it is needed.** An MTU on the pod end larger than the overlay allows causes the large-packet hangs <a href="ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">Chapter 14</a> described.

<a id="sec_15_1_3"></a>

### 15.1.3 Bridges, Routes and Overlays

**Definition.** Bridges, routes and overlays are the ways node networks carry pod traffic to other nodes.

**Purpose.** They decide whether pod addresses are visible to the wider network.

**What it includes.** Linux bridges joining pods on a node. Routed pod ranges per node. Overlays such as VXLAN or Geneve between nodes. Native cloud routing of pod addresses.

**Why it is needed.** Overlays add headers and hide pod addresses from the network. Native routing is simpler to trace but uses routable addresses.

<a id="sec_15_1_4"></a>

### 15.1.4 Other Virtual Interfaces

**Definition.** Other virtual interfaces include tunnel, VLAN, macvlan and WireGuard interfaces created by plugins and agents.

**Purpose.** Knowing them explains unfamiliar interfaces on nodes.

**What it includes.** Tunnel interfaces for overlays. VLAN sub-interfaces. Macvlan for direct attachment. WireGuard interfaces for encryption between nodes. Dummy interfaces for service addresses.

**Why it is needed.** Nodes with dozens of interfaces confuse engineers. Learn which plugin created each kind.

<a id="sec_15_1_5"></a>

### 15.1.5 Inspecting Node Networking

**Definition.** Inspecting node networking uses standard Linux tools to read interfaces, addresses, routes, neighbours and sockets.

**Purpose.** It shows what the plugin actually configured.

**What it includes.** Tools from the iproute2 suite for links, addresses and routes. Socket statistics. Neighbour tables. Connection tracking tables. Debug containers with these tools.

**Why it is needed.** Many nodes use minimal images without tools. Keep a debug image with networking tools ready.

**Example.** The retailer kept a debug image with networking tools in its registry from year 1. Engineers attached it to nodes and pods through ephemeral containers.

> [!WARNING]
>
> ### Common Pitfall
>
> The wrong namespace. An engineer checks routes on a node to explain a pod’s failure and finds nothing wrong. The pod’s own namespace had a missing route. Check from both sides of the virtual interface.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how pod traffic crosses nodes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Overlay | On premises or address-limited networks | Works anywhere; overhead and hidden addresses |
> | Native routing in the cloud network | Cloud clusters with address space | Simple tracing; uses routable addresses |
> | Non-routed pod ranges with translation at nodes | Large cloud clusters | Saves addresses; translation to trace |

<a id="sec-nftables"></a>

## 15.2 Packet Filtering with nftables

Linux filters packets in the kernel. This section describes netfilter, nftables and connection tracking. <a href="#fig-15-2">Figure 15.2</a> marks the netfilter hooks on a packet’s path through the host.



<a id="fig-15-2"></a>

![Netfilter hooks on the path of a packet through a Linux host](../../assets/diagrams/rendered/ch15-nft.png)

*Figure 15.2: Netfilter hooks on the path of a packet through a Linux host*



<a id="sec_15_2_1"></a>

### 15.2.1 Netfilter

**Definition.** Netfilter is the Linux kernel framework that lets rules inspect, change or drop packets at fixed points on their path.

**Purpose.** It provides firewalling and address translation on hosts.

**What it includes.** Hooks at prerouting, input, forward, output and postrouting. Tables and chains. Matches and actions. Address translation. Connection tracking.

**Why it is needed.** Many components write netfilter rules: plugins, kube-proxy, agents and host firewalls. Their rules interact in ways nobody designed.

<a id="sec_15_2_2"></a>

### 15.2.2 nftables

**Definition.** nftables is the current Linux interface for netfilter rules, replacing iptables with one syntax and efficient sets and maps.

**Purpose.** It gives hosts faster, clearer and atomic rule updates.

**What it includes.** Tables, chains and rules in one language. Sets and maps for large lists. Atomic rule-set replacement. Compatibility layers for iptables commands. The <span data-source="nftables-wiki">nftables documentation</span> describes the syntax.

**Why it is needed.** Mixing old iptables rules and nftables rules on one host makes behaviour hard to predict. Pick one and migrate.

<a id="sec_15_2_3"></a>

### 15.2.3 Connection Tracking

**Definition.** Connection tracking records the state of each flow so that rules can allow replies and translation can be reversed.

**Purpose.** It makes stateful firewalls and address translation possible.

**What it includes.** Entries per flow with timeouts. States such as new, established and related. Table size limits. Tools to list and count entries.

**Why it is needed.** When the tracking table fills, new connections are dropped silently. Monitor its use on busy nodes.

<a id="sec_15_2_4"></a>

### 15.2.4 Host Firewalls

**Definition.** A host firewall is the set of filter rules that protects a host itself, apart from container traffic.

**Purpose.** It limits access to node services such as the kubelet and SSH.

**What it includes.** Allowed management sources. Kubelet and node ports. Default deny for inbound. Rules from the node image or configuration management. Logs of drops.

**Why it is needed.** Host firewall rules edited by hand on nodes are lost on replacement. Build them into the image or configuration.

<a id="sec_15_2_5"></a>

### 15.2.5 Rules as Code

**Definition.** Rules as code keeps filter rule sets in version control and applies them through images or configuration management.

**Purpose.** It makes host filtering reviewable and repeatable.

**What it includes.** Rule files in repositories. Tests that load them. Rollout through images or tools from <a href="ch07-configuration-management-and-image-pipelines.md#sec-config-images">Chapter 7</a>. Reports of drift.

**Why it is needed.** A rule fixed by hand on one node makes it different from all others. Change the source and replace the node.

**Example.** From year 2, the retailer’s server images loaded host firewall rules in nftables syntax from the image pipeline. Hand edits on nodes were detected as drift.

> [!WARNING]
>
> ### Common Pitfall
>
> The full tracking table. A busy node handling many short connections fills its connection tracking table. New connections are dropped, and services see random timeouts. Monitor table use and size it for the workload.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how host firewall rules are managed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By hand on hosts | A few pets | Quick; drift and loss on rebuild |
> | In configuration management | Long-lived servers | Consistent; agent to run |
> | Baked into images | Immutable nodes | Same everywhere; image rebuild for each change |

*Developed as a case:* [Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/store-and-cluster-networks/index.html).

<a id="sec-ebpf-path"></a>

## 15.3 eBPF in the Network Path

eBPF runs programs in the kernel at points where packets pass. This section describes where it hooks in and what it changes. <a href="#fig-15-3">Figure 15.3</a> marks the eBPF hook points from the network card to sockets.



<a id="fig-15-3"></a>

![eBPF hook points on the packet path, from the network card to sockets](../../assets/diagrams/rendered/ch15-ebpfhooks.png)

*Figure 15.3: eBPF hook points on the packet path, from the network card to sockets*



<a id="sec_15_3_1"></a>

### 15.3.1 eBPF Programs and Maps

**Definition.** <span data-term="ebpf">eBPF</span> programs are small, verified programs the kernel runs at hook points; maps store data they share with each other and with user space, as <span data-source="ebpf-io">ebpf.io</span> explains.

**Purpose.** They let networking functions run in the kernel without kernel changes.

**What it includes.** A verifier that checks safety before loading. Hooks on interfaces, traffic control and sockets. Maps for tables, counters and policies. Loaders in user-space agents.

**Why it is needed.** eBPF features depend on the kernel version. Nodes on old kernels may lack what a plugin needs.

<a id="sec_15_3_2"></a>

### 15.3.2 XDP and Traffic Control Hooks

**Definition.** XDP and traffic control hooks run eBPF programs early in the receive path or on interface queues.

**Purpose.** They allow very fast filtering, load balancing and redirection.

**What it includes.** XDP at the driver for early drops. Traffic control on ingress and egress. Redirect between interfaces. Used for load balancing and denial-of-service protection.

**Why it is needed.** Programs at these hooks see packets before netfilter. Rules written in nftables may never see traffic that eBPF already handled.

<a id="sec_15_3_3"></a>

### 15.3.3 Socket-Level Load Balancing

**Definition.** Socket-level load balancing rewrites service addresses to backend addresses when a connection is opened, rather than per packet.

**Purpose.** It removes translation work from every packet.

**What it includes.** Hooks at connect and send. Service lookups in maps. No per-packet translation for local clients. Fallbacks for traffic from outside.

**Why it is needed.** Packet captures no longer show service addresses for local traffic. Know this before reading captures.

<a id="sec_15_3_4"></a>

### 15.3.4 eBPF Observability

**Definition.** eBPF observability uses kernel programs to record flows, drops and latencies with little overhead.

**Purpose.** It shows network behaviour per pod and service.

**What it includes.** Flow records with verdicts. Drop reasons. DNS requests and answers. Latency histograms. Export to the observability platform.

**Why it is needed.** Flow records with drop reasons answer “why is this blocked” in seconds. Turn them on.

<a id="sec_15_3_5"></a>

### 15.3.5 Kernel Requirements

**Definition.** Kernel requirements are the kernel versions and settings that eBPF tools need.

**Purpose.** They decide which node images can run which features.

**What it includes.** Minimum versions per feature. Kernel settings for maps and programs. Supported distributions. Tests in the image pipeline.

**Why it is needed.** Mixed kernels in one cluster give mixed features. Keep node images uniform, as <a href="ch03-base-images-for-servers-and-containers.md#sec-base-images">Chapter 3</a> recommends.

**Example.** The retailer’s node images ran one kernel line across all regional clusters from year 2. The image pipeline tested the network plugin’s feature checks on every rebuild.

> [!WARNING]
>
> ### Common Pitfall
>
> The rule that never matched. An engineer adds an nftables rule to block a source on a node. Traffic keeps flowing because an eBPF program redirects it before netfilter. Learn which layer handles each kind of traffic.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where node packet handling runs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Netfilter rules only | Small clusters and simple hosts | Familiar tools; slows with many rules |
> | eBPF for pod traffic, nftables for the host | Most clusters | Fast and observable; two layers to know |
> | eBPF for everything | Large platforms with skills | One fast layer; deep expertise needed |

*Developed as a case:* [Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/store-and-cluster-networks/index.html).

<a id="sec-cni"></a>

## 15.4 Container Network Interfaces

Kubernetes leaves pod networking to plugins. This section describes the container network interface and how plugins differ. <a href="#fig-15-4">Figure 15.4</a> shows the container runtime calling the CNI plugin when the kubelet asks it, through CRI, to create each pod sandbox.



<a id="fig-15-4"></a>

![The runtime, asked by the kubelet to create a pod sandbox, calls the CNI plugin to wire the pod into the network](../../assets/diagrams/rendered/ch15-cni.png)

*Figure 15.4: The runtime, asked by the kubelet to create a pod sandbox, calls the CNI plugin to wire the pod into the network*



<a id="sec_15_4_1"></a>

### 15.4.1 The Container Network Interface

**Definition.** The Container Network Interface is a specification for plugins that configure network interfaces for containers, as the <span data-source="cni-specification">CNI specification</span> describes.

**Purpose.** It lets Kubernetes use any network implementation through a common contract.

**What it includes.** Add, delete and check operations. Configuration files on nodes. Chained plugins. Address management plugins. Results returned to the runtime.

**Why it is needed.** The CNI plugin runs for every pod start. A slow or failing plugin stops pods from starting.

<a id="sec_15_4_2"></a>

### 15.4.2 Choosing a Network Plugin

**Definition.** Choosing a network plugin weighs performance, policy, encryption, observability and support.

**Purpose.** It sets the network features every workload gets.

**What it includes.** Provider plugins with native addresses. eBPF plugins with policy and observability. Overlay or native routing. Encryption between nodes. Support in managed services.

**Why it is needed.** Changing the plugin later means migrating every pod. Choose deliberately at cluster creation.

<a id="sec_15_4_3"></a>

### 15.4.3 Pod Address Management

**Definition.** Pod address management assigns addresses to pods from ranges per node or cluster.

**Purpose.** It decides how many pods fit and whether addresses are routable.

**What it includes.** Ranges per node. Cluster pod ranges. Routable or non-routed addresses. Exhaustion alerts. IPv6 pod addresses.

**Why it is needed.** Running out of pod addresses stops scaling, even with free nodes. Size ranges for growth.

<a id="sec_15_4_4"></a>

### 15.4.4 Encryption Between Nodes

**Definition.** Encryption between nodes protects pod traffic as it crosses the network, using IPsec or WireGuard inside the plugin.

**Purpose.** It encrypts traffic without changes to applications.

**What it includes.** Transparent encryption by the plugin. Key rotation. MTU reductions for overhead. Performance costs. Relation to mesh mutual TLS.

**Why it is needed.** Node encryption hides traffic from the network but does not prove service identity. A mesh adds identity, as the *Cloud and Network Architecture Handbook*, <a href="ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">Chapter 14</a> (Service-to-Service Networking), explains.

<a id="sec_15_4_5"></a>

### 15.4.5 Plugin Operations

**Definition.** Plugin operations are the upgrades, monitoring and troubleshooting of the network plugin.

**Purpose.** They keep the cluster network healthy.

**What it includes.** Plugin agents as DaemonSets. Upgrades through the add-on set. Health and status commands. Metrics of endpoints, policies and drops. Runbooks.

**Why it is needed.** A plugin upgrade touches every node’s network. Roll it out through rings like any upgrade.

**Example.** The retailer’s shared clusters used a non-routed /16 pod range per cluster from year 1. The *Cloud and Network Architecture Handbook*, <a href="ch10-kubernetes-internals.md#sec-k8s-internals">Chapter 10</a> (Virtual and Data Centre Network Design), records why.

<a id="tbl-15-1"></a>



Table 15.1: Market examples of network plugins (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Network plugins | <span data-product="cilium">Cilium</span>, <span data-product="calico">Calico</span>, <span data-product="antrea">Antrea</span>, <span data-product="flannel">Flannel</span> | Data plane, policy model, encryption and observability |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Out of pod addresses. A cluster’s per-node ranges are small, and new nodes take the last ranges. Pods stay pending although nodes have capacity. Plan pod ranges for the largest expected cluster.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which network plugin new clusters use.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider default | Simple managed clusters | Supported by the provider; fewer features |
> | eBPF plugin with policy and flow visibility | Shared production clusters | Strong features; skills and kernel needs |
> | Overlay plugin | On-premises clusters without routing control | Works anywhere; overhead |

<a id="sec-services-policies"></a>

## 15.5 Kubernetes Services and Network Policies

Services give pods stable addresses; policies control who may talk to whom. This section describes how both become kernel rules. <a href="#fig-15-5">Figure 15.5</a> maps a stable service address to ready pod endpoints.



<a id="fig-15-5"></a>

![A Kubernetes service: a stable address that the data plane maps to ready pod endpoints](../../assets/diagrams/rendered/ch15-svc.png)

*Figure 15.5: A Kubernetes service: a stable address that the data plane maps to ready pod endpoints*



<a id="sec_15_5_1"></a>

### 15.5.1 Services

**Definition.** A Kubernetes service gives a set of pods one stable virtual address and DNS name and spreads connections across them.

**Purpose.** It lets clients reach pods that come and go.

**What it includes.** Cluster addresses for internal use. Node ports and load balancer services for outside access. Headless services for direct pod addresses. Endpoint slices that list ready pods.

**Why it is needed.** A service routes only to ready pods. Wrong readiness probes make services drop healthy pods or send traffic to broken ones.

<a id="sec_15_5_2"></a>

### 15.5.2 Service Implementation

**Definition.** Service implementation is how each node turns services into forwarding rules: netfilter rules, IP virtual server tables or eBPF maps.

**Purpose.** It decides how fast service changes apply and how well clusters scale.

**What it includes.** kube-proxy in iptables, nftables or IPVS mode. eBPF replacements for kube-proxy. Updates on every node when endpoints change. Session affinity.

**Why it is needed.** Long netfilter rule lists slow updates as services grow. eBPF maps or nftables sets keep updates fast.

<a id="sec_15_5_3"></a>

### 15.5.3 Cluster DNS

**Definition.** Cluster DNS answers names of services and pods inside a cluster.

**Purpose.** It is how most services find each other.

**What it includes.** DNS server deployment. Search domains in pods. Caching on nodes. Answer times and errors. Policies that must allow DNS.

**Why it is needed.** Search domains cause several lookups for each external name. A node-local cache reduces load and latency.

<a id="sec_15_5_4"></a>

### 15.5.4 Network Policies

**Definition.** A <span data-term="network-policy">network policy</span> is a Kubernetes object that allows traffic to and from selected pods, denying the rest when selected.

**Purpose.** It limits the paths an attacker or a mistake can use.

**What it includes.** Pod and namespace selectors. Ingress and egress rules. Ports. Default deny per namespace. Extended policies from plugins for names and layer 7.

**Why it is needed.** Policies are enforced by the plugin. A plugin that does not enforce them makes them decorative.

<a id="sec_15_5_5"></a>

### 15.5.5 Testing and Observing Policies

**Definition.** Testing and observing policies checks that policies allow intended flows and block the rest.

**Purpose.** It prevents both outages and false safety.

**What it includes.** Flow records with verdicts. Policy simulators. Tests in pipelines that try allowed and denied flows. Alerts on new denials after changes.

**Why it is needed.** A policy rolled out without flow data blocks a monthly job nobody remembered. Observe flows over a full business cycle.

**Example.** From year 2, every namespace in the shared clusters started with default deny and allowances for DNS and telemetry. The *Cloud and Network Architecture Handbook*, <a href="ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">Chapter 14</a> (Service-to-Service Networking), describes the design.

> [!WARNING]
>
> ### Common Pitfall
>
> Policies without enforcement. A team writes network policies on a cluster whose plugin ignores them. An audit finds open paths everywhere. Check that the plugin enforces policies with a test.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how services are implemented on nodes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | kube-proxy with netfilter rules | Small clusters | Default; slows with many services |
> | kube-proxy with nftables or IPVS | Medium clusters | Faster updates; still per-node rules |
> | eBPF replacement for kube-proxy | Large or shared clusters | Fast and observable; plugin dependence |

<a id="sec-ebpf-migration"></a>

## 15.6 Worked Example — Moving Clusters to an eBPF Network Plugin

**Context and constraints.** In year 1 the retailer’s four shared clusters used the provider’s default network plugin with kube-proxy in iptables mode. By month 13 the primary production cluster had about 1,900 Kubernetes Service and Endpoints objects, for about 180 application services. Endpoint changes took up to 40 seconds to reach every node, and there was no flow visibility for the coming network policies.

**Approach.** The platform team chose an eBPF plugin with kube-proxy replacement and flow records. It tested the plugin in a sandbox cluster for four weeks. Non-production clusters were rebuilt with the new plugin from code. Production clusters were migrated node pool by node pool, using the plugin’s migration mode to run both plugins side by side.

<a id="tbl-15-2"></a>



Table 15.2: The retailer’s network plugin change before and after

| Measure | Before (month 13) | After (month 18) |
|:---|:---|:---|
| Time for endpoint changes to reach all nodes | Up to 40 s | Under 2 s |
| Netfilter rules per node | About 31,000 | About 600 (host firewall) |
| Flow visibility | None | All pods, with verdicts |
| Network plugin and kube-proxy components | 2 | 1 |



**Decisions.** The team kept the host firewall in nftables and moved pod traffic to eBPF. It migrated the second region first, then the primary region, one node pool per night. <a href="#fig-15-6">Figure 15.6</a> follows the plugin migration from non-production to production node pools and the monitoring agent failure found on the way.



<a id="fig-15-6"></a>

![The migration path: non-production first, then production one node pool a night, with the failure found on the way](../../assets/diagrams/rendered/ch15-ebpfmig.png)

*Figure 15.6: The migration path: non-production first, then production one node pool a night, with the failure found on the way*



**Failure scenario.** In non-production, a third-party monitoring agent wrote its own iptables rules to capture traffic. Under the new plugin those rules intercepted pod traffic, and two services lost connections for 20 minutes. Had this reached production, checkout would have failed the same way.

**Outcome.** The agent was replaced by the plugin’s flow records before production. All four shared clusters ran the new plugin by month 18. The flow records later supplied the call graph for the order platform’s default-deny policies.

> [!NOTE]
>
> ### Review Checklist — Linux and Container Networking
>
> - □ Engineers can inspect pod and node namespaces with a ready debug image.
> - □ Interface MTUs match the overlay and tunnel overhead.
> - □ Host firewall rules are built into images or configuration, in one syntax.
> - □ Connection tracking use is monitored on busy nodes.
> - □ Node kernels are uniform and meet the plugin’s eBPF requirements.
> - □ The network plugin was chosen deliberately and is upgraded through rings.
> - □ Pod address ranges are sized for the largest expected cluster.
> - □ Network policies are enforced, observed with flow records and tested.

*Developed as a case:* [Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/store-and-cluster-networks/index.html).

<a id="sec_15_7"></a>

## 15.7 Chapter Review

<a id="sec_15_7_1"></a>

### 15.7.1 Key Takeaways

- Container networks are Linux namespaces joined by virtual interfaces and routes.
- Netfilter, through nftables, filters and translates; connection tracking keeps state that can fill.
- eBPF programs handle packets in the kernel, faster and with better visibility.
- The CNI plugin decides pod addressing, encryption, policy and observability.
- Services and policies become kernel rules or eBPF maps on every node; read them to diagnose.

<a id="sec_15_7_2"></a>

### 15.7.2 Review Questions

1.  Which network plugin runs in your clusters, and who chose it?
2.  How long do endpoint changes take to reach every node?
3.  Which agents on your nodes write their own filter rules?
4.  Do your network policies get enforced, and how would you prove it?
5.  What happens when a node’s connection tracking table fills?

<a id="sec_15_8"></a>

## 15.8 Further Reading

- *Cloud and Network Architecture Handbook*, Chapter 14 (Service-to-Service Networking): mesh, eBPF and policy design.
- *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture): segmentation as a control.
- <span data-source="cni-specification">CNI specification</span>: the plugin contract.
- <span data-source="ebpf-io">ebpf.io</span>: an introduction to eBPF.

---

← [14. TCP/IP for Infrastructure Engineers](ch14-tcp-ip-for-infrastructure-engineers.md) · [Contents](../../README.md) · [16. Networks as Code](ch16-networks-as-code.md) →
