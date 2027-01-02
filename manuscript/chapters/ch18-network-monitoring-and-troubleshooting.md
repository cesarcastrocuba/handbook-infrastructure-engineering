← [17. DNS, Proxies, VPNs and Certificates in Practice](ch17-dns-proxies-vpns-and-certificates.md) · [Contents](../../README.md) · [19. Diagnosing Infrastructure](ch19-diagnosing-infrastructure.md) →

<a id="sec-network-troubleshooting"></a>

# 18. Network Monitoring and Troubleshooting

Networks fail in partial and puzzling ways. A link loses a few packets, a path slows at certain hours, one store fails while its neighbours work. Finding the fault needs good data and a method. This chapter covers what to monitor in networks, flow logs and packet capture, and a method for finding faults. It then covers the tools engineers use and the specifics of troubleshooting in the cloud. It closes with a store that lost its card payments every day at noon.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Network problems are reported by users before monitoring sees them.
> - Teams argue whether “it is the network” without data.
> - Engineers cannot capture packets in the cloud or in stores when needed.
> - Faults that come and go are closed as “could not reproduce”.
> - Flow logs are switched off to save cost, or kept but never read.

> [!TIP]
>
> ### Key Takeaway
>
> Network monitoring combines device metrics, flow records, synthetic tests and packet capture. Each answers a different question. A method narrows a fault by scope, time and layer before any fix is tried. Standard tools show paths, loss, throughput and packets. In the cloud, flow logs, provider tools and capture services replace access to wires.

<a id="sec-monitoring-networks"></a>

## 18.1 Monitoring Networks

Networks must be watched from inside and from the user’s side. This section describes what to measure. <a href="#fig-18-1">Figure 18.1</a> pairs the four monitoring sources with the questions they answer.



<a id="fig-18-1"></a>

![Four sources of network monitoring data and the questions each answers](../../assets/diagrams/rendered/ch18-netmon.png)

*Figure 18.1: Four sources of network monitoring data and the questions each answers*



<a id="sec_18_1_1"></a>

### 18.1.1 Device and Link Metrics

**Definition.** Device and link metrics are measurements that network devices report about themselves and their interfaces.

**Purpose.** They show whether devices and links are healthy and how full they are.

**What it includes.** Interface utilization, errors and drops. Device CPU and memory. Routing session state. Tunnel state. Collection by polling under the SNMP architecture of <span data-source="rfc-3411">RFC 3411</span>, or by streaming telemetry from <a href="ch16-networks-as-code.md#sec-networks-as-code">Chapter 16</a>.

**Why it is needed.** Five-minute averages hide one-minute saturation. Use short intervals or streaming for busy links.

<a id="sec_18_1_2"></a>

### 18.1.2 Synthetic Tests

**Definition.** Synthetic tests send regular test traffic along important paths to measure reachability, latency, loss and application response.

**Purpose.** They detect problems before users report them.

**What it includes.** Probes from stores, offices and cloud regions. Tests to payment processors, SaaS and APIs. DNS and TLS timings. Path traces. Alerts on thresholds.

**Why it is needed.** Device metrics can be green while users fail. Synthetic tests measure what users experience.

<a id="sec_18_1_3"></a>

### 18.1.3 Baselines and Thresholds

**Definition.** Baselines record normal behaviour for each link and path so that deviations stand out.

**Purpose.** They make alerts meaningful.

**What it includes.** Normal utilization by time of day. Typical latency per path. Seasonal patterns. Thresholds from baselines. Anomaly detection.

**Why it is needed.** A store link at 90 % during the morning delivery may be normal. Thresholds without baselines alert on normal days.

<a id="sec_18_1_4"></a>

### 18.1.4 Network Service Levels

**Definition.** Network service levels set targets for availability, latency and loss for each class of site and path.

**Purpose.** They tell teams what good looks like and when to act.

**What it includes.** Targets per site class. Measurement from synthetic tests. Reports to business owners. Carrier and provider service levels. Credits and reviews.

**Why it is needed.** Carrier service levels measure the carrier’s network, not the store’s experience. Measure end to end yourself.

<a id="sec_18_1_5"></a>

