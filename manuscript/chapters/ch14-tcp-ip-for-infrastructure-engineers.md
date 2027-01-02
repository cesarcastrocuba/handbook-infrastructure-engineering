← [13. Extending and Operating Clusters](ch13-extending-and-operating-clusters.md) · [Contents](../../README.md) · [15. Linux and Container Networking](ch15-linux-and-container-networking.md) →

<a id="sec-tcp-ip"></a>

# 14. TCP/IP for Infrastructure Engineers

Clouds, clusters and stores all run on the same protocols. A connection hangs, a page loads halfway or a tunnel drops large files. The cause is usually in how packets are addressed, sized, transported or encrypted. This chapter covers addresses and routes, the transport protocols, packet size and address translation, and TLS on the wire. It then covers routing protocols as engineers meet them. It closes with packets that were too large for the retailer’s backup store links.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Small requests work but large transfers hang.
> - Connections drop after a fixed idle time and nobody knows why.
> - Engineers cannot say which hop changes an address or a port.
> - TLS errors appear only for some clients or some paths.
> - Route changes in one place cause outages somewhere else.

> [!TIP]
>
> ### Key Takeaway
>
> Every packet carries addresses, is forwarded hop by hop by routing tables and is carried by TCP, UDP or QUIC. Packets have a maximum size; tunnels and links reduce it, and broken signalling turns that into hangs. Address translation changes addresses and keeps state that can run out. TLS adds handshakes and certificates on top. Routing protocols decide which paths exist.

<a id="sec-addresses-routes"></a>

## 14.1 Addresses, Routes and Packets

Every packet is addressed and forwarded hop by hop. This section describes addresses, routing tables and how packets move. <a href="#fig-14-1">Figure 14.1</a> follows a packet from a store to a cloud service hop by hop.



<a id="fig-14-1"></a>

![A packet from a store to a cloud service, hop by hop, each hop choosing the next by its routing table](../../assets/diagrams/rendered/ch14-hops.png)

*Figure 14.1: A packet from a store to a cloud service, hop by hop, each hop choosing the next by its routing table*



<a id="sec_14_1_1"></a>

### 14.1.1 IPv4 and IPv6 Addresses

**Definition.** An IP address identifies a network interface; IPv4 uses 32-bit addresses and IPv6 128-bit addresses, as <span data-source="rfc-791">RFC 791</span> and <span data-source="rfc-8200">RFC 8200</span> define.

**Purpose.** Addresses let packets find their destination across networks.

**What it includes.** Prefixes and prefix lengths. Private ranges from <span data-source="rfc-1918">RFC 1918</span>. IPv6 global and unique local addresses. Dual-stack hosts. Link-local addresses.

**Why it is needed.** Overlapping private ranges make networks impossible to join without translation. The address plan in the *Cloud and Network Architecture Handbook*, <a href="ch10-kubernetes-internals.md#sec-k8s-internals">Chapter 10</a> (Virtual and Data Centre Network Design), prevents that.

<a id="sec_14_1_2"></a>

### 14.1.2 Subnets and Prefixes

**Definition.** A subnet is a range of addresses sharing a prefix, written in classless notation such as 10.20.0.0/23.

**Purpose.** Subnets group hosts and decide what is local and what must be routed.

**What it includes.** Prefix length and size. Network and broadcast addresses in IPv4. Addresses reserved by cloud providers in each subnet. Aggregation of prefixes into summaries.

**Why it is needed.** Cloud providers reserve several addresses in every subnet. A /28 holds fewer usable addresses than the arithmetic suggests.

<a id="sec_14_1_3"></a>

### 14.1.3 Routing Tables

**Definition.** A routing table lists destination prefixes and the next hop for each, choosing the most specific match.

**Purpose.** It decides where each packet goes next.

**What it includes.** Longest-prefix match. Default routes. Static and learned routes. Route tables per subnet in clouds. Kernel routing tables on hosts.

**Why it is needed.** A more specific route always wins. A forgotten /24 in one table can pull traffic away from a /16 everywhere.

<a id="sec_14_1_4"></a>

### 14.1.4 Address Resolution and Neighbours

**Definition.** Address resolution maps IP addresses to link-layer addresses on the local network.

**Purpose.** It lets hosts deliver packets on the last hop.

**What it includes.** ARP in IPv4. Neighbour discovery in IPv6. Caches and timeouts. Gratuitous announcements on failover. Cloud networks that answer for hosts.

