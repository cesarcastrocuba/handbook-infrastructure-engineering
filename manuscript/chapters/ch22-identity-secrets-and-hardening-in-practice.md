← [21. Infrastructure for Self-Hosted Models and Agents](ch21-infrastructure-for-self-hosted-models-and-agents.md) · [Contents](../../README.md) · [23. Evolving Infrastructure Code](ch23-evolving-infrastructure-code.md) →

<a id="sec-identity-secrets-hardening"></a>

# 22. Identity, Secrets and Hardening in Practice

Security architects decide who may do what; infrastructure engineers make it true on real systems. That means identities for workloads and pipelines instead of stored keys, and secrets kept in managers rather than files. It also means hosts and clusters configured to resist attack, and patching that keeps pace with new vulnerabilities. This chapter covers workload identity, secrets managers and federated identity in pipelines. It then covers hardening of hosts and clusters, and patching through immutable rollouts. It closes with the retailer removing 380 long-lived keys.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Long-lived access keys sit in pipelines, laptops or configuration files.
> - Secrets are passed in environment variables copied between systems.
> - Nobody can say which systems still use a given key.
> - Hosts and clusters are built without a hardening baseline.
> - Patching takes weeks because each server is updated by hand.

> [!TIP]
>
> ### Key Takeaway
>
> Workloads and pipelines authenticate with short-lived credentials from their platform’s identity, not stored keys. Secrets that must exist live in a secrets manager, delivered at runtime and rotated. Hosts and clusters follow hardening baselines checked in pipelines. Patching is done by rebuilding images and rolling them out, inside agreed windows.

<a id="sec-workload-identity"></a>

## 22.1 Workload Identity

Workloads need to prove who they are. This section describes how they do it without stored secrets. <a href="#fig-22-1">Figure 22.1</a> shows the workload exchanging the platform’s proof for short-lived credentials.



<a id="fig-22-1"></a>

![Workload identity: the platform vouches for the workload, which exchanges that proof for short-lived credentials](../../assets/diagrams/rendered/ch22-wid.png)

*Figure 22.1: Workload identity: the platform vouches for the workload, which exchanges that proof for short-lived credentials*



<a id="sec_22_1_1"></a>

### 22.1.1 Workload Identity

**Definition.** <span data-term="workload-identity">Workload identity</span> is an identity given to an application or automation so that it can authenticate to services without stored secrets.

**Purpose.** It removes the most common source of leaked credentials.

**What it includes.** Identities bound to service accounts, virtual machines or functions. Tokens signed by the platform. Exchange for cloud credentials. Narrow roles per workload. Audit of use.

**Why it is needed.** A key copied into a container image or variable can leak and stays valid for years. A workload token expires within hours, so a stolen copy is useful only briefly.

<a id="sec_22_1_2"></a>

### 22.1.2 Kubernetes Service Account Tokens

**Definition.** Kubernetes service account tokens are signed, short-lived tokens that identify pods to the API server and, through federation, to cloud services.

**Purpose.** They let pods call cloud services as themselves.

**What it includes.** Projected tokens with audiences and expiry. Federation from the cluster’s issuer to cloud identity. Mapping of service accounts to cloud roles. One service account per workload.

**Why it is needed.** Sharing one service account across workloads gives them all the same rights. Use one per workload. Remove legacy service account token secrets, which never expire, and block their creation.

<a id="sec_22_1_3"></a>

### 22.1.3 Identity Across Platforms

**Definition.** Identity across platforms lets workloads in one environment authenticate to another, such as clusters to clouds or on-premises servers to cloud services.

**Purpose.** It removes keys from hybrid paths.

**What it includes.** Federation between issuers. Workload identity frameworks such as <span data-source="spiffe">SPIFFE</span>. Certificates for servers. Mappings maintained as code.

**Why it is needed.** Hybrid paths are where keys survive longest. Federate them deliberately.

<a id="sec_22_1_4"></a>

