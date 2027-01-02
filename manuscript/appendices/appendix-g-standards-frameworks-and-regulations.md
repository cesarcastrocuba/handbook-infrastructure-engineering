← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms](appendix-h-glossary.md) →

<a id="sec_app_g"></a>

# Appendix G — Standards, Frameworks and Regulations

This appendix lists the standards, frameworks and specifications that the book cites, with what each one covers and the chapters that use it. Each is cited in the version that was current in December 2026. A standard that changes may change a recommendation, so the list is also a review list for the next edition. The full citations are in the References.

<a id="sec_g_1"></a>

## G.1 Foundations

<a id="tbl-g-1"></a>



Table G.1: Foundations sources cited in this book

| Standard, framework or specification | Title or subject | Chapters |
|:---|:---|:---|
| <span data-source="dora-research-program">DORA</span> | DORA Research Program and Software Delivery Performance Metrics | <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-foundations">1</a> |
| <span data-source="fhs-3-0">Filesystem Hierarchy Standard</span> | Filesystem Hierarchy Standard | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-linux-cloud-admin">2</a> |
| <span data-source="nist-sp-800-123">NIST SP 800-123</span> | Guide to General Server Security | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-linux-cloud-admin">2</a>, <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">22</a> |
| <span data-source="systemd-documentation">systemd</span> | systemd System and Service Manager | <a href="../chapters/ch02-linux-and-cloud-administration.md#sec-linux-cloud-admin">2</a> |
| <span data-source="nist-sp-800-190">NIST SP 800-190</span> | Application Container Security Guide | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-base-images">3</a>, <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">22</a> |
| <span data-source="oci-image-spec">OCI Image Format</span> | OCI Image Format Specification | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-base-images">3</a> |
| <span data-source="sigstore">Sigstore</span> | Sigstore documentation | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-base-images">3</a> |
| <span data-source="slsa-spec">SLSA</span> | Supply-chain Levels for Software Artifacts (SLSA) Specification | <a href="../chapters/ch03-base-images-for-servers-and-containers.md#sec-base-images">3</a> |
| <span data-source="linux-kvm">KVM project</span> | Kernel Virtual Machine | <a href="../chapters/ch04-virtualization-in-practice.md#sec-virtualization">4</a> |



<a id="sec_g_2"></a>

## G.2 Infrastructure as Code

<a id="tbl-g-2"></a>



Table G.2: Infrastructure as Code sources cited in this book

| Standard, framework or specification | Title or subject | Chapters |
|:---|:---|:---|
| <span data-source="cis-benchmarks">CIS Benchmarks</span> | CIS Benchmarks | <a href="../chapters/ch07-configuration-management-and-image-pipelines.md#sec-config-images">7</a>, <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">22</a> |
| <span data-source="opengitops-principles">OpenGitOps</span> | GitOps Principles | <a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops">9</a> |



<a id="sec_g_3"></a>

## G.3 Kubernetes Inside

<a id="tbl-g-3"></a>



Table G.3: Kubernetes Inside sources cited in this book

| Standard, framework or specification | Title or subject | Chapters |
|:---|:---|:---|
| <span data-source="etcd-documentation">etcd documentation</span> | etcd documentation | <a href="../chapters/ch10-kubernetes-internals.md#sec-k8s-internals">10</a> |
| <span data-source="kubernetes-documentation">Kubernetes documentation</span> | Kubernetes Documentation | <a href="../chapters/ch10-kubernetes-internals.md#sec-k8s-internals">10</a>, <a href="../chapters/ch11-workloads-scheduling-and-autoscaling.md#sec-workloads-scheduling">11</a>, <a href="../chapters/ch12-storage-backup-and-restore-on-kubernetes.md#sec-k8s-storage-backup">12</a>, <a href="../chapters/ch13-extending-and-operating-clusters.md#sec-extending-clusters">13</a>, <a href="../chapters/ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-self-hosted-ai-infrastructure">21</a> |



<a id="sec_g_4"></a>

## G.4 Networks in Practice

<a id="tbl-g-4"></a>



Table G.4: Networks in Practice sources cited in this book