**Why it is needed.** Stale neighbour caches after a failover send traffic to a host that left. Failover tools announce the move.

<a id="sec_14_1_5"></a>

### 14.1.5 Reading a Packet

**Definition.** Reading a packet means interpreting its headers: addresses, protocol, ports, flags and sizes.

**Purpose.** It is the base skill for every network diagnosis.

**What it includes.** IP header fields such as time to live and the do-not-fragment flag. TCP flags and sequence numbers. UDP lengths. Capture tools and filters. <a href="ch18-network-monitoring-and-troubleshooting.md#sec-network-troubleshooting">Chapter 18</a> covers capture in practice.

**Why it is needed.** Logs say what applications think happened. Packets say what did happen.

**Example.** The retailer’s store devices used addresses from one unique /22 per store as each store moved to the new wide-area network: 40 stores in year 1, the rest by the end of year 2. Routes to cloud prefixes were summarized at the colocation hubs.

> [!WARNING]
>
> ### Common Pitfall
>
> The forgotten specific route. An engineer adds a /24 route to a test firewall and forgets it. Months later, a new service in that range is unreachable from half the estate. Review route tables for unexpected specific routes and manage them as code.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where IPv6 is used.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | IPv4 only | Estates without address pressure | Familiar; private ranges run out |
> | Dual stack at the edge | Public services | Reachable over IPv6; two stacks to run |
> | IPv6 inside clusters and networks | Large or growing estates | Plenty of addresses; skills and tool support needed |

*Developed as a case:* [Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/store-and-cluster-networks/index.html).

<a id="sec-transport"></a>

## 14.2 TCP, UDP and QUIC

Transport protocols carry data between applications. This section describes TCP, UDP and QUIC and what engineers need to know about each. <a href="#fig-14-2">Figure 14.2</a> shows the handshake, acknowledged data and close of a TCP connection.



<a id="fig-14-2"></a>

![TCP connection life: handshake, data with acknowledgements, and close](../../assets/diagrams/rendered/ch14-tcp.png)

*Figure 14.2: TCP connection life: handshake, data with acknowledgements, and close*



<a id="sec_14_2_1"></a>

### 14.2.1 TCP

**Definition.** TCP is the connection-oriented transport protocol that delivers a reliable, ordered byte stream, as <span data-source="rfc-9293">RFC 9293</span> defines.

**Purpose.** It carries most application traffic, from web requests to database connections.

**What it includes.** Three-way handshake. Sequence numbers and acknowledgements. Flow control with windows. Congestion control. Retransmission on loss. Graceful and abrupt close.

**Why it is needed.** TCP hides loss by retransmitting. Applications see slowness, not errors, so loss is often blamed on the application.

<a id="sec_14_2_2"></a>

### 14.2.2 UDP

**Definition.** UDP is the connectionless transport protocol that sends independent datagrams without delivery guarantees.

**Purpose.** It suits DNS, streaming, telemetry and protocols that add their own reliability.

**What it includes.** Datagrams with ports. No handshake or retransmission. Used by DNS, QUIC, VPN tunnels and time sync. State in firewalls by timeout only.

**Why it is needed.** Firewalls and translation devices forget UDP flows quickly. Long-lived UDP tunnels need keep-alives.

<a id="sec_14_2_3"></a>

### 14.2.3 QUIC

**Definition.** QUIC is a transport protocol over UDP that provides encrypted, multiplexed streams with faster connection set-up, as <span data-source="rfc-9000">RFC 9000</span> defines.

**Purpose.** It carries HTTP/3 and reduces delays from handshakes and lost packets.

**What it includes.** Built-in TLS 1.3. Several streams without head-of-line blocking. Connection migration across addresses. User-space implementations. Fallback to TCP when blocked.

**Why it is needed.** QUIC traffic is encrypted end to end, so middleboxes cannot inspect it. Some networks block it, and clients fall back silently.

<a id="sec_14_2_4"></a>

### 14.2.4 Connection Timeouts and Keep-Alives

**Definition.** Connection timeouts are the idle limits after which devices drop connection state; keep-alives send traffic to stay within them.

**Purpose.** They explain connections that die after fixed idle periods.

**What it includes.** Load balancer idle timeouts. Firewall and translation state timeouts. TCP keep-alive settings. Application pings. Connection pools that reuse dead connections.

**Why it is needed.** A connection pool holding connections longer than the firewall timeout fails the first request after a quiet period. Align the timeouts.

<a id="sec_14_2_5"></a>

### 14.2.5 Throughput and Latency