### 22.1.4 Least Privilege for Workloads

**Definition.** Least privilege for workloads gives each identity only the rights it needs.

**Purpose.** It limits damage when a workload is compromised.

**What it includes.** Roles per workload from templates. Analysis of rights actually used. Removal of unused rights. Policy checks on new roles. Reviews.

**Why it is needed.** Roles granted “to make it work” grow over time. Trim them from usage data.

<a id="sec_22_1_5"></a>

### 22.1.5 Monitoring Identity Use

**Definition.** Monitoring identity use watches how identities are used and flags unusual behaviour.

**Purpose.** It detects stolen credentials and misuse.

**What it includes.** Audit logs of authentication and calls. Alerts on use from unexpected places. Unused identities. Reports to security teams.

**Why it is needed.** An identity used from a new network at night is a signal. Route such alerts to someone who acts.

**Example.** The retailer’s shared clusters federated service account tokens to the primary cloud’s identity from year 1. Each service had its own service account and role.

> [!WARNING]
>
> ### Common Pitfall
>
> One account for all. A cluster uses one cloud identity for every pod. A compromised test service reads production data. Give every workload its own identity and role.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how workloads authenticate to cloud services.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Stored access keys | Legacy systems without federation | Simple; leak risk and rotation work |
> | Workload identity federation | Most workloads | No stored keys; setup per platform |
> | Workload identity with a cross-platform framework | Hybrid and multi-cloud estates | Uniform identity; framework to run |

<a id="sec-secrets-managers"></a>

## 22.2 Secrets Managers

Some secrets must exist: database passwords, partner keys, signing keys. This section describes how they are kept. <a href="#fig-22-2">Figure 22.2</a> follows a secret from creation to delivery, rotation and audit.



<a id="fig-22-2"></a>

![A secret’s life: created in the manager, delivered at runtime, rotated, audited](../../assets/diagrams/rendered/ch22-secrets.png)

*Figure 22.2: A secret’s life: created in the manager, delivered at runtime, rotated, audited*



<a id="sec_22_2_1"></a>

### 22.2.1 Secrets Managers

**Definition.** A secrets manager stores secrets encrypted, controls who may read them and records each access.

**Purpose.** It keeps secrets out of code, images and configuration files.

**What it includes.** Encrypted storage with keys from a key service. Access by workload identity. Versions. Audit logs. Dynamic secrets that are created on request.

**Why it is needed.** A secret in a manager but read by a shared identity is barely protected. Access rules matter as much as storage.

<a id="sec_22_2_2"></a>

### 22.2.2 Dynamic and Short-Lived Secrets

**Definition.** Dynamic secrets are created when requested and expire after a short time.

**Purpose.** They make leaked secrets useless quickly.

**What it includes.** Database credentials generated per workload. Cloud credentials issued on demand. Leases and renewal. Revocation when no longer needed.

**Why it is needed.** Static database passwords shared by many services are hard to rotate. Dynamic credentials remove the problem.

<a id="sec_22_2_3"></a>

### 22.2.3 Delivering Secrets to Workloads

**Definition.** Secret delivery puts secrets where workloads can use them: mounted files, environment variables or direct API calls.

**Purpose.** It decides how exposed secrets are on the way.

**What it includes.** Volume mounts from drivers. Synchronized Kubernetes secrets. Direct reads from the manager. Refresh when secrets rotate. <a href="ch13-extending-and-operating-clusters.md#sec-extending-clusters">Chapter 13</a> covers the add-ons.

**Why it is needed.** Environment variables are inherited by child processes and leak into crash dumps, debug output and `/proc`. Prefer mounted files or direct reads.

<a id="sec_22_2_4"></a>

### 22.2.4 Rotation

**Definition.** Secret rotation replaces secrets on a schedule or after exposure, without downtime.

**Purpose.** It limits how long a leaked secret is useful.

