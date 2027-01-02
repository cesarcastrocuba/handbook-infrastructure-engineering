← [16. Networks as Code](ch16-networks-as-code.md) · [Contents](../../README.md) · [18. Network Monitoring and Troubleshooting](ch18-network-monitoring-and-troubleshooting.md) →

<a id="sec-dns-proxies-vpns-certs"></a>

# 17. DNS, Proxies, VPNs and Certificates in Practice

A handful of services sit on nearly every path: DNS, proxies and load balancers, VPN tunnels and the certificates that secure them. They fail quietly and widely. An expired certificate or a wrong DNS answer can stop a whole estate. This chapter covers running DNS, operating reverse proxies and load balancers, and building VPNs with IPsec and WireGuard. It then covers certificates with ACME and internal public key infrastructure. It closes with how the retailer made its certificates renew themselves.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Certificate expiry has caused an outage in the last year.
> - Nobody can list all certificates, who issued them and when they expire.
> - DNS changes are made by hand in several consoles.
> - Proxy and load balancer settings differ between environments.
> - VPN tunnels drop and recover without anyone knowing why.

> [!TIP]
>
> ### Key Takeaway
>
> DNS, proxies, VPNs and certificates are tier 0 services: everything depends on them. Run DNS as code with redundancy and monitoring. Manage proxies and load balancers as code, with timeouts and health checks set deliberately. Build tunnels with standard protocols and monitor them. Automate certificates end to end with ACME and an internal authority, so that short lifetimes become normal.

<a id="sec-running-dns"></a>

## 17.1 Running DNS

DNS answers every name lookup. This section describes how engineers run it. <a href="#fig-17-1">Figure 17.1</a> follows a name lookup through resolvers to authoritative servers or private zones.



<a id="fig-17-1"></a>

![Name resolution: clients ask resolvers, which ask authoritative servers or forward to private zones](../../assets/diagrams/rendered/ch17-dns.png)

*Figure 17.1: Name resolution: clients ask resolvers, which ask authoritative servers or forward to private zones*



<a id="sec_17_1_1"></a>

### 17.1.1 Resolvers and Authoritative Servers

**Definition.** A DNS resolver looks up names for clients and caches answers; an authoritative server holds the records of a zone, as <span data-source="rfc-1034">RFC 1034</span> describes.

**Purpose.** Knowing which role fails tells engineers where to look.

**What it includes.** Recursive resolvers with caches. Authoritative servers for public and private zones. Forwarders between networks. Cloud resolvers in each virtual network. Node-local caches in clusters.

**Why it is needed.** A slow resolver slows every connection. Measure resolver latency alongside application latency.

<a id="sec_17_1_2"></a>

### 17.1.2 Zones and Records as Code

**Definition.** Zones and records as code keep DNS records in files that pipelines apply to DNS services.

**Purpose.** They make DNS changes reviewed, tested and reversible.

**What it includes.** Record files per zone. Providers for public and private DNS. Validation of names and targets. Plans before apply. Records created by controllers for cluster services.

**Why it is needed.** DNS changed by hand in consoles cannot be reviewed or reverted easily. Keep records in code.

<a id="sec_17_1_3"></a>

### 17.1.3 Time to Live and Caching

**Definition.** Time to live is how long resolvers may cache a record before asking again.

**Purpose.** It decides how fast changes take effect and how much load reaches servers.

**What it includes.** Short values for records that fail over. Longer values for stable records. Negative caching of missing names. Clients that ignore time to live.

**Why it is needed.** A record with a one-day time to live cannot be failed over in minutes. Lower it before a planned change.

<a id="sec_17_1_4"></a>

### 17.1.4 Hybrid and Private Resolution

**Definition.** Hybrid resolution lets names in clouds, data centres and stores resolve from each other through forwarding rules.

**Purpose.** It makes private names work across environments.

**What it includes.** Inbound and outbound resolver endpoints. Forwarding rules per zone. Private zones linked to networks. Conditional forwarding on premises. Tests from each environment.

**Why it is needed.** A private zone linked to one region’s network fails in the other region. <a href="ch11-workloads-scheduling-and-autoscaling.md#sec-workloads-scheduling">Chapter 11</a> of the *Cloud and Network Architecture Handbook* describes such a failure.

<a id="sec_17_1_5"></a>

### 17.1.5 DNS Security and Monitoring

**Definition.** DNS security and monitoring protect records from tampering and show how DNS behaves.

**Purpose.** DNS problems affect everything, so they must be seen first.