**Definition.** Throughput is the data rate a connection achieves; latency is the time for a round trip.

**Purpose.** Together they decide how fast transfers complete.

**What it includes.** Bandwidth-delay product. TCP window sizes. Congestion control algorithms. Loss and its effect on throughput. Measuring with test tools.

**Why it is needed.** A fast link with high latency can still transfer slowly. One TCP connection across a continent may not fill the link.

**Example.** The retailer’s order platform used HTTP/2 between gateways and services and HTTP/3 at the edge provider for customers.

> [!WARNING]
>
> ### Common Pitfall
>
> The idle connection that died. A service keeps database connections open in a pool for an hour. A firewall in the path drops idle state after 30 minutes. Every morning the first requests fail. Set pool lifetimes below every timeout in the path.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what clients use at the public edge.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | HTTP/1.1 and HTTP/2 over TCP | Simple sites | Widest support; slower on lossy networks |
> | HTTP/3 over QUIC with TCP fallback | Customer-facing sites | Faster on mobile networks; UDP must be allowed |
> | QUIC only | Controlled clients | Simplest stack; fails where UDP is blocked |

<a id="sec-mtu-nat"></a>

## 14.3 MTU, Fragmentation and NAT

Packets have a size limit and addresses are often translated. This section describes both and the failures they cause. <a href="#fig-14-3">Figure 14.3</a> shows tunnel headers reducing the packet size a path can carry.



<a id="fig-14-3"></a>

![How tunnel overhead reduces the packet size a path can carry](../../assets/diagrams/rendered/ch14-mtu.png)

*Figure 14.3: How tunnel overhead reduces the packet size a path can carry*



<a id="sec_14_3_1"></a>

### 14.3.1 MTU and MSS

**Definition.** The maximum transmission unit is the largest packet a link carries; the TCP maximum segment size is the largest payload in one TCP segment.

**Purpose.** Packets larger than a link’s MTU must be fragmented or dropped.

**What it includes.** Ethernet MTU of 1,500 bytes. Jumbo frames in data centres. Tunnel and overlay overhead. MSS announced in the TCP handshake. MSS clamping on routers.

**Why it is needed.** Tunnels, overlays and carriers each take bytes from the MTU. A path’s MTU is the smallest along it.

<a id="sec_14_3_2"></a>

### 14.3.2 Path MTU Discovery

**Definition.** <span data-term="path-mtu-discovery">Path MTU discovery</span> finds the largest packet a path can carry by using error messages from routers, as <span data-source="rfc-1191">RFC 1191</span> and <span data-source="rfc-8201">RFC 8201</span> describe.

**Purpose.** It lets hosts size packets to the path without fragmentation.

**What it includes.** The do-not-fragment flag in IPv4. ICMP “fragmentation needed” and ICMPv6 “packet too big” messages. Cached path MTUs. Packetization-layer discovery as a fallback in <span data-source="rfc-4821">RFC 4821</span>, also used by QUIC over UDP. ICMPv6 is never blocked wholesale, because neighbour discovery and “packet too big” depend on it.

**Why it is needed.** Firewalls that drop all ICMP break path MTU discovery. Large packets vanish while small ones pass, and connections hang.

<a id="sec_14_3_3"></a>

### 14.3.3 Fragmentation

**Definition.** Fragmentation splits a packet into pieces that fit a link, reassembled at the destination.

**Purpose.** It carries large packets across small links when allowed.

**What it includes.** Fragmentation by routers in IPv4. Only by the source in IPv6. Reassembly cost. Firewalls that drop fragments. Lost fragments that lose the whole packet.

**Why it is needed.** Fragments are often dropped by security devices. Avoid relying on fragmentation; size packets correctly.

<a id="sec_14_3_4"></a>

### 14.3.4 Network Address Translation

**Definition.** <span data-term="network-address-translation">Network address translation</span> rewrites addresses and ports of packets as they cross a device, keeping state for each flow.

**Purpose.** It connects private networks to others and hides overlapping ranges.

**What it includes.** Source translation for outbound traffic. Destination translation for published services. Port translation with limited ports per address. State tables and timeouts. Cloud NAT gateways.

**Why it is needed.** Each translated address has about 64,000 ports per destination. Busy services exhaust them, as the *Cloud and Network Architecture Handbook*, <a href="ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">Chapter 17</a> (Performance, Capacity and Observability), describes.

<a id="sec_14_3_5"></a>

### 14.3.5 Carrier-Grade NAT and Shared Ranges