**What it includes.** Schedules by type. Two valid versions during change-over. Automation in the manager. Applications that reload. Tests of rotation.

**Why it is needed.** A secret that cannot be rotated without an outage will not be rotated. Design for rotation from the start.

<a id="sec_22_2_5"></a>

### 22.2.5 Secrets in Code Repositories

**Definition.** Secrets in code repositories are credentials committed by mistake or encrypted for configuration.

**Purpose.** They are a common leak path.

**What it includes.** Secret scanning before push and in repositories. Revocation of leaked secrets. Encrypted files for configuration where needed. History rewriting only after revocation. State backends encrypted and access-restricted. Secrets passed as references or ephemeral values, so they never reach state.

**Why it is needed.** Deleting a committed secret does not unleak it. Revoke it first.

**Example.** The retailer kept application secrets in its cloud provider’s secrets manager from year 1. Database credentials for the order platform rotated every 30 days without downtime from year 2. In year 2 the order platform’s exit rebuild test failed on provider secrets, so it gained a portable secrets store. The *Enterprise Cloud Strategy Handbook*, <a href="ch18-network-monitoring-and-troubleshooting.md#sec-network-troubleshooting">Chapter 18</a> (Concentration, Exit and Provider Risk), records the test.

<a id="tbl-22-1"></a>