### 18.1.5 Alerts and Correlation

**Definition.** Network alert correlation groups related alerts so that one cause produces one incident.

**Purpose.** It stops engineers drowning in alerts during outages.

**What it includes.** Topology-aware grouping. Suppression of alerts behind a failed device. Links to changes. Routing to owners. Summaries per site.

**Why it is needed.** A failed hub can raise thousands of alerts from sites behind it. Correlate by topology.

**Example.** From year 2 the retailer ran synthetic tests from every store to the payment processors, the order platform and two SaaS suites every minute. Results went to the central observability platform.

> [!WARNING]
>
> ### Common Pitfall
>
> Green dashboards, angry users. Device metrics show healthy links, but customers cannot pay. The payment processor’s path has 5 % loss beyond the carrier’s network. Add synthetic tests along business paths.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how sites are monitored.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Device metrics by polling | Small estates | Cheap; slow and blind to user experience |
> | Device metrics and synthetic tests | Most estates | Sees user experience; probes to run |
> | Streaming telemetry, flows and synthetic tests | Large or critical estates | Full picture; storage and tooling cost |

*Developed as a case:* [Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/store-and-cluster-networks/index.html).

<a id="sec-flows-capture"></a>

## 18.2 Flow Logs and Packet Capture

Flows summarize traffic; packets show it in full. This section describes both. <a href="#fig-18-2">Figure 18.2</a> starts with flow records and moves to packet capture where needed.



<a id="fig-18-2"></a>

![From summaries to detail: flow records first, packet capture where needed](../../assets/diagrams/rendered/ch18-flows.png)

*Figure 18.2: From summaries to detail: flow records first, packet capture where needed*



<a id="sec_18_2_1"></a>

### 18.2.1 Flow Records

**Definition.** Flow records summarize traffic as conversations with addresses, ports, protocol, byte counts and times, exported in formats such as IPFIX in <span data-source="rfc-7011">RFC 7011</span>.

**Purpose.** They show who talks to whom and how much, without storing packets.

**What it includes.** Exports from routers and firewalls. Cloud flow logs. Flow records from eBPF network plugins. Sampling. Collectors and storage. Retention by purpose.

**Why it is needed.** Sampled flows miss small conversations. Use unsampled flows where security or troubleshooting needs them.

<a id="sec_18_2_2"></a>

### 18.2.2 Cloud Flow Logs

**Definition.** Cloud flow logs record traffic accepted or rejected in virtual networks, subnets or interfaces.

**Purpose.** They replace packet visibility that cloud networks do not offer directly.

**What it includes.** Logs per network, subnet or interface. Accept and reject verdicts. Delay before delivery. Storage and query costs. Enrichment with resource names.

**Why it is needed.** Flow logs arrive minutes late and cost money. Enable them where they answer questions, and keep them long enough to compare.

<a id="sec_18_2_3"></a>

### 18.2.3 Packet Capture

**Definition.** Packet capture records packets on an interface for detailed analysis.

**Purpose.** It shows exactly what happened in a conversation.

**What it includes.** Capture on hosts, routers and firewalls. Filters to limit volume. Ring buffers for capture over time. Capture in pods through debug containers. Storage of captures as evidence.

**Why it is needed.** Captures contain data that may be sensitive. Limit who can capture, filter tightly and delete captures after use.

<a id="sec_18_2_4"></a>

### 18.2.4 Capture in the Cloud and in Clusters

**Definition.** Capture in the cloud and in clusters uses provider mirroring services, host capture and eBPF tools instead of physical taps.

**Purpose.** It gives packet detail where there are no wires to tap.

**What it includes.** Traffic mirroring to analysis hosts. Capture agents on nodes. Ephemeral debug containers. eBPF tools that record selected flows. Limits on mirrored volume.

**Why it is needed.** Mirroring all traffic is expensive and risky. Mirror selected flows for limited times.

<a id="sec_18_2_5"></a>

### 18.2.5 Encrypted Traffic

**Definition.** Encrypted traffic analysis diagnoses problems in TLS traffic without reading content.

**Purpose.** Most traffic is encrypted, but timing and handshakes still tell a lot.