**Definition.** Carrier-grade NAT is translation by carriers that share public addresses among many customers, using ranges such as those in <span data-source="rfc-6598">RFC 6598</span>.

**Purpose.** Engineers meet it on mobile and broadband links.

**What it includes.** Shared address space. Double translation. Inbound connections impossible. Short timeouts for UDP. Clashes with internal use of the shared range.

**Why it is needed.** Mobile backup links usually sit behind carrier-grade NAT. Tunnels must start from the site and keep state alive.

**Example.** The retailer’s stores moved to fibre or broadband with 5G backup with the new wide-area network: 40 stores in year 1, the rest by the end of year 2. Store traffic to the hubs ran in IPsec tunnels over both links.

> [!WARNING]
>
> ### Common Pitfall
>
> ICMP blocked “for security”. A firewall policy drops all ICMP. Path MTU discovery fails across every tunnel with smaller MTU, and large transfers hang. Allow the ICMP messages that path MTU discovery needs.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how packet size is handled on tunnels.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rely on path MTU discovery | Paths where ICMP is allowed end to end | No settings; fails where ICMP is dropped |
> | Clamp TCP MSS on tunnel edges | Most site tunnels | Reliable for TCP; does not help UDP |
> | Lower MTU on interfaces | Overlays with known overhead | Covers all protocols; must be set everywhere |

*Developed as a case:* [Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/store-and-cluster-networks/index.html).

<a id="sec-tls"></a>

## 14.4 TLS on the Wire

Most traffic is encrypted with TLS. This section describes what engineers need to know when TLS fails. <a href="#fig-14-4">Figure 14.4</a> shows the TLS 1.3 handshake on top of TCP.



<a id="fig-14-4"></a>

![A TLS 1.3 handshake on top of a TCP connection](../../assets/diagrams/rendered/ch14-tls.png)

*Figure 14.4: A TLS 1.3 handshake on top of a TCP connection*



<a id="sec_14_4_1"></a>

### 14.4.1 The TLS Handshake

**Definition.** The TLS handshake negotiates versions and keys and authenticates the server, and optionally the client, before encrypted data flows; <span data-source="rfc-9846">RFC 9846</span> defines TLS 1.3.

**Purpose.** It protects data in transit and proves who the server is.

**What it includes.** Server name indication. Version and cipher negotiation. Certificate chains. Key exchange. Session resumption. Mutual TLS with client certificates.

**Why it is needed.** TLS 1.3 completes in one round trip. Older versions need two, which matters on long paths.

<a id="sec_14_4_2"></a>

### 14.4.2 Certificate Chains

**Definition.** A certificate chain links a server certificate through intermediate certificates to a root the client trusts.

**Purpose.** It lets clients verify servers they have never seen.

**What it includes.** Leaf, intermediate and root certificates. Trust stores on clients. Chains sent by servers. Expiry dates. Revocation methods.

**Why it is needed.** A server that omits its intermediate certificate works in browsers that cache it and fails for other clients. Send the full chain.

<a id="sec_14_4_3"></a>

### 14.4.3 Server Names and Certificates

**Definition.** Server names in certificates list the host names a certificate is valid for.

**Purpose.** Clients reject certificates that do not match the name they asked for.

**What it includes.** Subject alternative names. Wildcards. Server name indication for shared addresses. Names behind load balancers and proxies.

**Why it is needed.** Calling a service by an internal name that the certificate does not list fails validation. Use names that certificates cover.

<a id="sec_14_4_4"></a>

### 14.4.4 Where TLS Ends

**Definition.** TLS termination is the point where encrypted traffic is decrypted, such as an edge proxy, a load balancer or the service itself.

**Purpose.** It decides who can see traffic and where certificates live.

**What it includes.** Termination at the edge. Re-encryption to the origin. Pass-through to services. Mutual TLS inside meshes. Inspection by security gateways.

**Why it is needed.** Each termination point holds keys and sees plaintext. Draw where TLS ends on every path.

<a id="sec_14_4_5"></a>

### 14.4.5 Diagnosing TLS Failures

**Definition.** Diagnosing TLS failures means finding which part of the handshake failed and why.

**Purpose.** It turns vague “connection errors” into specific fixes.

**What it includes.** Client and server logs. Command-line clients that show handshakes. Captures of the handshake. Checks of chains, names, versions and clocks.

**Why it is needed.** Wrong clocks make valid certificates look expired. Check time sync before anything else.

