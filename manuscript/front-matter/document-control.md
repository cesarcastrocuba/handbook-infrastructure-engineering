[Contents](../../README.md) · [Introduction](introduction.md) →

<a id="sec_document_control"></a>

# Document Control

<a id="tbl-0-1"></a>



Table 0.1: Document control

| Field | Value |
|:---|:---|
| Title | Infrastructure Engineering Handbook |
| Subtitle | Code, Clusters and Networks |
| Author | Franz César Castro Cuba |
| Approver and maintainer | Franz César Castro Cuba |
| Version | 1.1.0 |
| Status | Released |
| Date | January 2027 |
| Language | English |
| License | Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) |
| Scope | The Infrastructure Engineer Role, Chapters <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-foundations">1</a>–<a href="../chapters/ch23-evolving-infrastructure-code.md#sec-evolving-infrastructure-code">23</a>, Conclusions, Appendices <a href="../appendices/appendix-a-worked-solution-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">I</a> and References |
| Companion works | The architecture, security, AI and data trilogies, and the sibling books of this series, *Enterprise Cloud Strategy Handbook* and *Cloud and Network Architecture Handbook*; all are cross-referenced rather than repeated |
| Review cycle | At least every six months, and whenever a referenced standard, tool or provider service changes materially |



<a id="B_sec_version_history_manuscr_812837511f"></a>

#### Version History

<a id="tbl-0-2"></a>



Table 0.2: Version history

| Version | Date | Summary of changes |
|:---|:---|:---|
| 1.1.0 | January 2027 | Figures and study edition: The 138 figures share one book look (grey boxes, one blue key box, bold titles over grey detail, text drawn at about 9 pt, which prints smaller where a wide figure is scaled to the page width); 38 are drawn as DiagramForge types such as steps, bands, cycles, funnels and pyramids, and 78 figures that only repeated headings now carry the facts of their sections. Each figure is introduced by a sentence that says what it shows. The 73 chapter tables are numbered with their titles below. Each chapter has a full-page reference card, a practice box, and the book gains a study page, role paths and <a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">Appendix I</a> with answers to the 115 review questions. Appendices <a href="../appendices/appendix-e-pattern-and-anti-pattern-catalog.md#sec_app_e">E</a> and <a href="../appendices/appendix-f-decision-catalog.md#sec_app_f">F</a> are generated from the chapters, and every pattern points to the section that discusses it. Sources, terms and market tables are linked to the shared library and checked at their origin: TLS 1.3 is cited as RFC 9846, which obsoletes RFC 8446, and <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-foundations">Chapter 1</a> cites the second edition of Team Topologies. Release files carry a GitHub origin seal. |
| 1.0.4 | December 2026 | Corrections from the review of 30 December 2026: signed-image admission wording aligned with the *Cloud and Network Architecture Handbook*, and security and storage practice added (untrusted plans, legacy and stolen tokens, built-in admission, known-exploited targets, reclaim defaults); DORA measures completed and <a href="../chapters/ch01-infrastructure-engineering-foundations.md#fig-1-6">Figure 1.6</a> caption and scenario wording clarified. |
| 1.0.3 | December 2026 | Shared library refreshed after the review of 2026-12-29: corrected source records (titles, editions, years and citations) and glossary definitions are taken into the references, the further reading and the glossary. |
| 1.0.2 | December 2026 | Corrections from the review of 29 December 2026: scenario facts aligned with the sister books (weekly server image rebuilds, the 12 pilot stores, accounts, vending times, store network dates, signed-image admission) and current practice added (DORA rework rate, volume group snapshots, etcd backup, known-exploited patch targets, Kubernetes hardening guides); figures 1.5, 12.1, 12.6, 22.3, 22.5 and 22.6 corrected. |
| 1.0.1 | December 2026 | Corrections from the worked cases: clusters upgraded three times a year (<a href="../chapters/ch10-kubernetes-internals.md#sec-k8s-internals">Chapter 10</a>); the vault copies of manifests kept the production registry until month 27 (<a href="../chapters/ch09-gitops-for-infrastructure.md#sec-gitops">Chapter 9</a>); the segment size fix reached the stores on the new wide-area network first (<a href="../chapters/ch14-tcp-ip-for-infrastructure-engineers.md#sec-tcp-ip">Chapter 14</a>); the cloud foundation team ran the agent pilot (<a href="../chapters/ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">Chapter 20</a>). Sections developed as worked cases link to them. |
| 1.0.0 | December 2026 | First edition: front matter, Chapters <a href="../chapters/ch01-infrastructure-engineering-foundations.md#sec-foundations">1</a>–<a href="../chapters/ch23-evolving-infrastructure-code.md#sec-evolving-infrastructure-code">23</a> in five parts, Conclusions, Appendices <a href="../appendices/appendix-a-worked-solution-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-h-glossary.md#sec_app_h">H</a> and References, written to the standard handbook profile with the omnichannel retailer reference scenario |



