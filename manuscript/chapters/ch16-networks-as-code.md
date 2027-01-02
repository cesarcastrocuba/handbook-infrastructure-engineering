← [15. Linux and Container Networking](ch15-linux-and-container-networking.md) · [Contents](../../README.md) · [17. DNS, Proxies, VPNs and Certificates in Practice](ch17-dns-proxies-vpns-and-certificates.md) →

<a id="sec-networks-as-code"></a>

# 16. Networks as Code

Cloud networks are already APIs, and most network devices now have APIs too. Treating both as code brings the benefits <a href="ch05-infrastructure-as-code-foundations.md#sec-iac-foundations">Chapter 5</a> described for servers: review, testing, repeatability and history. This chapter covers cloud networks in code and the automation of network devices. It then covers the network source of truth, model-driven configuration and telemetry, and the testing of network changes. It closes with the retailer moving store network changes to pull requests.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Network changes wait days in a ticket queue.
> - Device configurations differ from site to site for no recorded reason.
> - The network diagram and the real network disagree.
> - Outages follow changes that nobody could test beforehand.
> - Cloud networks are in code but data centre and store networks are not.

> [!TIP]
>
> ### Key Takeaway
>
> Networks as code keeps the intended network in data and templates, generates configuration from them and applies it through APIs. A source of truth records what the network should be. Model-driven interfaces configure and observe devices in structured form. Changes are tested in pipelines with models, labs and policies before they reach production, and rolled out in waves.

<a id="sec-cloud-networks-code"></a>

## 16.1 Cloud Networks in Code

Cloud networks are created through APIs. This section describes how they are kept in infrastructure code. <a href="#fig-16-1">Figure 16.1</a> separates the network team’s hubs from the spokes created by account vending.



<a id="fig-16-1"></a>

![Network modules in layers: shared hubs by the network team, spokes through the account vending pipeline](../../assets/diagrams/rendered/ch16-cloudnet.png)

*Figure 16.1: Network modules in layers: shared hubs by the network team, spokes through the account vending pipeline*



<a id="sec_16_1_1"></a>

### 16.1.1 Network Modules

**Definition.** Network modules are infrastructure code modules for virtual networks, subnets, routes, gateways and firewalls.

**Purpose.** They make every network follow the reference design.

**What it includes.** Hub and spoke modules. Subnet layouts per size. Route tables. Private endpoints and DNS. Outputs used by other modules. Versions as in <a href="ch06-modules-environments-and-repositories.md#sec-modules-environments">Chapter 6</a>.

**Why it is needed.** Networks built by hand in consoles drift from the design within months. Modules keep them identical.

<a id="sec_16_1_2"></a>

### 16.1.2 Address Allocation in Code

**Definition.** Address allocation in code assigns network ranges from the address plan automatically when networks are created.

**Purpose.** It prevents overlaps and manual errors.

**What it includes.** Requests to the address management system from pipelines. Ranges reserved per account. Records written back. Release of ranges when networks are removed.

**Why it is needed.** Addresses typed into code by hand eventually overlap. Allocate from one system.

<a id="sec_16_1_3"></a>

### 16.1.3 Routing and Firewall Rules as Code

**Definition.** Routing and firewall rules as code keep cloud route tables and firewall policies in reviewed files.

**Purpose.** They make every rule traceable to a request and a reviewer.

**What it includes.** Rule files per application or zone. Owners and expiry dates on rules. Generated rule sets. Policy checks for broad rules. History in version control.

**Why it is needed.** Rules added by hand during incidents are rarely removed. Rules as code with expiry dates are.

<a id="sec_16_1_4"></a>

### 16.1.4 Network Policies in Pipelines

**Definition.** Network policies in pipelines check network changes against rules before apply.

**Purpose.** They block dangerous changes such as public exposure.

**What it includes.** Rules against public addresses on data services. Required private endpoints. Allowed peering. Forbidden route changes. <a href="ch08-testing-infrastructure-code.md#sec-testing-iac">Chapter 8</a> covers policy as code.

**Why it is needed.** A single public subnet created by mistake can expose a database. Block it in the pipeline.

<a id="sec_16_1_5"></a>