**Example.** The retailer’s internal services used certificates from an internal authority with 90-day lifetimes from year 2. <a href="ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">Chapter 17</a> covers how they were issued and renewed.

> [!WARNING]
>
> ### Common Pitfall
>
> The missing intermediate. A load balancer certificate is updated without its intermediate. Browsers keep working; payment terminals and partner systems fail. Test new certificates with strict clients before switching.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where TLS terminates for internal services.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | At the gateway only | Small estates with trusted networks | Simple; plaintext inside |
> | At the gateway and again at each service | Most estates | Encryption end to end; certificates everywhere |
> | Mutual TLS by a mesh | Estates with many services | Identity and encryption by default; mesh to run |

<a id="sec-routing-protocols"></a>

## 14.5 Routing Protocols in Practice

Routes are usually learned, not typed. This section describes the routing protocols engineers meet in data centres, clouds and wide-area networks. <a href="#fig-14-5">Figure 14.5</a> shows the routes BGP exchanges between a site, the hubs and the cloud.



<a id="fig-14-5"></a>

![Routes learned by BGP between a site, the hubs and the cloud](../../assets/diagrams/rendered/ch14-bgp.png)

*Figure 14.5: Routes learned by BGP between a site, the hubs and the cloud*



<a id="sec_14_5_1"></a>

### 14.5.1 BGP

**Definition.** BGP is the routing protocol that exchanges reachability between networks, used on the internet and in private networks, as <span data-source="rfc-4271">RFC 4271</span> defines.

**Purpose.** It connects sites, data centres and clouds and chooses between paths.

**What it includes.** Peers and sessions. Prefixes announced and received. Path attributes and preferences. Filters on what is accepted and announced. Timers and failure detection.

**Why it is needed.** BGP trusts what peers announce unless filtered. A missing filter can leak or accept routes that break the network.

<a id="sec_14_5_2"></a>

### 14.5.2 Interior Routing Protocols

**Definition.** Interior routing protocols, such as OSPF and IS-IS, share routes inside one network and react quickly to link changes.

**Purpose.** They keep routes current inside data centres and campus networks.

**What it includes.** Link-state databases. Areas and levels. Fast convergence. Use under overlays such as EVPN.

**Why it is needed.** Interior protocols spread failures fast as well as fixes. Keep areas small and filters clear.

<a id="sec_14_5_3"></a>

### 14.5.3 Cloud Routing

**Definition.** Cloud routing is the set of route tables, gateways and cloud routers that forward traffic inside and out of cloud networks.

**Purpose.** It connects virtual networks to each other and to sites.

**What it includes.** System and custom route tables. Transit gateways or hubs. BGP over interconnects and VPNs. Route limits per table. Propagation settings.

**Why it is needed.** Cloud route tables have limits on the number of routes. Summarize prefixes before limits are hit.

<a id="sec_14_5_4"></a>

### 14.5.4 Route Filtering and Summarization

**Definition.** Route filtering limits which prefixes are accepted and announced; summarization replaces many prefixes with one.

**Purpose.** They protect networks from bad routes and keep tables small.

**What it includes.** Prefix lists. Maximum-prefix limits. Summaries at boundaries. Default routes. Documentation of what each peer may send.

**Why it is needed.** A site that announces a default route by mistake can attract all traffic. Filter what each peer may announce.

<a id="sec_14_5_5"></a>

### 14.5.5 Failure Detection and Convergence

**Definition.** Convergence is the time routers take to agree on new paths after a failure.

**Purpose.** It decides how long traffic is lost when a link fails.

**What it includes.** Protocol timers. Bidirectional forwarding detection. Graceful restart. Redundant paths. Tests that fail links on purpose.

**Why it is needed.** Default BGP timers can take minutes to detect a dead peer. Use fast failure detection on critical links.

**Example.** From month 24 the retailer’s two colocation hubs exchanged routes with both cloud regions over their interconnects using BGP. Each store announced only its /22.

> [!WARNING]
>
> ### Common Pitfall
>
> The leaked default. A new site router announces a default route to the hub. The hub prefers it, and internet traffic for a whole country flows to one store link. Filter what every peer may announce.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how failures on interconnects are detected.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Default protocol timers | Non-critical links | Simple; minutes to fail over |
> | Fast failure detection | Interconnects and hub links | Seconds to fail over; tuning needed |
> | Active-active paths with load sharing | Critical paths | No failover wait; capacity on both |

*Developed as a case:* [Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/store-and-cluster-networks/index.html).