Table 22.1: Market examples of secrets managers and encrypted configuration files (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Secrets managers | <span data-product="hashicorp-vault">HashiCorp Vault</span>, <span data-product="openbao">OpenBao</span>, <span data-product="aws-secrets-manager">AWS Secrets Manager</span>, <span data-product="azure-key-vault">Azure Key Vault</span>, Google Cloud <span data-product="google-secret-manager">Secret Manager</span> | Dynamic secrets, scope and licence |
| Encrypted configuration files | <span data-product="sops">SOPS</span> | Key sources and editor support |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The secret that could not rotate. A partner key is copied into eight systems. Rotating it means changing all eight at once, so it is never rotated. Keep it in one manager and let systems read it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how databases get credentials.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Static passwords in the manager | Legacy databases | Simple; rotation coordinated by hand |
> | Rotated passwords with two versions | Most databases | Regular rotation; applications must reload |
> | Dynamic credentials per workload | Databases that support it | Short-lived and traceable; manager integration needed |

<a id="sec-pipeline-identity"></a>

## 22.3 Federated Identity in Pipelines

Pipelines change infrastructure, so their credentials are powerful. This section describes how they authenticate without stored keys. <a href="#fig-22-3">Figure 22.3</a> shows the job token exchanged for a read-only plan role or an apply role.



<a id="fig-22-3"></a>

![A pipeline job exchanges a signed job token for short-lived cloud credentials: a read-only plan role for pull requests, an apply role for protected branches](../../assets/diagrams/rendered/ch22-oidc.png)

*Figure 22.3: A pipeline job exchanges a signed job token for short-lived cloud credentials: a read-only plan role for pull requests, an apply role for protected branches*



<a id="sec_22_3_1"></a>

### 22.3.1 Federation from Pipelines

**Definition.** Federation from pipelines lets pipeline jobs exchange a signed token from the pipeline platform for short-lived cloud credentials.

**Purpose.** It removes stored cloud keys from pipeline settings.

**What it includes.** OpenID Connect tokens issued per job. Trust policies in the cloud. Claims such as repository, branch and environment. Short-lived role sessions.

**Why it is needed.** A stored pipeline key can be stolen by anyone who can edit a job. A federated token is issued per job and valid for minutes, though it can be replayed until it expires.

<a id="sec_22_3_2"></a>

### 22.3.2 Trust Conditions

**Definition.** Trust conditions restrict which pipeline jobs may assume which roles, based on token claims.

**Purpose.** They stop any job in any branch from reaching production.

**What it includes.** Conditions on repository and branch. Protected environments. Separate roles for plan and apply. Reviews of trust policies.

**Why it is needed.** A trust policy that accepts any branch lets a feature branch deploy to production. Match exact claims.

<a id="sec_22_3_3"></a>

### 22.3.3 Plan and Apply Roles

**Definition.** Plan and apply roles separate read-only rights for plans from write rights for applies.

**Purpose.** They let pull requests run plans without write access.

**What it includes.** Read-only plan roles for pull requests. Apply roles only for protected branches after approval. Different roles per account.

**Why it is needed.** Pull requests from forks or new contributors must not reach write roles. Keep plan roles read-only, but do not treat read-only as enough: a plan runs code from the change itself. Run plans for untrusted pull requests only after a maintainer’s approval, and keep state and secrets out of the plan role’s reach where possible.

<a id="sec_22_3_4"></a>

### 22.3.4 Pipeline Platform Security

**Definition.** Pipeline platform security protects the systems that run jobs and hold trust.

**Purpose.** The pipeline is now the main path to production.

**What it includes.** Protected branches and environments. Pinned third-party actions. Isolated runners. Audit logs. The *Secure Software Delivery Handbook*, [Chapter 15](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd) (Securing the CI/CD System), covers this in depth.

**Why it is needed.** A compromised pipeline with apply rights is as dangerous as a compromised administrator.

<a id="sec_22_3_5"></a>

### 22.3.5 Machine Identities Inventory

**Definition.** A machine identity inventory lists every non-human identity, its owner, rights and last use.

**Purpose.** It shows which keys and roles exist and which can go.

**What it includes.** Cloud roles and keys. Service accounts. Pipeline trusts. Third-party integrations. Last-used data. Owners.

**Why it is needed.** Machine identities outnumber people many times. Without an inventory, nobody can remove the unused ones.

**Example.** The retailer’s infrastructure pipelines used federated job tokens from year 1. Plan roles were read-only; apply roles were limited to protected branches and environments.

> [!WARNING]
>
> ### Common Pitfall
>
> Any branch to production. A trust policy checks the repository but not the branch. A developer’s experimental branch applies to production by mistake. Match branch and environment in every trust condition.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how pipelines reach cloud accounts.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Stored keys in pipeline settings | Legacy pipelines | Simple; leak and rotation risk |
> | Federated tokens with trust conditions | Most pipelines | No stored keys; conditions to maintain |
> | Federated tokens with separate plan and apply roles | Infrastructure pipelines | Least privilege; more roles to manage |

<a id="sec-hardening"></a>

## 22.4 Hardening Hosts and Clusters

Systems should resist attack by default. This section describes hardening baselines and how to enforce them. <a href="#fig-22-4">Figure 22.4</a> stacks the hardening layers checked in pipelines.



<a id="fig-22-4"></a>

![Hardening in layers: image, host, cluster and admission, checked in pipelines](../../assets/diagrams/rendered/ch22-harden.png)

*Figure 22.4: Hardening in layers: image, host, cluster and admission, checked in pipelines*



<a id="sec_22_4_1"></a>

### 22.4.1 Hardening Baselines

**Definition.** A hardening baseline is the set of secure settings a type of system must have, often based on the <span data-source="cis-benchmarks">CIS Benchmarks</span>.

**Purpose.** It gives every system the same secure starting point.

**What it includes.** Baselines per operating system and platform. Settings for services, accounts, logging and kernel. Exceptions with reasons. The CIS Benchmarks, and older general guidance such as <span data-source="nist-sp-800-123">NIST SP 800-123</span> (2008) for servers.

**Why it is needed.** Hardening by hand after deployment is forgotten on the next build. Build baselines into images.

<a id="sec_22_4_2"></a>

### 22.4.2 Host Hardening

**Definition.** Host hardening removes unneeded software and services and locks down access and kernel settings.

**Purpose.** It reduces what an attacker can use.

**What it includes.** Minimal images. Disabled unused services. No direct login; brokered sessions as <a href="ch02-linux-and-cloud-administration.md#sec-linux-cloud-admin">Chapter 2</a> describes. Kernel settings. Mandatory access control. Host firewalls from <a href="ch15-linux-and-container-networking.md#sec-linux-container-networking">Chapter 15</a>.

**Why it is needed.** Every package on a host is something to patch and something to exploit. Ship less.

<a id="sec_22_4_3"></a>

### 22.4.3 Cluster Hardening

**Definition.** Cluster hardening secures the API server, kubelets, roles and network of Kubernetes clusters.

**Purpose.** It protects the control plane and the workloads on it.

**What it includes.** Private API endpoints. Role-based access with least privilege. Kubelet authentication. Encryption of secrets at rest. Audit logging. Network policies. The <span data-source="cis-kubernetes-benchmark">CIS Kubernetes Benchmark</span>, the NSA and CISA <span data-source="nsa-cisa-kubernetes-hardening-guide">Kubernetes Hardening Guide</span> (version 1.2, 2022) and, for containers in general, <span data-source="nist-sp-800-190">NIST SP 800-190</span> (2017).

**Why it is needed.** Cluster administrator rights given to pipelines or tools become the easiest path to everything. Scope them.

<a id="sec_22_4_4"></a>

### 22.4.4 Admission Controls

**Definition.** Admission controls check workloads when they are created and reject those that break rules.

**Purpose.** They enforce security for every deployment.

**What it includes.** Pod security standards. Rules against privileged pods and host access. Signed images only. Required resource limits. Built-in pod security admission and validating admission policies before an external engine. Policy engines.

**Why it is needed.** Rules in audit mode never stop anything. Move them to enforce after a measured period.

<a id="sec_22_4_5"></a>

### 22.4.5 Checking Baselines Continuously

**Definition.** Continuous baseline checks scan images, hosts and clusters against baselines and report drift.

**Purpose.** They show whether systems stay hardened.

**What it includes.** Image scanning in pipelines. Benchmark scans of nodes and clusters. Posture tools for cloud settings. Reports by owner. Fixes in code.

**Why it is needed.** A baseline checked once a year is a document. Checked in pipelines, it is a control.

**Example.** From year 2 the retailer’s base images followed CIS Benchmarks with recorded exceptions. Production clusters admitted only signed images from year 2. After the month 27 rebuild exercise, they also admitted images only from approved registries. The *Cloud and Network Architecture Handbook*, <a href="ch19-diagnosing-infrastructure.md#sec-diagnosing-infrastructure">Chapter 19</a> (Identity, Access and Security by Design), describes the change.

<a id="tbl-22-2"></a>



Table 22.2: Market examples of admission policy engines and scanners (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Policy engines for admission | <span data-product="kyverno">Kyverno</span>, <span data-product="open-policy-agent">Open Policy Agent</span> | Policy language and scope |
| Image and configuration scanning | <span data-product="trivy">Trivy</span>, <span data-product="kube-bench">kube-bench</span> | What is scanned and against which benchmarks |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Audit mode forever. A team deploys admission rules in audit mode to avoid breaking teams. Two years later, they still only log, and privileged pods keep appearing. Plan the move to enforce with dates.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how hardening exceptions are handled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Informal agreement | Small teams | Fast; forgotten exceptions |
> | Recorded exceptions with owners and expiry | Most estates | Traceable; process to run |
> | Exceptions only through security approval | Regulated estates | Strong control; slower delivery |

<a id="sec-patching"></a>

## 22.5 Patching Windows and Immutable Rollouts

New vulnerabilities appear weekly. This section describes how patching keeps pace. <a href="#fig-22-5">Figure 22.5</a> patches by building a new image, testing it and replacing in rings.



<a id="fig-22-5"></a>

![Patching by rebuild: new image, test, rings, replace](../../assets/diagrams/rendered/ch22-patch.png)

*Figure 22.5: Patching by rebuild: new image, test, rings, replace*



<a id="sec_22_5_1"></a>

### 22.5.1 Patch Targets

**Definition.** Patch targets set how quickly fixes must be applied, by severity and exposure.

**Purpose.** They make patching measurable.

**What it includes.** Days to patch by severity. Shorter targets for exposed systems and for vulnerabilities in a known-exploited catalogue, such as CISA’s <span data-source="cisa-kev">KEV catalog</span>. Severity from the vendor or the issuing authority, because since April 2026 many CVEs carry no NVD score. Exceptions with compensating controls. Reports of compliance.

**Why it is needed.** A target without measurement is a wish. Report patch age per system.

<a id="sec_22_5_2"></a>

### 22.5.2 Immutable Rollouts

**Definition.** Immutable rollouts patch by replacing instances with new ones built from updated images.

**Purpose.** They patch quickly and consistently, without drift.

**What it includes.** Scheduled rebuilds of base images. Rolling replacement of nodes and instances. Container redeploys. Canary pools. Rollback by redeploying the previous image.

**Why it is needed.** Patching in place makes each server different. Replacement makes every server the same.

<a id="sec_22_5_3"></a>

### 22.5.3 Patching Long-Lived Servers

**Definition.** Patching long-lived servers updates systems that cannot yet be replaced, such as databases or licensed software.

**Purpose.** Some systems will stay mutable for a while.

**What it includes.** Configuration management for updates. Maintenance windows. Clustered services patched node by node. Backups before patching. Plans to make them replaceable.

**Why it is needed.** Long-lived servers patch slowest. Track them separately and shrink their number.

<a id="sec_22_5_4"></a>

### 22.5.4 Maintenance Windows

**Definition.** Maintenance windows are agreed times when changes that may disrupt service are allowed.

**Purpose.** They balance patch speed with business needs.

**What it includes.** Windows per system class. Freeze periods such as peak season. Emergency rules for critical flaws. Communication to owners.

**Why it is needed.** Freezes that block all patching for two months leave known flaws open. Allow emergency patches during freezes.

<a id="sec_22_5_5"></a>

### 22.5.5 Emergency Patching

**Definition.** Emergency patching applies fixes for critical, exploited vulnerabilities faster than the normal cycle.

**Purpose.** Some flaws cannot wait for the scheduled rebuild.

**What it includes.** Triggers by severity and exploitation. Out-of-cycle rebuilds. Faster rings. Temporary mitigations. Communication.

**Why it is needed.** Emergency paths used for the first time in an emergency fail. Rehearse them.

**Example.** The retailer rebuilt container base images and server images weekly, with a 48-hour emergency path. Cloud workloads were redeployed within 14 days, the target in the *Security Architecture Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security) (Platform and Workload Security). Known-exploited vulnerabilities were fixed within 7 days on internet-facing systems and 14 days elsewhere.

> [!WARNING]
>
> ### Common Pitfall
>
> The two-month freeze. A peak-season freeze blocks all changes, including patches. A critical flaw is published in week two and stays open for seven weeks. Allow tested emergency patches during freezes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how servers are patched.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In place by hand | A few legacy servers | Familiar; slow and inconsistent |
> | In place by configuration management | Long-lived servers | Consistent; drift still possible |
> | By rebuild and replacement | Cloud and container estates | Fast and uniform; needs immutable design |

<a id="sec-removing-keys"></a>

## 22.6 Worked Example — Removing 380 Long-Lived Keys

**Context and constraints.** In year 1 the security team’s entitlement analysis found 380 long-lived cloud access keys, 112 unused for 90 days. The *Security Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture) (Cloud Security Architecture), records the outcome: all human keys removed within six months. The infrastructure teams had to replace the keys without breaking the systems that used them.