### 16.1.5 Who Owns What

**Definition.** Network ownership splits the network into layers owned by different teams, each with its own code.

**Purpose.** It lets teams move fast without changing shared parts.

**What it includes.** Network team: hubs, interconnects, firewalls, DNS. Platform: account spokes through vending. Application teams: security groups and routes within their spoke. Review rules between layers.

**Why it is needed.** Without clear layers, everyone edits the hub and every change needs the network team.

**Example.** The retailer’s cloud networks were in infrastructure code from year 1. Spokes were created through the account vending pipeline described in <a href="ch06-modules-environments-and-repositories.md#sec-modules-environments">Chapter 6</a>.

> [!WARNING]
>
> ### Common Pitfall
>
> The emergency rule that stayed. During an incident, an engineer opens a firewall rule by hand to all addresses. Two years later it is still there. Put rules in code with expiry dates, and reconcile hand changes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who changes cloud network rules.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Only the network team | Small estates | Control; queue for every change |
> | Application teams in their spokes, with policy checks | Most estates | Speed with guardrails; policies to maintain |
> | Self-service through a platform API | Large platforms | Fastest; platform to build |

<a id="sec-device-automation"></a>

## 16.2 Automating Network Devices

Data centre, campus and store devices still need configuration. This section describes how they are automated. <a href="#fig-16-2">Figure 16.2</a> turns data and templates into configurations applied through APIs.



<a id="fig-16-2"></a>

![Device automation: data and templates produce configurations, which are applied through APIs and checked](../../assets/diagrams/rendered/ch16-devauto.png)

*Figure 16.2: Device automation: data and templates produce configurations, which are applied through APIs and checked*



<a id="sec_16_2_1"></a>

### 16.2.1 Configuration Templates

**Definition.** Configuration templates generate device configurations from data, one template per device role.

**Purpose.** They make devices of the same role identical.

**What it includes.** Templates per role, such as store router or leaf switch. Variables from the source of truth. Includes for shared parts. Rendered output reviewed in pull requests.

**Why it is needed.** Templates show what differs between sites. Differences outside the data are drift.

<a id="sec_16_2_2"></a>

### 16.2.2 Automation Tools for Devices

**Definition.** Automation tools for devices push configuration and collect state over device interfaces.

**Purpose.** They replace manual sessions on devices.

**What it includes.** Agentless tools over SSH and APIs. Python libraries for device access. Vendor modules. Inventories from the source of truth. Idempotent tasks.

**Why it is needed.** Scripts that send command lines are fragile. Prefer structured APIs where devices offer them.

<a id="sec_16_2_3"></a>

### 16.2.3 Controllers and Managed Platforms

**Definition.** Controllers and managed platforms configure many devices centrally, such as SD-WAN orchestrators and data centre fabric controllers.

**Purpose.** They reduce device-by-device work.

**What it includes.** Controller APIs for policies and templates. Configuration pushed by the controller. Code that drives the controller API. State read back.

**Why it is needed.** Changes made in a controller’s interface bypass code. Drive the controller from code, and alert on interface changes.

<a id="sec_16_2_4"></a>

### 16.2.4 Configuration Backups and Drift

**Definition.** Configuration backups store running configurations; drift detection compares them with the intended configuration.

**Purpose.** They support recovery and show unrecorded changes.

**What it includes.** Scheduled collection. Storage in version control. Differences against generated configuration. Alerts and reports. Restoration of a device from its intended configuration.

**Why it is needed.** A device changed by hand during an incident is a risk until the change is written back or removed.

<a id="sec_16_2_5"></a>

### 16.2.5 Zero-Touch Provisioning

**Definition.** Zero-touch provisioning configures new devices automatically when they first connect.

**Purpose.** It lets sites be installed without network engineers on site.

**What it includes.** Devices registered by serial number. Bootstrap configuration from a server or controller. Full configuration from templates. Checks before the device carries traffic.

**Why it is needed.** Store devices are often installed by contractors. Zero-touch provisioning makes installation a matter of plugging in.