**What it includes.** Handshake details. Packet sizes and timings. Retransmissions and resets. Key logging in test environments. Proxy logs where TLS ends.

**Why it is needed.** Decrypting production traffic for diagnosis creates risk. Use handshakes, timings and logs at termination points first.

**Example.** The retailer’s store routers exported flow records to a central collector from year 2. The eBPF plugin supplied flows inside the shared clusters, as <a href="ch15-linux-and-container-networking.md#sec-linux-container-networking">Chapter 15</a> described.

> [!WARNING]
>
> ### Common Pitfall
>
> Capture everything, keep everything. A team mirrors all traffic from a subnet for a month. Storage costs soar, and the captures hold customer data nobody approved. Capture tightly, for a purpose, and delete after.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how long flow records are kept.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Days | Troubleshooting only | Cheap; no history for trends |
> | Weeks to months | Troubleshooting and capacity | Comparisons possible; storage cost |
> | A year or more, for selected flows | Security and compliance | Evidence for investigations; higher cost |

*Developed as a case:* [Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/store-and-cluster-networks/index.html).

<a id="sec-method"></a>

## 18.3 A Method for Finding the Fault

Without a method, troubleshooting becomes guessing. This section describes a method that works for networks. <a href="#fig-18-3">Figure 18.3</a> sets out the troubleshooting method step by step.



<a id="fig-18-3"></a>

![A troubleshooting method: define, scope, layer by layer, test, fix and record](../../assets/diagrams/rendered/ch18-method.png)

*Figure 18.3: A troubleshooting method: define, scope, layer by layer, test, fix and record*



<a id="sec_18_3_1"></a>

### 18.3.1 Defining the Symptom

**Definition.** Defining the symptom states exactly what fails, for whom, since when and how it shows.

**Purpose.** A precise symptom halves the search.

**What it includes.** Error messages and codes. Affected users, sites and services. Start time and pattern. What still works. Recent changes.

**Why it is needed.** “The network is slow” is not a symptom. “Payments time out in one store between 12:00 and 12:20” is.

<a id="sec_18_3_2"></a>

### 18.3.2 Scoping

**Definition.** Scoping finds what the failing cases have in common and what the working cases do not.

**Purpose.** It narrows the search to a site, path, time or component.

**What it includes.** Comparison of failing and working sites. Time patterns. Common paths and devices. Changes in the window. Maps from flow records.

**Why it is needed.** Comparing one failing store with one working store often points straight at the difference.

<a id="sec_18_3_3"></a>

### 18.3.3 Layer by Layer

**Definition.** Checking layer by layer tests the network from link up to application in order.

**Purpose.** It avoids fixing the wrong layer.

**What it includes.** Link state and errors. Addresses and routes. Reachability and path. Transport: connections, loss, retransmissions. TLS. Application responses.

**Why it is needed.** Engineers often start at the layer they know best. Start at the bottom, or start in the middle and move with evidence.

<a id="sec_18_3_4"></a>

### 18.3.4 Hypotheses and Tests

**Definition.** Hypotheses and tests propose a cause and check it with an experiment that could prove it wrong.

**Purpose.** They turn opinions into evidence.

**What it includes.** One hypothesis at a time. A test that distinguishes causes. Captures before and after. Changes that are reversible. Notes of each test.

**Why it is needed.** Changing several things at once may fix the problem without showing the cause. It then returns.

<a id="sec_18_3_5"></a>

### 18.3.5 Recording and Preventing

**Definition.** Recording and preventing turns each fault into knowledge: a record, a new check and a fixed cause.

**Purpose.** It stops the same fault from returning.

**What it includes.** Incident notes with evidence. New synthetic tests or alerts. Runbook updates. Fixes in code. Reviews of recurring faults.

**Why it is needed.** Faults closed as “resolved itself” come back. Record what was seen even when the cause is unknown.

**Example.** The retailer’s network team used one troubleshooting template from year 2: symptom, scope, layers checked, hypotheses, tests and result. Each incident record followed it.