<a id="sec-packets-too-large"></a>

## 14.6 Worked Example — The Packets That Were Too Large

**Context and constraints.** In month 17 the network team ran the monthly store failover test in one country. Each store switched from fibre to its 5G backup link. Card payments and stock lookups worked. However, the night’s price file download stalled in 34 stores, and label images failed to load on handhelds.

**Approach.** The team captured traffic at a store router and at the hub during a repeat test. Small packets passed in both directions. Full-size packets from the hub never reached the stores, and no ICMP messages came back to the sender.

<a id="tbl-14-1"></a>



Table 14.1: The two store paths that the MTU fault involved

| Item | Fibre path | 5G backup path |
|:---|:---|:---|
| Link MTU | 1,500 bytes | 1,500 bytes, carrier tunnel inside |
| IPsec overhead | About 70 bytes | About 70 bytes |
| Carrier overhead | None | About 30 bytes |
| Path MTU | About 1,430 bytes | About 1,400 bytes |
| Store tunnel MSS setting | 1,390 bytes | 1,390 bytes (too large) |



**Decisions.** The store tunnels clamped TCP to a segment size that fit the fibre path but not the backup path. The hub firewall dropped ICMP “fragmentation needed” messages under a policy from year 0. Neither the hub tunnel gateway nor the servers behind it lowered their path MTU. Senders never learned to use smaller packets. <a href="#fig-14-6">Figure 14.6</a> shows the ICMP message the firewall dropped and the fixes.



<a id="fig-14-6"></a>

![The failure and the fixes. Dashed: the ICMP message the firewall dropped](../../assets/diagrams/rendered/ch14-mss.png)

*Figure 14.6: The failure and the fixes. Dashed: the ICMP message the firewall dropped*



**Failure scenario.** In a real fibre outage, affected stores would have opened with yesterday’s prices and no label updates. Promotions starting that day would have shown wrong shelf prices in about 34 stores.

**Outcome.** The team set the tunnel segment size to 1,340 bytes in every store. The hubs now allowed the ICMP messages that path MTU discovery needs. Failover tests gained a large-file transfer check. The next test passed in all stores of the country. Within two weeks the change reached every store already on the new wide-area network. Later stores received it with the store template.

> [!NOTE]
>
> ### Review Checklist — TCP/IP for Infrastructure Engineers
>
> - □ The address plan avoids overlaps, and routes are summarized at boundaries.
> - □ Every route table is managed as code and reviewed for unexpected specific routes.
> - □ Idle timeouts of pools, load balancers, firewalls and NAT are known and aligned.
> - □ ICMP messages needed for path MTU discovery are allowed.
> - □ TCP segment sizes are clamped on tunnels for the smallest path, including backups.
> - □ NAT port use is monitored on busy gateways.
> - □ Certificate chains are complete and tested with strict clients.
> - □ BGP peers have filters, prefix limits and fast failure detection on critical links.

*Developed as a case:* [Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/store-and-cluster-networks/index.html).

<a id="sec_14_7"></a>

## 14.7 Chapter Review

<a id="sec_14_7_1"></a>

### 14.7.1 Key Takeaways

- Packets are addressed, routed by longest-prefix match and carried by TCP, UDP or QUIC.
- Tunnels and carriers shrink the path MTU; blocked ICMP turns that into hangs.
- Address translation keeps state and ports that can run out or time out.
- TLS adds handshakes, chains and names; most failures come from one of them.
- Routing protocols decide which paths exist; filters and fast detection keep them safe.

<a id="sec_14_7_2"></a>

### 14.7.2 Review Questions

1.  What is the path MTU of your backup links, and who measured it?
2.  Which firewalls in your estate drop all ICMP?
3.  What are the idle timeouts along your busiest database path?
4.  Which BGP peers could announce a default route to you?
5.  How would you prove that a TLS failure is a missing intermediate certificate?

<a id="sec_14_8"></a>

## 14.8 Further Reading

- *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture): network security controls on these protocols.
- *Cloud and Network Architecture Handbook*, Chapter 10 (Virtual and Data Centre Network Design): address plans and fabrics.
- <span data-source="rfc-9293">RFC 9293</span>: the TCP specification.
- <span data-source="rfc-8201">RFC 8201</span>: path MTU discovery for IPv6.

---

← [13. Extending and Operating Clusters](ch13-extending-and-operating-clusters.md) · [Contents](../../README.md) · [15. Linux and Container Networking](ch15-linux-and-container-networking.md) →