<a id="B_sec_maintenance_and_contrib_3ec98f394d"></a>

#### Maintenance and Contributions

The handbook follows a single-maintainer model: the maintainer is the author and final approver of all changes. Substantive changes, including the maintainer’s own, also require an independent review record before approval. The reviewer must not be the author.

- **Minor corrections**, such as typographical errors, broken references and formatting, are integrated directly.
- **Substantive changes** are published as proposals open for comments and are reviewed independently before approval.
- **Contributions** from infrastructure, platform and network engineers are welcome as proposals with a short rationale and supporting sources. They are accepted under the same CC BY-SA 4.0 license.

Each release is recorded in the version history. A minor version adds or corrects content without changing the structure. A major version changes the structure or the reference scenario.

Statements that depend on a standard, specification, tool or provider service name it, so that they can be rechecked when it changes. Tools, provider services, their limits and their prices change within months. The text reflects the state of December 2026, which includes:

- SLSA version 1.2 and signed images as a common admission rule for production clusters.
- Public TLS certificate lifetimes falling under CA/Browser Forum ballot SC-081: 200 days from March 2026, 100 days from March 2027 and 47 days from March 2029.
- eBPF-based network plugins and nftables replacing long iptables rule chains on cluster nodes.
- Coding agents that open pull requests against infrastructure repositories, and tool servers that give them access to clouds and clusters.
- Self-hosted open-weight models served on Kubernetes, and microVM sandboxes for code generated by agents.
- Market examples of products and services in dated tables, each marked “as of December 2026”.

<a href="../appendices/appendix-g-standards-frameworks-and-regulations.md#sec_app_g">Appendix G</a> lists every standard, framework and specification with the chapters that use it.

<a id="B_sec_authenticity_of_this_ed_f96d9d071a"></a>

#### Authenticity of This Edition

Every file of a released edition (PDF, Word, EPUB, Markdown, the HTML and source archives and their checksums) carries an origin seal: a build-provenance attestation that GitHub records when the release workflow builds the file from the repository’s commit. The seal shows that the file came from the book’s repository and has not been changed since. To check a downloaded file, run `gh attestation verify book.pdf --repo cesarcastrocuba/handbook-infrastructure-engineering` with the GitHub CLI; the checksums in `SHA256SUMS.txt` check the bytes without it. The seal proves origin and integrity; it is not a legal signature and does not restrict copying, which the licence below allows.

<a id="B_sec_license_and_usage_notic_7443dd232c"></a>

#### License and Usage Notice

© 2026 Franz César Castro Cuba. This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0). It may be shared and adapted, including commercially, provided that appropriate credit is given and adaptations are distributed under the same license. License text: creativecommons.org/licenses/by-sa/4.0. Code samples and build scripts in the repository are licensed under the MIT License.

This handbook is a professional reference. It is not legal, regulatory, audit or contractual advice. Numeric targets and examples are illustrative and describe a fictitious company. Standards, frameworks, bodies of knowledge and product names cited are the property of their respective owners. Products appear only as labelled examples in dated tables, never as recommendations. ISO and IEC standards are the property of their publishers.

---

[Contents](../../README.md) · [Introduction](introduction.md) →