| Standard, framework or specification | Title or subject | Chapters |
|:---|:---|:---|
| <span data-source="rfc-1191">RFC 1191</span> | Path MTU Discovery | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a> |
| <span data-source="rfc-1918">RFC 1918</span> | Address Allocation for Private Internets | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a> |
| <span data-source="rfc-4271">RFC 4271</span> | A Border Gateway Protocol 4 (BGP-4) | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a> |
| <span data-source="rfc-4821">RFC 4821</span> | Packetization Layer Path MTU Discovery | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a> |
| <span data-source="rfc-6598">RFC 6598</span> | IANA-Reserved IPv4 Prefix for Shared Address Space | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a> |
| <span data-source="rfc-791">RFC 791</span> | Internet Protocol | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a> |
| <span data-source="rfc-8200">RFC 8200</span> | Internet Protocol, Version 6 (IPv6) Specification | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a> |
| <span data-source="rfc-8201">RFC 8201</span> | Path MTU Discovery for IP version 6 | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a> |
| <span data-source="rfc-9000">RFC 9000</span> | QUIC: A UDP-Based Multiplexed and Secure Transport | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a> |
| <span data-source="rfc-9293">RFC 9293</span> | Transmission Control Protocol (TCP) | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a> |
| <span data-source="rfc-9846">RFC 9846</span> | The Transport Layer Security (TLS) Protocol Version 1.3 | <a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">14</a> |
| <span data-source="cni-specification">CNI specification</span> | Container Network Interface (CNI) Specification | <a href="../chapters/ch15-linux-and-container-networking.md#sec-linux-container-networking">15</a> |
| <span data-source="nftables-wiki">nftables documentation</span> | nftables wiki | <a href="../chapters/ch15-linux-and-container-networking.md#sec-linux-container-networking">15</a> |
| <span data-source="openconfig">OpenConfig</span> | OpenConfig | <a href="../chapters/ch16-networks-as-code.md#sec-networks-as-code">16</a> |
| <span data-source="rfc-6241">RFC 6241</span> | Network Configuration Protocol (NETCONF) | <a href="../chapters/ch16-networks-as-code.md#sec-networks-as-code">16</a> |
| <span data-source="rfc-7950">RFC 7950</span> | The YANG 1.1 Data Modeling Language | <a href="../chapters/ch16-networks-as-code.md#sec-networks-as-code">16</a> |
| <span data-source="rfc-8040">RFC 8040</span> | RESTCONF Protocol | <a href="../chapters/ch16-networks-as-code.md#sec-networks-as-code">16</a> |
| <span data-source="cabforum-sc081">CA/Browser Forum ballot SC-081</span> | Ballot SC-081v3: Introduce Schedule of Reducing Validity and Data Reuse Periods | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">17</a> |
| <span data-source="rfc-1034">RFC 1034</span> | Domain Names - Concepts and Facilities | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">17</a> |
| <span data-source="rfc-4301">RFC 4301</span> | Security Architecture for the Internet Protocol | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">17</a> |
| <span data-source="rfc-7296">RFC 7296</span> | Internet Key Exchange Protocol Version 2 (IKEv2) | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">17</a> |
| <span data-source="rfc-8555">RFC 8555</span> | Automatic Certificate Management Environment (ACME) | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">17</a> |
| <span data-source="rfc-9364">RFC 9364</span> | DNS Security Extensions (DNSSEC) | <a href="../chapters/ch17-dns-proxies-vpns-and-certificates.md#sec-dns-proxies-vpns-certs">17</a> |
| <span data-source="rfc-3411">RFC 3411</span> | An Architecture for Describing Simple Network Management Protocol (SNMP) Management Frameworks | <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-network-troubleshooting">18</a> |
| <span data-source="rfc-7011">RFC 7011</span> | Specification of the IP Flow Information Export (IPFIX) Protocol for the Exchange of Flow Information | <a href="../chapters/ch18-network-monitoring-and-troubleshooting.md#sec-network-troubleshooting">18</a> |



<a id="sec_g_5"></a>

## G.5 Diagnosis, AI and Evolution

<a id="tbl-g-5"></a>



Table G.5: Diagnosis, AI and Evolution sources cited in this book

| Standard, framework or specification | Title or subject | Chapters |
|:---|:---|:---|
| <span data-source="opentelemetry-specification">OpenTelemetry Authors</span> | OpenTelemetry Specification | <a href="../chapters/ch19-diagnosing-infrastructure.md#sec-diagnosing-infrastructure">19</a> |
| <span data-source="owasp-foundation-2025-agentic-ai-threats">Agentic AI: Threats and Mitigations</span> | Agentic AI: Threats and Mitigations | <a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">20</a> |
| <span data-source="spiffe">SPIFFE</span> | Secure Production Identity Framework for Everyone (SPIFFE) | <a href="../chapters/ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">22</a> |

---

← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms](appendix-h-glossary.md) →
