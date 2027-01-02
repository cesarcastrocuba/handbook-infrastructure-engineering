← [Appendix I — Answers to the Review Questions](../appendices/appendix-i-answers-to-the-review-questions.md) · [Contents](../../README.md)

<a id="sec_references"></a>

# References

Sources are grouped by topic, in the order of the parts of the handbook. They are the works recommended in the Further Reading sections of the chapters and the standards and specifications cited in the text. A source that serves several chapters is listed once, under the part in which it is first used. Standards and frameworks are cited in the version that was current in December 2026. Online documentation is cited without a date when it is updated continuously.

Books of the companion series are cited in the text by title, chapter and section, and are not repeated here. Products named in the dated market tables are recorded in the shared library of the handbooks, with their sites and licences.

<a id="B_sec_foundations_manuscript__d5699c3576"></a>

## Foundations

<!-- library:references foundations -->

- Betsy Beyer, Chris Jones, Jennifer Petoff and Niall Richard Murphy (eds.). *Site Reliability Engineering: How Google Runs Production Systems*. O’Reilly Media, 2016.
- DORA. *DORA Research Program and Software Delivery Performance Metrics*. Consulted December 2026.
- Skelton, M. and Pais, M. *Team Topologies: Organizing Business and Technology Teams for Fast Flow*, 2nd ed. IT Revolution, 2025.
- Kief Morris. *Infrastructure as Code: Designing and Delivering Dynamic Systems for the Cloud Age*, 3rd edition. O’Reilly Media, 2025.
- Linux Foundation. *Filesystem Hierarchy Standard*, version 3.0. 2015.
- NIST SP 800-123. *Guide to General Server Security*. National Institute of Standards and Technology, 2008.
- systemd project. *systemd System and Service Manager*, documentation. Consulted December 2026.
- NIST SP 800-190. *Application Container Security Guide*. National Institute of Standards and Technology, 2017.
- Open Container Initiative. *OCI Image Format Specification*, version 1.1. 2024.
- Sigstore project (OpenSSF). *Sigstore documentation*. Consulted December 2026.
- OpenSSF. *Supply-chain Levels for Software Artifacts (SLSA) Specification*, version 1.2. 2025.
- Alexandru Agache, Marc Brooker, Andreea Florescu, Alexandra Iordache, Anthony Liguori, Rolf Neugebauer, Phil Piwonka and Diana-Maria Popa. “Firecracker: Lightweight Virtualization for Serverless Applications”. *17th USENIX Symposium on Networked Systems Design and Implementation (NSDI 20)*, 2020.
- KVM project. *Kernel Virtual Machine*, documentation. Consulted December 2026.

<!-- /library -->

<a id="B_sec_infrastructure_as_code__f18fb0a7f8"></a>

## Infrastructure as Code

<!-- library:references infrastructure-as-code -->

- Center for Internet Security. *CIS Benchmarks*. Consulted December 2026.
- OpenGitOps (CNCF GitOps Working Group). *GitOps Principles*, version 1.0.0. 2021.

<!-- /library -->

<a id="B_sec_kubernetes_inside_manus_25d7f5f64d"></a>

## Kubernetes Inside

<!-- library:references kubernetes-inside -->

- etcd project (CNCF). *etcd documentation*. Consulted December 2026.
- The Kubernetes Authors. *Kubernetes Documentation*. kubernetes.io, consulted December 2026.
- Center for Internet Security. *CIS Kubernetes Benchmark* and provider-specific managed Kubernetes benchmarks. Current versions.
- National Security Agency and Cybersecurity and Infrastructure Security Agency. *Kubernetes Hardening Guide*, version 1.2. 2022.

<!-- /library -->

<a id="B_sec_networks_in_practice_ma_5190d98d53"></a>

## Networks in Practice

<!-- library:references networks-in-practice -->

- Mogul, J. and Deering, S. *Path MTU Discovery*. RFC 1191. IETF, 1990.
- Rekhter, Y. et al. *Address Allocation for Private Internets*. RFC 1918. IETF, 1996.
- Rekhter, Y. (ed.), Li, T. (ed.) and Hares, S. (ed.). *A Border Gateway Protocol 4 (BGP-4)*. RFC
  4271. IETF, 2006.