**What it includes.** Signed zones with DNSSEC, as <span data-source="rfc-9364">RFC 9364</span> describes. Registrar locks. Query logs. Latency and error rates. Protective resolvers that block known bad domains.

**Why it is needed.** A hijacked domain redirects customers anywhere. Lock registrars and monitor public records.

**Example.** The retailer’s public and private zones were in code from year 2. Private zones were created per environment by pipeline, as the *Cloud and Network Architecture Handbook*, <a href="ch13-extending-and-operating-clusters.md#sec-extending-clusters">Chapter 13</a> (DNS, CDN and Edge Delivery), describes.

<a id="tbl-17-1"></a>



Table 17.1: Market examples of DNS servers and cloud DNS (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| DNS servers | <span data-product="bind9">BIND 9</span>, <span data-product="coredns">CoreDNS</span>, <span data-product="unbound">Unbound</span>, <span data-product="powerdns">PowerDNS</span> | Roles, features and extension model |
| Cloud DNS | <span data-product="amazon-route-53">Amazon Route 53</span>, <span data-product="azure-dns">Azure DNS</span>, Google <span data-product="google-cloud-dns">Cloud DNS</span> | Routing policies and hybrid resolution |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The one-day record. A team plans a migration and forgets the time to live of a key record is one day. After the switch, half the clients use the old address until the next day. Lower time to live days before a change.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where internal DNS runs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cloud resolvers and private zones | Cloud-first estates | Managed; hybrid forwarding to design |
> | Own DNS servers everywhere | Data-centre-heavy estates | Full control; servers to run |
> | Both, with forwarding rules | Hybrid estates | Fits each side; rules to keep correct |

<a id="sec-proxies"></a>

## 17.2 Reverse Proxies and Load Balancers

Most requests pass through a proxy or load balancer. This section describes how engineers operate them. <a href="#fig-17-2">Figure 17.2</a> shows what the reverse proxy does in front of the services.



<a id="fig-17-2"></a>

![A reverse proxy in front of services: TLS, routing, health checks and limits](../../assets/diagrams/rendered/ch17-proxy.png)

*Figure 17.2: A reverse proxy in front of services: TLS, routing, health checks and limits*



<a id="sec_17_2_1"></a>

### 17.2.1 Reverse Proxies

**Definition.** A reverse proxy receives client requests and forwards them to backend servers, often terminating TLS and routing by host or path.

**Purpose.** It gives services one entry point with shared features.

**What it includes.** TLS termination. Routing rules. Header handling. Retries and timeouts. Rate limits. Access logs.

**Why it is needed.** A proxy is shared by many services. A bad rule for one can break all of them.

<a id="sec_17_2_2"></a>

### 17.2.2 Load Balancer Operations

**Definition.** Load balancer operations are the settings and routines that keep load balancers sending traffic only to healthy backends.

**Purpose.** They make failures of single backends invisible to users.

**What it includes.** Health check paths and intervals. Draining on removal. Balancing algorithms. Connection limits. Cross-zone settings. Logs and metrics.

**Why it is needed.** Health checks that only test that a port is open send traffic to broken backends. Check a meaningful endpoint.

<a id="sec_17_2_3"></a>

### 17.2.3 Timeouts and Retries

**Definition.** Timeouts and retries set how long proxies wait and whether they try again.

**Purpose.** They decide whether slow backends cause slow users or cascading failures.

**What it includes.** Connect, read and idle timeouts. Retry budgets. Retries only for safe requests. Alignment with client and backend timeouts.

**Why it is needed.** Retries at every layer multiply load during an incident. Limit retries and keep them at one layer.

<a id="sec_17_2_4"></a>

### 17.2.4 Proxy Configuration as Code

**Definition.** Proxy configuration as code keeps routes, limits and certificates for proxies in reviewed files or Kubernetes resources.

**Purpose.** It makes proxy changes safe and repeatable.

**What it includes.** Gateway API resources in clusters. Configuration files for standalone proxies. Validation before reload. Canary changes. Rollback.

**Why it is needed.** A configuration that fails to load can take a proxy down. Validate before reload and keep the previous version.

<a id="sec_17_2_5"></a>

### 17.2.5 Client Addresses and Headers

**Definition.** Client address handling passes the original client address through proxies to backends.

**Purpose.** Logs, limits and security rules need the real client address.

**What it includes.** Forwarded headers. Proxy protocol. Trusted proxy lists. Removal of headers set by clients.

**Why it is needed.** Backends that trust any forwarded header can be fooled by clients. Accept such headers only from known proxies.

**Example.** The retailer’s shared clusters moved from an ingress controller to the Gateway API in year 2. The platform team owned the gateways; eight service teams owned their routes.

<a id="tbl-17-2"></a>



Table 17.2: Market examples of reverse proxies and load balancers (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Reverse proxies and load balancers | <span data-product="envoy">Envoy</span>, <span data-product="haproxy">HAProxy</span>, <span data-product="nginx">NGINX</span>, <span data-product="traefik">Traefik Proxy</span> | Configuration model, dynamic updates and features |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Retries everywhere. The client, the gateway and the service mesh each retry three times. A slow database receives 27 times the load during a brownout and fails completely. Retry at one layer with a budget.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what health checks test.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Port open | Simple services | Cheap; misses broken applications |
> | Application health endpoint | Most services | Finds broken instances; endpoint to maintain |
> | Endpoint including key dependencies | Rarely, with care | Catches more; can remove all backends at once |

<a id="sec-vpns"></a>

## 17.3 VPNs with IPsec and WireGuard

Tunnels connect sites, clouds and administrators. This section describes how they are built and run. <a href="#fig-17-3">Figure 17.3</a> shows the tunnels from stores to hubs and from hubs to the cloud.



<a id="fig-17-3"></a>

![Site tunnels from stores to hubs, and between hubs and the cloud](../../assets/diagrams/rendered/ch17-tunnels.png)

*Figure 17.3: Site tunnels from stores to hubs, and between hubs and the cloud*



<a id="sec_17_3_1"></a>

### 17.3.1 IPsec

**Definition.** IPsec is a set of protocols that authenticate and encrypt IP packets, with keys negotiated by IKEv2, as <span data-source="rfc-4301">RFC 4301</span> and <span data-source="rfc-7296">RFC 7296</span> define.

**Purpose.** It is the standard for site-to-site tunnels between devices and clouds.

**What it includes.** Tunnel mode for sites. IKEv2 negotiation. Pre-shared keys or certificates. Cipher suites. Route-based or policy-based tunnels. Cloud VPN gateways.

**Why it is needed.** Mismatched settings between two vendors are the most common IPsec failure. Use agreed profiles and test both ends.

<a id="sec_17_3_2"></a>

### 17.3.2 WireGuard

**Definition.** WireGuard is a modern VPN protocol with a small code base, fixed modern cryptography and public-key peers, described in <span data-source="donenfeld-2017-wireguard">Donenfeld (2017)</span>.

**Purpose.** It provides simple, fast tunnels between hosts and sites.

**What it includes.** Peers identified by public keys. Allowed address lists per peer. UDP transport. Built into the Linux kernel. Used by mesh VPNs and some network plugins.

**Why it is needed.** WireGuard has no built-in key distribution. Something must manage and rotate peer keys.

<a id="sec_17_3_3"></a>

### 17.3.3 Tunnel Routing and Redundancy

**Definition.** Tunnel routing and redundancy decide which paths tunnels carry and how they fail over.

**Purpose.** They keep connectivity when a tunnel or link fails.

**What it includes.** BGP over tunnels. Two tunnels to different endpoints. Preferences between primary and backup. Failure detection. Tests of failover.

**Why it is needed.** Two tunnels to the same gateway fail together. Spread endpoints across devices and locations.

<a id="sec_17_3_4"></a>

### 17.3.4 Tunnel Operations

**Definition.** Tunnel operations are the monitoring, key rotation and troubleshooting of VPN tunnels.

**Purpose.** They keep tunnels up and secure over time.

**What it includes.** Tunnel state and traffic metrics. Alerts on flapping. Key and certificate rotation. Logs of negotiation failures. Path MTU settings from <a href="ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">Chapter 14</a>.

**Why it is needed.** A tunnel that drops every hour and recovers looks healthy in daily checks. Alert on flaps, not only on long outages.

<a id="sec_17_3_5"></a>

### 17.3.5 Remote Access for Administrators

**Definition.** Remote access for administrators connects engineers to management networks.

**Purpose.** It must be strong because it reaches the most sensitive systems.

**What it includes.** Zero trust access for most users. VPNs for special cases. Privileged access tools with recording. Multi-factor authentication. Short-lived access.

**Why it is needed.** A standing VPN for administrators is a broad path into the estate. Replace it with brokered, recorded access, as <a href="ch02-linux-and-cloud-administration.md#sec-linux-cloud-admin">Chapter 2</a> describes.

**Example.** Stores on the new wide-area network used IPsec tunnels over fibre and 5G to the network hubs. By month 24 the hubs sat in two colocation sites. VPN tunnels to the cloud backed up the interconnects.

<a id="tbl-17-3"></a>



Table 17.3: Market examples of VPN software (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| VPN software | <span data-product="strongswan">strongSwan</span>, <span data-product="wireguard">WireGuard</span> | Protocol, configuration and platform support |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The flapping tunnel. A cloud VPN tunnel renegotiates every 55 minutes because lifetimes differ between ends. Each time, partner file transfers fail. Align lifetimes and alert on renegotiation failures.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how tunnel keys are managed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pre-shared keys | A few static tunnels | Simple; rotation by hand |
> | Certificates from an internal authority | Many site tunnels | Rotatable and revocable; authority needed |
> | Managed overlay with automatic keys | Host and tool tunnels | Little work; product dependence |

<a id="sec-certificates-acme"></a>

## 17.4 Certificates and ACME

Certificates expire. This section describes how to stop that from causing outages. <a href="#fig-17-4">Figure 17.4</a> follows a certificate from proof of control to renewal before expiry.



<a id="fig-17-4"></a>

![ACME automation: a client proves control of a name, gets a certificate and renews it before expiry](../../assets/diagrams/rendered/ch17-acme.png)

*Figure 17.4: ACME automation: a client proves control of a name, gets a certificate and renews it before expiry*



<a id="sec_17_4_1"></a>

### 17.4.1 Certificate Lifetimes

**Definition.** Certificate lifetimes are the validity periods of certificates, which public authorities are shortening step by step.

**Purpose.** Shorter lifetimes reduce the damage of stolen keys but make manual renewal impossible.

**What it includes.** Public TLS lifetimes set by <span data-source="cabforum-sc081">CA/Browser Forum ballot SC-081</span>. At most 200 days from March 2026, 100 days from March 2027 and 47 days from March 2029. Shorter reuse of validation data. Internal lifetimes set by policy.

**Why it is needed.** At 47 days, a certificate renewed by hand would need attention about eight times a year. Only automation scales.

<a id="sec_17_4_2"></a>

### 17.4.2 ACME

**Definition.** <span data-term="acme">ACME</span> is the protocol that automates issuing and renewing certificates by proving control of names, as <span data-source="rfc-8555">RFC 8555</span> defines.

**Purpose.** It lets certificates renew without people.

**What it includes.** Accounts with authorities. HTTP and DNS challenges. Orders and finalization. Renewal before expiry. Support by public and internal authorities.

**Why it is needed.** DNS challenges need rights to change DNS records. Limit those rights to the names each client needs.

<a id="sec_17_4_3"></a>

### 17.4.3 Certificate Operators and Agents

**Definition.** Certificate operators and agents run ACME or other issuance on behalf of services in clusters and on servers.

**Purpose.** They put certificates where services need them and renew them.

**What it includes.** Kubernetes operators with issuers. Agents on servers. Integration with proxies and load balancers. Secrets updated on renewal. Reload of services.

**Why it is needed.** A renewed certificate that a service never reloads still expires in use. Test reload as well as renewal.

<a id="sec_17_4_4"></a>

### 17.4.4 Certificate Inventory

**Definition.** A certificate inventory lists every certificate in use with its names, issuer, owner, location and expiry.

**Purpose.** It shows what can expire and who must act.

**What it includes.** Discovery by scanning endpoints. Records from authorities. Owners per certificate. Expiry alerts. Status of automation.

**Why it is needed.** Certificates on appliances, partner links and load balancers are often missed. Scan endpoints, not just authorities.

<a id="sec_17_4_5"></a>

### 17.4.5 Expiry Monitoring

**Definition.** Expiry monitoring checks certificates in use and alerts well before they expire.

**Purpose.** It catches failed automation in time.

**What it includes.** Probes on endpoints. Alerts at 30, 14 and 7 days. Alerts on renewal failures. Dashboards of upcoming expiries.

**Why it is needed.** Monitoring the authority’s records misses certificates installed by hand. Probe what clients actually see.

**Example.** In the year to month 14 the retailer had two outages caused by expired certificates. One delayed the first regional failover test, as the *Enterprise Cloud Strategy Handbook*, Chapter 19 (Infrastructure Resilience Strategy), records.

<a id="tbl-17-4"></a>



Table 17.4: Market examples of certificate automation tools (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Certificate automation | <span data-product="cert-manager">cert-manager</span>, <span data-product="certbot">Certbot</span> | Platform, issuers and integrations |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Renewed but not reloaded. An agent renews a certificate on time, but the proxy only reads certificates at start. The old certificate expires in memory, and the site fails at night. Test reload, and probe the certificate clients see.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how public certificates are obtained.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Bought and installed by hand | A few legacy systems | Familiar; fails at short lifetimes |
> | ACME from a public authority | Most public endpoints | Automatic and cheap; challenges to set up |
> | Managed certificates from the cloud or edge provider | Endpoints on that provider | No work; tied to the provider |

<a id="sec-internal-pki"></a>

## 17.5 Internal Public Key Infrastructure

Internal services need certificates too. This section describes how organizations run their own authorities. <a href="#fig-17-5">Figure 17.5</a> shows the offline root, the issuing authorities and automated issuance.



<a id="fig-17-5"></a>

![An internal PKI: offline root, online issuing authorities, automated issuance to services](../../assets/diagrams/rendered/ch17-pki.png)

*Figure 17.5: An internal PKI: offline root, online issuing authorities, automated issuance to services*



<a id="sec_17_5_1"></a>

### 17.5.1 Root and Issuing Authorities

**Definition.** An internal public key infrastructure is a hierarchy of certificate authorities that issues certificates for internal use. An offline root sits above online issuing authorities.

**Purpose.** It gives internal services trusted certificates under the organization’s control.

**What it includes.** An offline root kept in a hardware security module. Issuing authorities per environment or purpose. Policies for names and lifetimes. Revocation. Ceremonies for root operations.

**Why it is needed.** An online root that is compromised compromises everything. Keep the root offline and use it rarely.

<a id="sec_17_5_2"></a>

### 17.5.2 Issuance Automation

**Definition.** Issuance automation lets services obtain internal certificates through ACME or APIs without tickets.

**Purpose.** It makes short internal lifetimes practical.

**What it includes.** ACME endpoints on internal authorities. API issuance with workload identity. Operators in clusters. Mesh certificate authorities. Approval rules for sensitive names.

**Why it is needed.** Internal certificates requested by ticket take days and last years. Automated ones take seconds and last weeks.

<a id="sec_17_5_3"></a>

### 17.5.3 Trust Distribution

**Definition.** Trust distribution places the internal root certificate in the trust stores of every client that must trust internal certificates.

**Purpose.** Without it, clients reject internal certificates.

**What it includes.** Root certificates in base images. Trust stores of language runtimes. Device management for laptops and handhelds. Partner systems that need the root. Plans for root rotation.

**Why it is needed.** Language runtimes often keep their own trust stores. Add the root there too, or services fail to connect.

<a id="sec_17_5_4"></a>

### 17.5.4 Revocation and Short Lifetimes

**Definition.** Revocation marks certificates as no longer valid before they expire; short lifetimes limit how long a stolen certificate is useful.

**Purpose.** They limit damage from stolen keys.

**What it includes.** Revocation lists and online status checks. Lifetimes of days or weeks. Automatic replacement. Incident procedures for compromised keys.

**Why it is needed.** Many clients do not check revocation. Short lifetimes are often the more reliable control.

<a id="sec_17_5_5"></a>

### 17.5.5 Keys and Hardware Security Modules

**Definition.** Hardware security modules protect the private keys of certificate authorities in tamper-resistant hardware.

**Purpose.** They keep authority keys from being copied.

**What it includes.** Cloud or on-premises modules. Key ceremonies with witnesses. Backups of keys under split control. Access logs. <a href="ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">Chapter 22</a> covers keys and secrets in depth.

**Why it is needed.** An authority key stored as a file can be copied without trace. Keep it in hardware.

**Example.** The retailer ran an internal authority from year 2 with an offline root and issuing authorities per environment. Internal certificates lasted 90 days, and the mesh issued its own workload certificates for 24 hours.

<a id="tbl-17-5"></a>



Table 17.5: Market examples of internal certificate authorities (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Internal certificate authorities | <span data-product="step-ca">step-ca</span>, <span data-product="hashicorp-vault">HashiCorp Vault</span>, <span data-product="openbao">OpenBao</span> | Protocols, integrations and licences |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The root nobody could find. A ten-year internal root nears expiry. Nobody knows where its key is or which systems trust it. Record root locations, holders and trust stores, and plan rotation years ahead.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where internal certificates come from.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Self-signed per service | Tests only | No setup; no trust and no control |
> | Internal authority with automation | Most estates | Trusted and short-lived; authority to run |
> | Managed private authority from a provider | Cloud-centred estates | Less operation; cost and provider dependence |

<a id="sec-self-renewing-certificates"></a>

## 17.6 Worked Example — Certificates That Renew Themselves

**Context and constraints.** After the month-14 failover test, the platform and network teams inventoried certificates. Endpoint scans and authority records found about 1,400 certificates. About 35 % were renewed by hand, many with one-year lifetimes. Public lifetimes had fallen to 200 days in March 2026 and were due to fall to 100 days in March 2027.

**Approach.** The teams set a target: every certificate automated, with expiry alerts as a safety net. Public endpoints moved to ACME, through the edge provider or a certificate operator. Internal services moved to the internal authority with ACME and 90-day lifetimes. Appliances without automation were listed for replacement.

<a id="tbl-17-6"></a>



Table 17.6: The retailer’s certificates in month 14 and month 30

| Measure                           | Month 14     | Month 30               |
|:----------------------------------|:-------------|:-----------------------|
| Certificates in inventory         | About 1,400  | About 1,650            |
| Renewed by hand                   | About 35 %   | About 4 % (appliances) |
| Average lifetime, internal        | About 1 year | 90 days                |
| Expiry incidents in the past year | 2            | 0                      |



**Decisions.** Each certificate received an owner in the inventory. Expiry probes ran from both EU regions. Renewal tests included a reload check for every proxy type. <a href="#fig-17-6">Figure 17.6</a> shows certificate automation after the inventory and the partner path that broke.



<a id="fig-17-6"></a>

![Certificate automation after the inventory; dashed: the partner path that broke on rotation](../../assets/diagrams/rendered/ch17-certs.png)

*Figure 17.6: Certificate automation after the inventory; dashed: the partner path that broke on rotation*



**Failure scenario.** In month 21 the internal authority rotated an issuing certificate. A payment partner had pinned the old intermediate certificate on its side. Its file exchange with the retailer failed for three hours until the partner updated its trust.

**Outcome.** Partners now received new chains 60 days before rotations, with a test endpoint. Certificate expiry caused no outages in year 3. The month-20 failover test had no certificate delays; the *Cloud and Network Architecture Handbook*, <a href="ch16-networks-as-code.md#sec-networks-as-code">Chapter 16</a> (Disaster Recovery and Multi-Region Architecture), gives its timings.

> [!NOTE]
>
> ### Review Checklist — DNS, Proxies, VPNs and Certificates in Practice
>
> - □ DNS zones and records are in code, with redundancy and monitoring.
> - □ Time to live values allow planned failovers.
> - □ Proxy and load balancer configuration is in code and validated before reload.
> - □ Health checks test application health, and retries happen at one layer.
> - □ Tunnels use agreed profiles, redundant endpoints and alerts on flaps.
> - □ Every certificate is in an inventory with an owner and expiry probes.
> - □ Public and internal certificates renew automatically, and services reload them.
> - □ The internal root is offline in hardware, with trust distribution and rotation planned.

<a id="sec_17_7"></a>

## 17.7 Chapter Review

<a id="sec_17_7_1"></a>

### 17.7.1 Key Takeaways

- DNS, proxies, VPNs and certificates are tier 0: run them as code with monitoring.
- Time to live, timeouts and retries decide how failures and changes behave.
- IPsec and WireGuard tunnels need aligned settings, redundancy and flap alerts.
- Certificate lifetimes are shrinking; only ACME and automation keep up.
- An internal authority with an offline root makes short internal lifetimes practical.

<a id="sec_17_7_2"></a>

### 17.7.2 Review Questions

1.  How many certificates does your estate use, and how many renew by hand?
2.  What is the time to live of the records you would change in a failover?
3.  Where do retries happen on your busiest request path?
4.  Which tunnels flapped last month?
5.  Where is your internal root key, and who can use it?

<a id="sec_17_8"></a>

## 17.8 Further Reading

- *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture): network security controls including TLS and VPNs.
- *Cloud and Network Architecture Handbook*, Chapter 13 (DNS, CDN and Edge Delivery): DNS and edge design.
- <span data-source="rfc-8555">RFC 8555</span>: the ACME protocol.
- <span data-source="cabforum-sc081">CA/Browser Forum ballot SC-081</span>: the schedule for shorter certificate lifetimes.

---

← [16. Networks as Code](ch16-networks-as-code.md) · [Contents](../../README.md) · [18. Network Monitoring and Troubleshooting](ch18-network-monitoring-and-troubleshooting.md) →