**Example.** The retailer’s store routers were managed through the SD-WAN controller of its managed service provider. From year 2 the retailer drove the controller’s API from its own repository. The *Enterprise Cloud Strategy Handbook*, <a href="ch11-workloads-scheduling-and-autoscaling.md#sec-workloads-scheduling">Chapter 11</a> (Wide-Area Networking), describes the service.

<a id="tbl-16-1"></a>



Table 16.1: Market examples of device automation tools (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Device automation | <span data-product="ansible">Ansible</span>, <span data-product="nornir">Nornir</span>, <span data-product="napalm">NAPALM</span> | Style, language and device support |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The controller edited by hand. The provider’s engineers make urgent changes in the SD-WAN controller’s interface. The next run from code reverts them, and an outage repeats. Agree that all changes go through code, and alert on interface changes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how store and branch devices are configured.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By hand on each device | A few sites | Familiar; drift and slow changes |
> | Through a controller’s interface | Managed platforms | Central; changes outside code |
> | Through code that drives the controller or devices | Many sites | Reviewed and repeatable; automation to build |

<a id="sec-source-of-truth"></a>

## 16.3 Network Source of Truth

Automation needs data about what the network should be. This section describes the source of truth. <a href="#fig-16-3">Figure 16.3</a> shows the source of truth feeding automation, documentation and checks.



<a id="fig-16-3"></a>

![The source of truth feeds automation, documentation and checks](../../assets/diagrams/rendered/ch16-sot.png)

*Figure 16.3: The source of truth feeds automation, documentation and checks*



<a id="sec_16_3_1"></a>

### 16.3.1 What the Source of Truth Holds

**Definition.** A <span data-term="network-source-of-truth">network source of truth</span> is the authoritative record of the intended network: sites, devices, interfaces, addresses, circuits and their relationships.

**Purpose.** It gives automation correct data and people one place to look.

**What it includes.** Sites and racks. Devices and roles. Interfaces and cables. Prefixes, VLANs and addresses. Circuits and providers. Relationships between them.

**Why it is needed.** Without one source, each tool keeps its own copy, and they disagree.

<a id="sec_16_3_2"></a>

### 16.3.2 Loading and Keeping Data Accurate

**Definition.** Loading and keeping data accurate brings existing networks into the source of truth and keeps them matching.

**Purpose.** Automation based on wrong data makes wrong changes.

**What it includes.** Discovery from devices. Imports from spreadsheets. Reconciliation reports. Ownership of each data set. Changes only through reviewed processes.

**Why it is needed.** A source of truth that is 80 % right is dangerous for automation. Measure accuracy and fix it before generating configuration.

<a id="sec_16_3_3"></a>

### 16.3.3 Intended and Operational State

**Definition.** Intended state is what the source of truth says; operational state is what devices report.

**Purpose.** Comparing them shows drift and faults.

**What it includes.** Collection of operational state. Comparison per device and interface. Reports of differences. Alerts on critical differences such as wrong routes.

**Why it is needed.** Intended state alone cannot show a failed link. Keep both and compare.

<a id="sec_16_3_4"></a>

### 16.3.4 Integrations

**Definition.** Source of truth integrations connect it to automation, address management, monitoring and ticketing.

**Purpose.** They make the data useful everywhere.

**What it includes.** APIs for automation tools. Webhooks on changes. Monitoring targets from device lists. Links to the configuration management database. Single sign-on.

**Why it is needed.** A source of truth that nothing reads becomes another stale inventory.

<a id="sec_16_3_5"></a>

### 16.3.5 Data Changes as Code

**Definition.** Data changes as code proposes changes to the source of truth through reviewed requests.

**Purpose.** It gives network data the same review as code.

**What it includes.** Change files in repositories. Validation of data. Merge applies changes to the source of truth. History of who changed what.

**Why it is needed.** Editing the source of truth in its web interface without review bypasses checks. Use reviewed requests for production data.

**Example.** The retailer’s open-source source of truth, adopted in year 1, recorded every store device. By the end of year 2, 98 % of store devices matched their recorded intent. The *Enterprise Cloud Strategy Handbook*, <a href="ch13-extending-and-operating-clusters.md#sec-extending-clusters">Chapter 13</a> (Addressing, Naming and Network Standards), describes the programme.

<a id="tbl-16-2"></a>



Table 16.2: Market examples of network sources of truth (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Network source of truth | <span data-product="netbox">NetBox</span>, <span data-product="nautobot">Nautobot</span> | Data model, plugins and automation features |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Automation on wrong data. A team generates store configurations from a source of truth loaded from old spreadsheets. Twelve stores receive wrong VLANs and lose their payment terminals. Measure data accuracy and start with read-only checks.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how changes to the source of truth are made.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Web interface by engineers | Early adoption | Easy; no review |
> | Reviewed requests for production data | Most teams | Checked and traceable; process to run |
> | Generated from higher-level intent | Mature automation | Consistent; models to maintain |

<a id="sec-model-driven"></a>

## 16.4 Model-Driven Telemetry and Configuration

Modern devices expose structured interfaces. This section describes data models, protocols and streaming telemetry. <a href="#fig-16-4">Figure 16.4</a> shows data models, configuration protocols and streamed telemetry.



<a id="fig-16-4"></a>

![Model-driven management: data models define structure; protocols carry configuration and streamed telemetry](../../assets/diagrams/rendered/ch16-yang.png)

*Figure 16.4: Model-driven management: data models define structure; protocols carry configuration and streamed telemetry*



<a id="sec_16_4_1"></a>

### 16.4.1 Data Models

**Definition.** Network data models describe configuration and state of devices in structured form, written in the YANG language that <span data-source="rfc-7950">RFC 7950</span> defines.

**Purpose.** They let tools handle devices through data rather than text.

**What it includes.** Standard and vendor models. Vendor-neutral models such as <span data-source="openconfig">OpenConfig</span>. Configuration and operational state trees. Model versions.

**Why it is needed.** Vendor models differ even for the same feature. Vendor-neutral models reduce the differences where devices support them.

<a id="sec_16_4_2"></a>

### 16.4.2 NETCONF and RESTCONF

**Definition.** NETCONF and RESTCONF are protocols for reading and changing device configuration using data models, defined in <span data-source="rfc-6241">RFC 6241</span> and <span data-source="rfc-8040">RFC 8040</span>.

**Purpose.** They give transactions and structured data instead of command lines.

**What it includes.** Candidate and running configurations. Validation and commit. Rollback on error. Encoding in XML or JSON. Access over SSH or HTTPS.

**Why it is needed.** Transactions apply a change completely or not at all. Command-line scripts can leave devices half-changed.

<a id="sec_16_4_3"></a>

### 16.4.3 gNMI

**Definition.** gNMI is a protocol for configuration and streaming telemetry based on gRPC and data models, described in the <span data-source="openconfig">OpenConfig</span> specifications.

**Purpose.** It streams device state efficiently and supports configuration.

**What it includes.** Subscriptions to paths. Periodic and on-change streams. Configuration set and get operations. Collectors that store streams.

**Why it is needed.** Polling devices every five minutes misses short events. Streaming telemetry shows them.

<a id="sec_16_4_4"></a>

### 16.4.4 Streaming Telemetry

**Definition.** Streaming telemetry pushes device metrics and state changes to collectors continuously.

**Purpose.** It replaces slow polling with timely, detailed data.

**What it includes.** Interface counters, errors and drops. Routing and session state. Collectors and time-series storage. Alert rules. <a href="ch18-network-monitoring-and-troubleshooting.md#sec-network-troubleshooting">Chapter 18</a> covers network monitoring.

**Why it is needed.** Streaming every counter from every device floods storage. Subscribe to what is needed, at useful intervals.

<a id="sec_16_4_5"></a>

### 16.4.5 Adopting Model-Driven Interfaces

**Definition.** Adopting model-driven interfaces moves device management from command lines to data models step by step.

**Purpose.** It improves reliability without replacing every device.

**What it includes.** Inventories of device support. Read-only use first, for state and telemetry. Configuration of new device roles through models. Command lines kept for old devices.

**Why it is needed.** Old devices may never support models. Plan their replacement or keep them on careful templates.

**Example.** The retailer’s colocation fabrics streamed telemetry from year 2. Store routers stayed on the controller’s API, which exposed structured data.

> [!WARNING]
>
> ### Common Pitfall
>
> Half a change. A script sends 40 command lines to a router, and the session drops after line 22. The router runs a configuration nobody designed. Use transactional interfaces or controllers that apply changes whole.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how device state is collected.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Polling with standard protocols | Older devices | Widely supported; slow and coarse |
> | Streaming telemetry | Data centre and core devices | Timely and detailed; collectors to run |
> | Controller APIs | Managed platforms | Simple; limited to what the controller exposes |

<a id="sec-testing-network-changes"></a>

## 16.5 Testing Network Changes

Network changes are tested like other code. This section describes models, labs and rollout in waves. <a href="#fig-16-5">Figure 16.5</a> tests a change with data checks, model analysis, lab and waves.



<a id="fig-16-5"></a>

![Testing a network change: data checks, model analysis, lab and waves](../../assets/diagrams/rendered/ch16-nettest.png)

*Figure 16.5: Testing a network change: data checks, model analysis, lab and waves*



<a id="sec_16_5_1"></a>

### 16.5.1 Validation of Data and Syntax

**Definition.** Validation of data and syntax checks that network data is complete and that generated configurations parse.

**Purpose.** It catches simple errors before anyone reviews them.

**What it includes.** Schemas for source of truth data. Unique addresses and VLANs. Rendering of templates. Device parsers. Linting of rules.

**Why it is needed.** Most network mistakes are typos in data. Automated checks find them in seconds.

<a id="sec_16_5_2"></a>

### 16.5.2 Model-Based Analysis

**Definition.** Model-based analysis builds a model of the network from configurations and checks questions such as reachability and policy.

**Purpose.** It shows the effect of a change on the whole network without touching devices.

**What it includes.** Parsing of all configurations. Reachability queries. Checks of firewall policies. Differences before and after a change. Tests in pipelines.

**Why it is needed.** A change that looks local may change paths elsewhere. Model analysis shows what else moves.

<a id="sec_16_5_3"></a>

### 16.5.3 Virtual Labs

**Definition.** Virtual labs run network operating system images in containers or virtual machines to test changes on realistic devices.

**Purpose.** They test configuration on real software before production.

**What it includes.** Topologies defined as code. Device images from vendors. Test traffic. Labs built in pipelines. Limits of images versus hardware.

**Why it is needed.** Lab images do not reproduce every hardware behaviour. Combine labs with waves.

<a id="sec_16_5_4"></a>

### 16.5.4 Rollout in Waves

**Definition.** Rollout in waves applies network changes to a few sites first, then more, with checks between waves.

**Purpose.** It limits the effect of a bad change.

**What it includes.** Pilot sites. Waves by country or region. Health checks such as payment success and tunnel state. Automatic pause on failure. Rollback by reapplying the previous configuration.

**Why it is needed.** A template change applied to all sites at once turns one mistake into a nationwide outage.

<a id="sec_16_5_5"></a>

### 16.5.5 Post-Change Verification

**Definition.** Post-change verification checks after each change that the network behaves as intended.

**Purpose.** It confirms success and catches silent failures.

**What it includes.** Operational state compared with intent. Reachability tests. Business checks. Monitoring for new alerts. Evidence attached to the change.

**Why it is needed.** A change that applied without errors can still break traffic. Verify behaviour, not just success messages.

**Example.** From year 2 the retailer’s network pipeline rendered configurations, ran model analysis and tested store templates in a virtual lab. Store changes went out in waves.

<a id="tbl-16-3"></a>



Table 16.3: Market examples of network model analysis and virtual labs (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Network model analysis | <span data-product="batfish">Batfish</span> | Vendors parsed and questions supported |
| Virtual network labs | <span data-product="containerlab">Containerlab</span> | Device images and topologies supported |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The lab that had the wrong model. A change passes in the lab, but some stores run a different router model with another software version. Those stores fail in the first wave. Keep lab images matching every model in the field.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how far network changes are tested before production.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Review only | Rare, simple changes | Low effort; errors reach production |
> | Data checks and model analysis | Most changes | Fast and broad; no device behaviour |
> | Model analysis, labs and waves | Templates for many sites | Strong safety; pipeline to maintain |

<a id="sec-store-network-prs"></a>

## 16.6 Worked Example — Store Network Changes through Pull Requests

**Context and constraints.** In year 1, store network changes went through tickets to the managed service provider. A change took six working days on average. About 8 % of changes needed a second attempt. By month 14, electronic shelf labels and new store devices needed about 60 changes a month.

**Approach.** The network team moved store intent into the source of truth and templates in a repository. A pull request changed data or a template. The pipeline validated data, rendered configuration, ran model analysis and tested in a virtual lab. On merge, it drove the provider’s controller API in waves.

<a id="tbl-16-4"></a>



Table 16.4: Store network changes in year 1 and year 3

| Measure | Year 1 (tickets) | Year 3 (pull requests) |
|:---|:---|:---|
| Average lead time for a store change | 6 working days | 1 working day |
| Changes needing a second attempt | About 8 % | About 2 % |
| Changes per month | About 60 (month 14) | About 90 |
| Stores matching intended configuration | Not measured | About 99 % |



**Decisions.** The provider kept operating the platform and its controller. The retailer owned intent, templates and the pipeline. Changes in the controller’s interface raised alerts and had to be written back within two days. <a href="#fig-16-6">Figure 16.6</a> shows the store change flow and the wave check that stopped a bad template.



<a id="fig-16-6"></a>

![Store change flow after the move; dashed: the wave check that stopped a bad template](../../assets/diagrams/rendered/ch16-storepr.png)

*Figure 16.6: Store change flow after the move; dashed: the wave check that stopped a bad template*



**Failure scenario.** In month 20, a template change raised the priority of label traffic. It passed in the lab. In wave 1, payment latency rose in three of ten pilot stores, which used an older router model whose queues behaved differently. The pipeline paused, and the change was rolled back in 12 minutes.

**Outcome.** The lab gained the older router model, and payment latency became a wave health check. Store changes now took a working day, and the provider’s team spent its time on faults rather than tickets.

> [!NOTE]
>
> ### Review Checklist — Networks as Code
>
> - □ Cloud networks, routes and firewall rules are in code with owners.
> - □ Address ranges are allocated from one system by pipelines.
> - □ Device configurations are generated from a source of truth and templates.
> - □ Controllers are driven from code, and changes made in their interfaces raise alerts.
> - □ The source of truth is measured for accuracy and changed through reviewed requests.
> - □ Model-driven interfaces and streaming telemetry are used where devices support them.
> - □ Network changes pass data checks, model analysis and labs before production.
> - □ Changes to many sites roll out in waves with health checks.

<a id="sec_16_7"></a>

## 16.7 Chapter Review

<a id="sec_16_7_1"></a>

### 16.7.1 Key Takeaways

- Networks as code keeps intended networks in data and templates and applies them through APIs.
- Cloud networks belong in modules and pipelines; ownership is split by layer.
- Devices and controllers are driven from a source of truth that must be accurate.
- Model-driven interfaces and streaming telemetry replace command lines and slow polling.
- Network changes are tested with models and labs, then rolled out in waves.

<a id="sec_16_7_2"></a>

### 16.7.2 Review Questions

1.  How long does a store or branch network change take in your estate?
2.  How accurate is your network source of truth, and how do you know?
3.  Which network changes are still made by hand in consoles or controllers?
4.  Can you show the effect of a routing change before you apply it?
5.  Which device models are missing from your test lab?

<a id="sec_16_8"></a>

## 16.8 Further Reading

- *Enterprise Cloud Strategy Handbook*, Chapter 13 (Addressing, Naming and Network Standards): standards and the source of truth.
- *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture): security rules for network changes.
- <span data-source="rfc-6241">RFC 6241</span>: NETCONF.
- <span data-source="openconfig">OpenConfig</span>: vendor-neutral models and gNMI.

---

← [15. Linux and Container Networking](ch15-linux-and-container-networking.md) · [Contents](../../README.md) · [17. DNS, Proxies, VPNs and Certificates in Practice](ch17-dns-proxies-vpns-and-certificates.md) →