> [!WARNING]
>
> ### Common Pitfall
>
> The fix that hid the cause. An engineer reboots a store router, and payments recover. The cause, a scheduled job saturating the link, returns the next day. Find the cause before the fix, or capture evidence first.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide when to restore service before finding the cause.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Always restore first | Customer-facing outages | Shortest outage; cause may be lost |
> | Capture evidence, then restore | Most incidents | Short outage and evidence; discipline needed |
> | Investigate live | Minor, recurring faults | Best evidence; longer impact |

*Developed as a case:* [Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/store-and-cluster-networks/index.html).

<a id="sec-network-tools"></a>

## 18.4 Tools of the Trade

A few tools answer most network questions. This section describes them and what each shows. <a href="#fig-18-4">Figure 18.4</a> places each common tool at the layer it examines.



<a id="fig-18-4"></a>

![Common tools and the layer each examines](../../assets/diagrams/rendered/ch18-tools.png)

*Figure 18.4: Common tools and the layer each examines*



<a id="sec_18_4_1"></a>

### 18.4.1 Reachability and Path Tools

**Definition.** Reachability and path tools test whether hosts answer and which path packets take.

**Purpose.** They locate where along a path traffic stops or slows.

**What it includes.** Ping for reachability and round-trip time. Traceroute for hops. Continuous path tools that combine both. Tests with different protocols and ports. Tests from both ends.

**Why it is needed.** Many devices limit or drop the messages traceroute relies on. A “lost” hop is not always a problem.

<a id="sec_18_4_2"></a>

### 18.4.2 Throughput Tools

**Definition.** Throughput tools measure how much data a path can carry.

**Purpose.** They separate link capacity problems from application problems.

**What it includes.** Test servers and clients. TCP and UDP tests. Parallel streams. Tests in both directions. Tests at quiet and busy times.

**Why it is needed.** Throughput tests load the link they measure. Run them with care on production links.

<a id="sec_18_4_3"></a>

### 18.4.3 Packet Tools

**Definition.** Packet tools capture and decode packets on the command line or in graphical analysers.

**Purpose.** They show the conversation itself.

**What it includes.** Command-line capture with filters. Graphical analysis of streams. Expert views of retransmissions and resets. TLS handshake decoding. Exports of conversations.

**Why it is needed.** A capture on one side shows only that side. Capture at both ends to see what was lost between.

<a id="sec_18_4_4"></a>

### 18.4.4 Socket and Host Tools

**Definition.** Socket and host tools show connections, queues and errors on hosts.

**Purpose.** They reveal problems such as full queues, retransmissions and port exhaustion.

**What it includes.** Socket statistics. Connection tracking counts. Interface statistics. Kernel network counters. DNS and TLS command-line clients.

**Why it is needed.** Many “network” problems are host problems: full queues or exhausted ports. Check the host first.

<a id="sec_18_4_5"></a>

### 18.4.5 Monitoring Platforms

**Definition.** Network monitoring platforms collect device metrics, flows and test results into one place with dashboards and alerts.

**Purpose.** They give a shared view for operations.

**What it includes.** Device discovery. Metric collection. Flow analysis. Synthetic tests. Alerting and reports. Integrations with the source of truth.

**Why it is needed.** A monitoring platform with its own device list drifts from reality. Feed it from the source of truth.

**Example.** The retailer’s debug image, described in <a href="ch15-linux-and-container-networking.md#sec-linux-container-networking">Chapter 15</a>, carried the command-line tools named here. Store routers could run captures remotely through the SD-WAN controller.

<a id="tbl-18-1"></a>