**Approach.** The teams built an inventory from the provider’s key reports and last-used data, then classified keys by user. Each class got a replacement path.

<a id="tbl-22-3"></a>



Table 22.3: The retailer’s long-lived keys and their replacements

| Key holder | Keys | Replacement | Done by month 6 |
|:---|:---|:---|:---|
| Engineers on laptops | 141 | Single sign-on with short-lived credentials | 141 |
| Pipelines | 118 | Federated job tokens | 118 |
| Workloads on servers and clusters | 79 | Workload identity | 74 |
| Third-party tools without federation | 42 | Secrets manager, 90-day rotation | 36 kept, 6 removed |



**Decisions.** Unused keys were disabled first, then deleted after two weeks without complaint. Remaining third-party keys moved into the secrets manager with owners and rotation. Five workload keys on old servers waited for those servers’ migration. <a href="#fig-22-6">Figure 22.6</a> sets out the steps that removed the long-lived keys.



<a id="fig-22-6"></a>

![The removal path: inventory, classify by holder, replace by class, disable, wait, delete](../../assets/diagrams/rendered/ch22-keys.png)

*Figure 22.6: The removal path: inventory, classify by holder, replace by class, disable, wait, delete*



**Failure scenario.** In month 3, a key last used 91 days earlier was disabled under the 90-day unused threshold. It belonged to a quarterly job on a forgotten server that sent stock data to a supplier. The job failed on its next run, and the supplier’s forecast was late by two days.