- Mathis, M. and Heffner, J. *Packetization Layer Path MTU Discovery*. RFC 4821. IETF, 2007.
- Weil, J. et al. *IANA-Reserved IPv4 Prefix for Shared Address Space*. RFC 6598. IETF, 2012.
- Postel, J. *Internet Protocol*. RFC 791. IETF, 1981.
- Deering, S. and Hinden, R. *Internet Protocol, Version 6 (IPv6) Specification*. RFC 8200. IETF,
  2017. 
- McCann, J., Deering, S., Mogul, J. and Hinden, R. (eds.). *Path MTU Discovery for IP version 6*. RFC 8201. IETF, 2017.
- Rescorla, E. *The Transport Layer Security (TLS) Protocol Version 1.3*. RFC 9846. IETF, 2026.
- Iyengar, J. and Thomson, M. (eds.). *QUIC: A UDP-Based Multiplexed and Secure Transport*. RFC
  9000. IETF, 2021.
- Eddy, W. (ed.). *Transmission Control Protocol (TCP)*. RFC 9293. IETF, 2022.
- Container Network Interface project (CNCF). *Container Network Interface (CNI) Specification*. Consulted December 2026.
- eBPF.io authors (eBPF community). *What is eBPF?* Consulted January 2027.
- Netfilter project. *nftables wiki*. Consulted December 2026.
- OpenConfig working group. *OpenConfig* (data models and gNMI specification). Consulted December
  2026. 
- Enns, R. (ed.), Bjorklund, M. (ed.), Schoenwaelder, J. (ed.) and Bierman, A. (ed.). *Network Configuration Protocol (NETCONF)*. RFC 6241. IETF, 2011.
- Bjorklund, M. (ed.). *The YANG 1.1 Data Modeling Language*. RFC 7950. IETF, 2016.
- Bierman, A., Bjorklund, M. and Watsen, K. *RESTCONF Protocol*. RFC 8040. IETF, 2017.
- CA/Browser Forum. *Ballot SC-081v3: Introduce Schedule of Reducing Validity and Data Reuse Periods*. April 2025.
- Donenfeld, J. A. “WireGuard: Next Generation Kernel Network Tunnel”. *Network and Distributed System Security Symposium (NDSS)*, 2017.
- Mockapetris, P. *Domain Names - Concepts and Facilities*. RFC 1034. IETF, 1987.
- Kent, S. and Seo, K. *Security Architecture for the Internet Protocol*. RFC 4301. IETF, 2005.
- Kaufman, C., Hoffman, P., Nir, Y., Eronen, P. and Kivinen, T. *Internet Key Exchange Protocol Version 2 (IKEv2)*. RFC 7296. IETF, 2014.
- Barnes, R., Hoffman-Andrews, J., McCarney, D. and Kasten, J. *Automatic Certificate Management Environment (ACME)*. RFC 8555. IETF, 2019.
- Hoffman, P. *DNS Security Extensions (DNSSEC)*. RFC 9364 (BCP 237). IETF, 2023.
- Harrington, D., Presuhn, R. and Wijnen, B. *An Architecture for Describing Simple Network Management Protocol (SNMP) Management Frameworks*. RFC 3411. IETF, 2002.
- Claise, B. (ed.), Trammell, B. (ed.) and Aitken, P. *Specification of the IP Flow Information Export (IPFIX) Protocol for the Exchange of Flow Information*. RFC 7011. IETF, 2013.

<!-- /library -->

<a id="B_sec_diagnosis_ai_and_evolut_88448a5f36"></a>

## Diagnosis, AI and Evolution

<!-- library:references diagnosis-ai-evolution -->

- Gregg, B. *The USE Method*. Consulted December 2026.
- OpenTelemetry Authors. *OpenTelemetry Specification*. Cloud Native Computing Foundation.
- OWASP Foundation. *Agentic AI: Threats and Mitigations*. OWASP GenAI Security Project, 2025.
- SPIFFE project. *Secure Production Identity Framework for Everyone (SPIFFE)*. Consulted December
  2026. 
- Cybersecurity and Infrastructure Security Agency. *Known Exploited Vulnerabilities Catalog*. Continuously updated.

<!-- /library -->

---

← [Appendix I — Answers to the Review Questions](../appendices/appendix-i-answers-to-the-review-questions.md) · [Contents](../../README.md)