Table 18.1: Market examples of network diagnosis and monitoring tools (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Packet tools | <span data-product="tcpdump">tcpdump</span>, <span data-product="wireshark">Wireshark</span> | Interface and analysis depth |
| Path and throughput tools | <span data-product="mtr">mtr</span>, <span data-product="iperf3">iperf3</span> | Measurements and protocols |
| Network monitoring platforms | <span data-product="zabbix">Zabbix</span>, <span data-product="librenms">LibreNMS</span>, <span data-product="prometheus">Prometheus</span> | Collection model, discovery and scale |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The traceroute scare. A traceroute shows 100 % loss at one hop, and a team escalates to the carrier. The hop simply limits replies; the destination answers normally. Read loss at the destination, not at intermediate hops.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how remote sites are diagnosed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Engineers on site | Very few sites | Full access; slow and costly |
> | Remote access to devices | Most estates | Fast; needs secure access |
> | Remote capture and probes built in | Many sites | Fast evidence; tooling and storage |

<a id="sec-cloud-troubleshooting"></a>

## 18.5 Troubleshooting in the Cloud

Cloud networks hide the wires. This section describes how to troubleshoot them. <a href="#fig-18-5">Figure 18.5</a> shows the cloud sources used in troubleshooting.



<a id="fig-18-5"></a>

![Cloud troubleshooting sources: effective routes and rules, flow logs, provider analysers and capture](../../assets/diagrams/rendered/ch18-cloudts.png)

*Figure 18.5: Cloud troubleshooting sources: effective routes and rules, flow logs, provider analysers and capture*



<a id="sec_18_5_1"></a>

### 18.5.1 Effective Routes and Rules

**Definition.** Effective routes and rules are the routes and firewall rules actually applied to an interface after all tables and policies combine.

**Purpose.** They answer why traffic goes where it goes or is blocked.

**What it includes.** Effective route tables per interface. Effective security rules. Policies inherited from hubs. Overlapping rules. Tools in provider consoles and APIs.

**Why it is needed.** The rule written in code may not be the rule in effect. Check effective views, not just files.

<a id="sec_18_5_2"></a>

### 18.5.2 Provider Path Analysers

**Definition.** Provider path analysers test whether a path between two cloud resources is allowed and which components it crosses.

**Purpose.** They find blocking rules and missing routes without sending traffic.

**What it includes.** Reachability analysis between endpoints. Explanations of blocking components. Checks across accounts. Scheduled checks for important paths.

**Why it is needed.** Analysers check configuration, not live behaviour. Combine them with real tests.

<a id="sec_18_5_3"></a>

### 18.5.3 Quotas and Limits

**Definition.** Network quotas and limits are provider caps on connections, ports, routes and throughput.

**Purpose.** Hitting a limit looks like a network fault.

**What it includes.** NAT port limits. Connection limits on load balancers. Route limits. Bandwidth per instance type. Packet rate limits. Metrics and alerts at 70 % and 85 %.

**Why it is needed.** Exceeded limits drop traffic silently. Watch limit metrics like any capacity.

<a id="sec_18_5_4"></a>

### 18.5.4 Provider Incidents

**Definition.** Provider incidents are faults in the cloud provider’s own network or services.

**Purpose.** Knowing quickly avoids wasted diagnosis.

**What it includes.** Provider health dashboards. Notifications for affected resources. Synthetic tests from several regions. Support cases with evidence.

**Why it is needed.** Provider status pages often lag. Your own tests from several regions show problems first.

<a id="sec_18_5_5"></a>

### 18.5.5 Hybrid Paths

**Definition.** Hybrid paths run between cloud and on-premises networks over interconnects and VPNs.

**Purpose.** Faults on them involve several teams and providers.

**What it includes.** BGP state on both sides. Interconnect metrics. Tunnel state. Path MTU. Tests from both ends. Contacts at each provider.

**Why it is needed.** Each side sees its half as healthy. Test end to end, with timestamps both sides agree on.

**Example.** The retailer alerted on NAT ports, connection counts and quotas at 70 % and 85 %. The *Cloud and Network Architecture Handbook*, <a href="ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">Chapter 17</a> (Performance, Capacity and Observability), describes those alerts.

> [!WARNING]
>
> ### Common Pitfall
>
> The rule that was not in effect. A team edits a security rule in code and the change applies. Traffic is still blocked by a hub firewall policy that overrides it. Check effective rules and analyse the full path.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what cloud network data is collected by default.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Nothing until needed | Sandboxes | No cost; no history in incidents |
> | Flow logs for hubs and critical spokes | Most estates | Evidence where it matters; moderate cost |
> | Flow logs everywhere with long retention | Regulated estates | Full evidence; high cost |

<a id="sec-payments-at-noon"></a>

## 18.6 Worked Example — The Store That Lost Its Payments at Noon

**Context and constraints.** In month 29, one large store reported that card payments failed for about 15 minutes most days around noon. Terminals fell back to offline limits, and some customers left. Other stores in the same city were fine. Synthetic tests from the store showed loss to the payment processor at those times.

**Approach.** The network team followed its method. The symptom was defined precisely. Scope showed one store, weekdays, 12:00 to 12:20. Link metrics at one-minute resolution showed the fibre link at 100 % during that window. Flow records showed what filled it.

<a id="tbl-18-2"></a>



Table 18.2: Timeline of the payment loss at noon

| Time  | Fibre link use | Largest flow                           | Payment loss |
|:------|:---------------|:---------------------------------------|:-------------|
| 11:55 | 35 %           | Normal mix                             | 0 %          |
| 12:02 | 100 %          | Camera system upload, about 180 Mbit/s | 6 %          |
| 12:18 | 100 %          | Camera system upload                   | 4 %          |
| 12:24 | 40 %           | Normal mix                             | 0 %          |



**Decisions.** A new camera system, installed by the facilities team in month 28, uploaded recordings to its cloud service at noon. The store’s quality-of-service policy classified payment traffic by port. New terminal firmware had moved payments to another port, so payment traffic sat in the default class with the upload. <a href="#fig-18-6">Figure 18.6</a> shows the noon failure, its two causes and the fixes.



<a id="fig-18-6"></a>

![The noon failure: a scheduled upload and a stale classification; dashed: the fixes](../../assets/diagrams/rendered/ch18-noon.png)

*Figure 18.6: The noon failure: a scheduled upload and a stale classification; dashed: the fixes*



**Failure scenario.** The same firmware ran in 60 stores. The camera system was due in 80 more stores that quarter. Without the fix, noon payment failures would have spread with every installation.

**Outcome.** The store template classified payments by application signature and destination, not by port. Camera uploads moved to 02:00 with a rate limit. A synthetic payment test with an alert at 2 % loss was added to every store. New store devices now needed a network review before installation.

> [!NOTE]
>
> ### Review Checklist — Network Monitoring and Troubleshooting
>
> - □ Device metrics are collected at intervals short enough to see saturation.
> - □ Synthetic tests run from sites along business paths, with baselines.
> - □ Flow records are exported from routers, firewalls, clouds and clusters.
> - □ Engineers can capture packets remotely, with limits on access and retention.
> - □ Troubleshooting follows a method and records evidence.
> - □ Engineers know the standard tools and their pitfalls.
> - □ Cloud quotas and limits are monitored like capacity.
> - □ Effective routes and rules are checked, not only code.

*Developed as a case:* [Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/store-and-cluster-networks/index.html).

<a id="sec_18_7"></a>

## 18.7 Chapter Review

<a id="sec_18_7_1"></a>

### 18.7.1 Key Takeaways

- Network monitoring needs device metrics, flows, synthetic tests and packet capture together.
- Flow records show who talks to whom; packet capture shows exactly what happened.
- A method narrows faults by symptom, scope and layer before any fix.
- A few standard tools answer most questions if their pitfalls are known.
- In the cloud, effective views, flow logs, analysers and limits replace access to wires.

<a id="sec_18_7_2"></a>

### 18.7.2 Review Questions

1.  Would your monitoring see a link saturated for 15 minutes a day?
2.  Which business paths have synthetic tests today?
3.  Can you capture packets in a store or a pod within ten minutes?
4.  Which cloud limits could silently drop your traffic?
5.  How do you classify payment traffic, and what would break that classification?

<a id="sec_18_8"></a>

## 18.8 Further Reading

- *Detection and Incident Response Handbook*, [Chapter 9](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch09-cloud-saas-detection.md#sec-cloud-saas-detection) (Cloud and SaaS Detection): cloud telemetry for security.
- *Cloud and Network Architecture Handbook*, Chapter 17 (Performance, Capacity and Observability): what to measure in infrastructure.
- <span data-source="rfc-7011">RFC 7011</span>: IPFIX flow records.

---

← [17. DNS, Proxies, VPNs and Certificates in Practice](ch17-dns-proxies-vpns-and-certificates.md) · [Contents](../../README.md) · [19. Diagnosing Infrastructure](ch19-diagnosing-infrastructure.md) →