**Outcome.** The unused threshold rose above one quarter, and keys were tagged with owners before disabling. By month 6 no human keys remained, and 41 machine keys remained, all in the secrets manager or awaiting migration. By year 3, 6 remained, each with an owner and a rotation date.

> [!NOTE]
>
> ### Review Checklist — Identity, Secrets and Hardening in Practice
>
> - □ Workloads use workload identity with one identity per workload.
> - □ Pipelines use federated tokens with trust conditions on branch and environment.
> - □ Plan roles are read-only; apply roles are limited to protected branches.
> - □ Plans for untrusted pull requests run only after a maintainer approves them.
> - □ Secrets live in a manager, are delivered at runtime and rotate without downtime.
> - □ A machine identity inventory shows owners, rights and last use.
> - □ Hosts and clusters follow baselines built into images and checked in pipelines.
> - □ Admission rules enforce pod security and signed images.
> - □ Patching is by scheduled rebuild, with an emergency path that has been rehearsed.

<a id="sec_22_7"></a>

## 22.7 Chapter Review

<a id="sec_22_7_1"></a>

### 22.7.1 Key Takeaways

- Workload identity and pipeline federation remove most stored keys.
- Secrets that remain belong in a manager, delivered at runtime and rotated.
- Hardening baselines are built into images and enforced by admission and checks.
- Patching works best by rebuilding and replacing, inside agreed windows.
- Removing keys needs an inventory, last-used data and a disable-then-delete path.

<a id="sec_22_7_2"></a>

### 22.7.2 Review Questions

1.  How many long-lived keys exist in your cloud accounts today, and who owns them?
2.  Which pipelines could deploy to production from any branch?
3.  Which secrets cannot be rotated without an outage?
4.  How old is the oldest unpatched server in your estate?
5.  Which admission rules are still in audit mode?

<a id="sec_22_8"></a>

## 22.8 Further Reading

- *Security Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture) (Cloud Security Architecture): identity and access in cloud estates.
- *Security Architecture Handbook*, [Chapter 9](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch09-workload-and-machine-identity.md#sec-workload-machine-identity) (Workload and Machine Identity): identities for workloads and machines.
- *Secure Software Delivery Handbook*, [Chapter 15](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd) (Securing the CI/CD System): protecting pipelines.
- <span data-source="cis-benchmarks">CIS Benchmarks</span>: hardening baselines.

---

← [21. Infrastructure for Self-Hosted Models and Agents](ch21-infrastructure-for-self-hosted-models-and-agents.md) · [Contents](../../README.md) · [23. Evolving Infrastructure Code](ch23-evolving-infrastructure-code.md) →
