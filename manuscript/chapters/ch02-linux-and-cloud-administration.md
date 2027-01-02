← [1. Infrastructure Engineering Foundations](ch01-infrastructure-engineering-foundations.md) · [Contents](../../README.md) · [3. Base Images for Servers and Containers](ch03-base-images-for-servers-and-containers.md) →

<a id="sec-linux-cloud-admin"></a>

# 2. Linux and Cloud Administration

Most cloud workloads, containers and network appliances run on Linux. Cloud services are controlled through command lines and APIs. Infrastructure engineers need both, even when most of their work is code. This chapter covers the Linux knowledge engineers use every week: processes, services, logs, storage and file systems. It then covers cloud command lines and APIs, and how administrators reach servers without shared keys. It closes with the retailer’s move from SSH keys to managed sessions.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Engineers cannot explain why a Linux server is slow or full.
> - Services fail at boot and nobody reads the logs.
> - Scripts call cloud consoles through screen scraping or copied commands.
> - Administrators share SSH keys or bastion accounts.
> - Former staff still have keys on production servers.

> [!TIP]
>
> ### Key Takeaway
>
> Linux skills remain essential under every layer of automation. Engineers read processes, services, logs and storage to diagnose systems and write good automation. Cloud command lines and APIs are the programmable face of the provider. Administrative access goes through identity, short-lived credentials and recorded sessions, never through shared keys.

<a id="sec-linux"></a>

## 2.1 Linux for Infrastructure Engineers

Linux underlies servers, containers, Kubernetes nodes and many network devices. This section describes the foundations engineers rely on. <a href="#fig-2-1">Figure 2.1</a> stacks the layers of a Linux system, from hardware to services.



<a id="fig-2-1"></a>

![Layers of a Linux system that engineers work with, from hardware to services](../../assets/diagrams/rendered/ch02-linux.png)

*Figure 2.1: Layers of a Linux system that engineers work with, from hardware to services*



<a id="sec_2_1_1"></a>

### 2.1.1 Distributions and Their Lifecycles

**Definition.** A Linux distribution is a packaged operating system made of the kernel, system tools, a package manager and a support lifecycle.

**Purpose.** Choosing distributions with known lifecycles keeps servers supported and patchable.

**What it includes.** Enterprise and community distributions. Release cycles and support periods. Package formats and repositories. Minimal and cloud images. Extended support offers. The *Enterprise Cloud Strategy Handbook*, <a href="ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">Chapter 20</a> (Infrastructure Standards and Lifecycle), sets the approved list.

**Why it is needed.** Many distributions in one estate multiply patch processes and skills. A short list, each with a known end of support, keeps the estate manageable.

<a id="sec_2_1_2"></a>

### 2.1.2 The File System Hierarchy

**Definition.** The file system hierarchy is the standard layout of directories in Linux systems, described by the <span data-source="fhs-3-0">Filesystem Hierarchy Standard</span>.

**Purpose.** It tells engineers and tools where to find binaries, configuration, data and logs.

**What it includes.** Configuration in /etc. Variable data and logs in /var. Programs in /usr. Temporary files in /tmp. Mount points for data volumes. Home directories in /home.

**Why it is needed.** Applications that write data into the root file system fill it and stop the server. Separate volumes for data and logs protect the system.

<a id="sec_2_1_3"></a>

### 2.1.3 Users, Groups and Permissions

**Definition.** Linux permissions control which users and groups may read, write or execute each file and run each process.

**Purpose.** They limit what a compromised process or account can do.

**What it includes.** Users and groups. File modes and ownership. Privilege escalation through sudo, with rules per group. Service accounts without login shells. Mandatory access control, such as SELinux or AppArmor.

**Why it is needed.** Services that run as root turn every flaw into full control. Dedicated users and mandatory access control limit the damage.

<a id="sec_2_1_4"></a>

### 2.1.4 Packages and Patching

**Definition.** Package management is the installation, update and removal of software through the distribution’s package manager.

**Purpose.** It keeps software consistent and patchable.

**What it includes.** Package managers and repositories. Mirrors or proxies for internal use. Pinned versions for critical packages. Automatic security updates where safe. Reboots for kernel updates, or live patching.

**Why it is needed.** Software installed by copying binaries cannot be patched by the package manager. Vulnerability scanners and patch tools then miss it.

<a id="sec_2_1_5"></a>

### 2.1.5 Kernel Parameters and Limits

**Definition.** Kernel parameters and limits are the tunable settings that control how the kernel handles memory, networking and resources.

**Purpose.** They let engineers fit a system to its load.

**What it includes.** Network buffers and connection limits. File handle and process limits. Memory overcommit and swap. Settings stored in configuration files, not set by hand. Settings applied through configuration management or images.

**Why it is needed.** Settings changed by hand during an incident are lost at the next rebuild. Every tuning belongs in code with a reason.

**Example.** In year 1, about 70 % of the retailer’s 1,190 data centre servers ran Linux on four distributions. The rest ran Windows Server. By year 3, the estate used two Linux distributions.

> [!WARNING]
>
> ### Common Pitfall
>
> Tuning by folklore. Engineers copy kernel settings from old forums without measuring. One setting doubles memory use and nobody knows why it is there. Change a parameter only with a measurement, a reason and a record in code.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how many Linux distributions the estate supports.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One distribution | Small estates and platforms with few special needs | Simplest; some software may not support it |
> | Two distributions | Most estates, one enterprise and one community or minimal | Covers most needs; two patch processes |
> | Several distributions | Estates with vendor-certified appliances | Fits vendors; multiplies skills and patching |

<a id="sec-processes-services-logs"></a>

## 2.2 Processes, Services and Logs

Diagnosis starts with what runs on a system and what it says. This section covers processes, services and logs. <a href="#fig-2-2">Figure 2.2</a> shows a service started, supervised and observed on a host.



<a id="fig-2-2"></a>

![How a service is started, supervised and observed on a Linux host](../../assets/diagrams/rendered/ch02-services.png)

*Figure 2.2: How a service is started, supervised and observed on a Linux host*



<a id="sec_2_2_1"></a>

### 2.2.1 Processes and Resources

**Definition.** A process is a running program with its own memory, open files and resource use.

**Purpose.** Understanding processes lets engineers find what consumes a system.

**What it includes.** Process lists and trees. CPU, memory, input and output per process. Open files and sockets. Signals for stopping and reloading. Control groups that limit resources.

**Why it is needed.** A server at full CPU is a symptom. Finding the process, then the thread, then the call is the diagnosis.

<a id="sec_2_2_2"></a>

### 2.2.2 Services under systemd

**Definition.** A service is a long-running process started and supervised by the init system, which is <span data-source="systemd-documentation">systemd</span> on most distributions.

**Purpose.** Supervision restarts failed services and orders their start-up.

**What it includes.** Unit files that describe services, dependencies and limits. Restart policies. Start order and targets. Timers instead of scheduled jobs. Security settings in units, such as private temporary directories and read-only paths.

**Why it is needed.** Services started from shell scripts at boot are not restarted when they fail. Unit files make failure handling explicit.

<a id="sec_2_2_3"></a>

### 2.2.3 Logs and the Journal

**Definition.** System logs are the records of events written by the kernel, the init system and services.

**Purpose.** They show what happened before and during a failure.

**What it includes.** The systemd journal and its queries. Traditional log files under /var/log. Rotation and retention. Structured fields, such as unit and priority. Forwarding to a central platform.

**Why it is needed.** Logs kept only on the server vanish when it is rebuilt or compromised. Central collection keeps them for diagnosis and investigation.

<a id="sec_2_2_4"></a>

### 2.2.4 Scheduled Work

**Definition.** Scheduled work is the set of jobs that run at set times on a system.

**Purpose.** It runs maintenance and batch tasks without people.

**What it includes.** Timers or cron entries. Locks against overlapping runs. Logging of results. Alerts for failures. Movement of scheduled work to platform schedulers where possible.

**Why it is needed.** Scheduled jobs on single servers stop silently when the server is replaced. Inventory them before rebuilding.

<a id="sec_2_2_5"></a>

### 2.2.5 Time Synchronization

**Definition.** Time synchronization keeps system clocks aligned with reference time sources.

**Purpose.** Correct time is needed for logs, certificates, tokens and distributed systems.

**What it includes.** A time service on every host. Provider time sources in the cloud. Internal sources for data centres. Monitoring of clock offset. Time zones set to UTC on servers.

**Why it is needed.** Clocks that drift a few minutes break token validation and make logs impossible to correlate. Monitor offset like any other metric.

**Example.** The retailer found 140 cron jobs on data centre servers during the exit inventory. Eleven had failed silently for months, including a nightly price file export to two stores.

> [!WARNING]
>
> ### Common Pitfall
>
> Logs that stay on the box. A server fails and is replaced automatically. Its logs, which held the cause, are gone. Forward logs centrally from every server and container before anything else.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where scheduled jobs run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Timers on individual servers | Legacy systems that will retire | Simple; invisible and fragile |
> | A central scheduler | Batch work across many systems | Visible and monitored; another product to run |
> | Platform jobs in Kubernetes | Containerized work | Uses the platform’s scaling and logs; needs containerization |

<a id="sec-storage"></a>

## 2.3 Storage and File Systems on Linux

Storage problems are among the most common causes of outages. This section describes how Linux presents and manages storage. <a href="#fig-2-3">Figure 2.3</a> stacks the storage layers from devices to mounted file systems.



<a id="fig-2-3"></a>

![Linux storage stack from devices to mounted file systems](../../assets/diagrams/rendered/ch02-storage.png)

*Figure 2.3: Linux storage stack from devices to mounted file systems*



<a id="sec_2_3_1"></a>

### 2.3.1 Block Devices and Volumes

**Definition.** A block device is a disk or cloud volume that the kernel reads and writes in blocks.

**Purpose.** It is the base on which file systems and databases store data.

**What it includes.** Local disks and cloud block volumes. Device names and stable identifiers. Volume performance classes. Attaching and detaching volumes. Snapshots at the provider level.

**Why it is needed.** Device names can change between boots. Mount by stable identifiers or labels, or the server may mount the wrong disk.

<a id="sec_2_3_2"></a>

### 2.3.2 Logical Volume Management

**Definition.** <span data-term="logical-volume-management">Logical volume management</span> is a layer that groups block devices and divides them into resizable volumes.

**Purpose.** It lets engineers grow storage without repartitioning.

**What it includes.** Physical volumes, volume groups and logical volumes. Online growth. Snapshots for backups. Striping across devices. Use mainly on long-lived servers.

**Why it is needed.** In the cloud, a resized volume often replaces logical volume management. Keep it simple on immutable servers.

<a id="sec_2_3_3"></a>

### 2.3.3 File Systems

**Definition.** A file system organizes data on a volume into files and directories.

**Purpose.** Its choice affects reliability, performance and recovery.

**What it includes.** Journaling file systems, such as ext4 and XFS. Copy-on-write file systems. Mount options for performance and safety. Checks and repairs. Quotas.

**Why it is needed.** Filling a file system to 100 % stops databases and logging. Alert at 80 % and grow early.

<a id="sec_2_3_4"></a>

### 2.3.4 Network File Systems

**Definition.** Network file systems present remote storage as a local directory.

**Purpose.** They share files among servers.

**What it includes.** NFS and SMB. Managed file services in the cloud. Mount options for timeouts and retries. Locking behaviour. Performance limits per share.

**Why it is needed.** Applications that hang on a stuck network mount block whole servers. Use timeouts and prefer object storage for new designs.

<a id="sec_2_3_5"></a>

### 2.3.5 Disk Space and Inodes

**Definition.** Disk space and inode monitoring tracks the space and the number of files a file system can still hold.

**Purpose.** It warns before a file system fills.

**What it includes.** Space and inode use per mount. Growth trends. Large and old files. Deleted files still held open by processes. Log rotation checks.

**Why it is needed.** A disk can be full with space left when inodes run out. Many tiny files cause it, often from a runaway job.

**Example.** In year 2, a store server stopped accepting price files because its inodes ran out. A failed clean-up job had left 2.8 million small temporary files.

> [!WARNING]
>
> ### Common Pitfall
>
> Data on the root volume. An application writes uploads to its own directory on the root volume. One busy day fills it, and the server cannot write logs or boot cleanly. Put data and logs on separate volumes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how servers get more storage.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Resize the cloud volume | Cloud servers with single data volumes | Simple and online; provider limits apply |
> | Logical volume management | Long-lived servers with several disks | Flexible; more layers to manage |
> | Move data to managed storage | Data that grows without limit | Removes the problem; needs application changes |

<a id="sec-cloud-cli-api"></a>

## 2.4 Cloud Command Lines and APIs

Cloud providers expose every service through APIs. This section describes how engineers use command lines, APIs and software development kits. <a href="#fig-2-4">Figure 2.4</a> shows every cloud tool reaching the provider through the same authenticated APIs.



<a id="fig-2-4"></a>

![All cloud tools reach the provider through the same authenticated APIs](../../assets/diagrams/rendered/ch02-api.png)

*Figure 2.4: All cloud tools reach the provider through the same authenticated APIs*



<a id="sec_2_4_1"></a>

### 2.4.1 Cloud APIs

**Definition.** A cloud API is the programmable interface through which every provider service is created, changed and read.

**Purpose.** It is the single path for consoles, scripts and tools.

**What it includes.** REST or RPC endpoints per service. Authentication and request signing. Rate limits and quotas. Eventual consistency of reads after writes. Audit logs of every call.

**Why it is needed.** Scripts that ignore rate limits fail at scale. Retries with backoff are part of every call.

<a id="sec_2_4_2"></a>

### 2.4.2 Command Line Tools

**Definition.** Cloud command line tools are the provider programs that call APIs from a shell.

**Purpose.** They let engineers explore and automate quickly.

**What it includes.** Provider command lines for each cloud. Output formats, such as JSON, for scripting. Profiles for accounts and roles. Query filters. Use in pipelines with workload identities.

**Why it is needed.** Commands copied into runbooks become hidden infrastructure code. Repeated commands belong in modules or scripts with reviews.

<a id="sec_2_4_3"></a>

### 2.4.3 Software Development Kits

**Definition.** A software development kit is a library that wraps a provider’s API for a programming language.

**Purpose.** It supports automation that is too complex for shell scripts.

**What it includes.** Kits for common languages. Pagination and retries handled by the kit. Typed requests and responses. Credentials from the environment. Tests with mocked or recorded responses.

**Why it is needed.** Automation that grows in shell scripts becomes hard to test. A program with a kit and unit tests is safer beyond a few dozen lines.

<a id="sec_2_4_4"></a>

### 2.4.4 Read-Only Exploration

**Definition.** Read-only exploration is the use of command lines and queries to inspect the estate without changing it.

**Purpose.** It supports diagnosis and inventory without risk.

**What it includes.** Read-only roles for engineers by default. Resource graph or inventory queries. Saved queries for common questions. Exports to the inventory.

**Why it is needed.** Engineers with write access by default make mistakes during exploration. Read-only by default and elevation for changes removes that risk.

<a id="sec_2_4_5"></a>

### 2.4.5 Credentials for Tools

**Definition.** Credentials for tools are the identities and tokens that command lines and scripts use.

**Purpose.** They decide what a tool can do and for how long.

**What it includes.** Single sign-on for engineers. Workload identities for pipelines. Short-lived tokens. No access keys in files or environment variables on laptops. Rotation for any remaining keys. <a href="ch22-identity-secrets-and-hardening-in-practice.md#sec-identity-secrets-hardening">Chapter 22</a> covers workload identity.

**Why it is needed.** A long-lived key in a script leaks through repositories and logs. Short-lived tokens expire before most leaks are found.

**Example.** The retailer’s engineers used the provider command line through single sign-on profiles from year 1. Read-only roles were the default; write roles required elevation for one hour.

<a id="tbl-2-1"></a>



Table 2.1: Market examples of command lines, resource queries and server distributions (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Cloud command lines | <span data-product="aws-cli">AWS CLI</span>, <span data-product="azure-cli">Azure CLI</span>, <span data-product="google-cloud-cli">Google Cloud CLI</span>, <span data-product="oci-cli">OCI CLI</span> | Services covered, output and query syntax |
| Resource query services | <span data-product="aws-config">AWS Config</span>, <span data-product="azure-resource-graph">Azure Resource Graph</span>, <span data-product="google-cloud-asset-inventory">Google Cloud Asset Inventory</span> | Query language, history and coverage |
| Linux distributions for servers | <span data-product="debian">Debian</span>, <span data-product="rhel">Red Hat Enterprise Linux</span>, <span data-product="sles">SUSE Linux Enterprise Server</span>, <span data-product="ubuntu">Ubuntu</span> | Support periods, certification and subscription |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Console automation. A team automates a task by recording clicks in a browser tool. The console changes and the automation breaks silently. Use the provider’s API, command line or infrastructure code instead.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how engineers automate beyond infrastructure code.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Shell scripts with the command line | Short tasks and exploration | Fast to write; hard to test at size |
> | Programs with an SDK | Complex automation | Testable and robust; needs programming skills |
> | Infrastructure code modules | Repeated resource changes | Reviewed and planned; not suited to one-off tasks |

<a id="sec-admin-access"></a>

## 2.5 Administrative Access: Bastions and Managed Sessions

Administrators must reach servers for diagnosis and repair. This section describes how to give that access without shared keys. <a href="#fig-2-5">Figure 2.5</a> replaces keys on servers with identity and managed sessions.



<a id="fig-2-5"></a>

![Administrative access through identity and managed sessions instead of keys on servers](../../assets/diagrams/rendered/ch02-access.png)

*Figure 2.5: Administrative access through identity and managed sessions instead of keys on servers*



<a id="sec_2_5_1"></a>

### 2.5.1 Bastion Hosts

**Definition.** A <span data-term="bastion-host">bastion host</span> is a hardened server that administrators pass through to reach servers in a private network.

**Purpose.** It concentrates administrative access in one controlled point.

**What it includes.** A small, hardened server in a management network. Inbound access only from known places. Multifactor authentication. Logging of connections. Forwarding of connections to target servers.

**Why it is needed.** A bastion becomes a target and a bottleneck. Keys copied to it for convenience undo its purpose.

<a id="sec_2_5_2"></a>

### 2.5.2 Managed Sessions

**Definition.** A <span data-term="managed-session">managed session</span> is a provider or third-party service that opens an administrative shell on a server through an agent, authorized by identity.

**Purpose.** It removes inbound SSH ports and long-lived keys.

**What it includes.** An agent on each server, connecting outward. Authorization by roles in the directory. Short sessions with automatic expiry. Recording of commands or full sessions. Port forwarding for tools that need it.

**Why it is needed.** Managed sessions depend on the agent and the service. A break-glass path is needed for when the agent fails.

<a id="sec_2_5_3"></a>

### 2.5.3 SSH Certificates

**Definition.** SSH certificates are short-lived credentials signed by a certificate authority that servers trust instead of individual public keys.

**Purpose.** They give SSH access without distributing keys to servers.

**What it includes.** A certificate authority trusted by servers. Certificates issued after single sign-on. Lifetimes of hours. Principals mapped to roles. Revocation by expiry.

**Why it is needed.** Authorized key files collect keys for years. Certificates that expire in hours remove the clean-up problem.

<a id="sec_2_5_4"></a>

### 2.5.4 Windows Administration

**Definition.** Windows administration is the remote management of Windows servers through remote desktop, remote shells and management tools.

**Purpose.** It applies the same identity and session rules to Windows servers.

**What it includes.** Remote shells over secure channels. Remote desktop through gateways or managed sessions. Group policy and configuration management. Local administrator password rotation. Session recording.

**Why it is needed.** Shared local administrator passwords spread an attacker across every server. Unique, rotated passwords stop that movement.

<a id="sec_2_5_5"></a>

### 2.5.5 Break-Glass Server Access

**Definition.** Break-glass server access is the emergency path to a server when normal access fails.

**Purpose.** It allows repair when the identity provider, agent or network is down.

**What it includes.** Serial or console access through the provider. Sealed credentials in a vault with two-person access. Alerts on use. Review after every use. Regular tests.

**Why it is needed.** An emergency path that is never tested fails during the emergency. Test it twice a year.

**Example.** In year 1, the retailer ran four bastion hosts with shared accounts. Audit found about 2,300 public keys in authorized key files on Linux servers. About 310 belonged to former staff or contractors.

<a id="tbl-2-2"></a>



Table 2.2: Market examples of managed session and access platforms (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Provider managed sessions | <span data-product="aws-systems-manager-session-manager">AWS Systems Manager Session Manager</span>, <span data-product="azure-bastion">Azure Bastion</span>, <span data-product="google-cloud-iap">Google Cloud Identity-Aware Proxy</span> | Supported systems, recording and port forwarding |
| Access platforms across estates | <span data-product="hashicorp-boundary">HashiCorp Boundary</span>, <span data-product="teleport">Teleport</span> | Protocols, certificate handling and licence |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The forever key. An engineer’s public key stays on hundreds of servers years after they leave. Nobody can say which keys are still used. Replace keys with managed sessions or short-lived certificates.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how administrators reach servers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Bastion with individual keys | Small estates with few administrators | Familiar; key clean-up is manual |
> | SSH certificates from single sign-on | Linux estates needing SSH tools | No key distribution; needs a certificate authority |
> | Managed sessions without inbound ports | Cloud and hybrid estates | Strongest control; depends on agents and the service |

*Developed as a case:* [Ten images instead of fifty-eight, SSH keys replaced by sessions, and servers that booted without a name](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/images-and-access/index.html).

<a id="sec-managed-sessions"></a>

## 2.6 Worked Example — Replacing SSH Keys with Managed Sessions

**Context and constraints.** In year 1 the retailer’s security team found shared bastion accounts and about 2,300 authorized SSH keys on Linux servers. About 310 keys belonged to former staff or contractors. The landing zone already denied inbound SSH from the internet. Data centre servers would retire within three years.

**Approach.** The cloud foundation and server operations teams chose different paths by place. Cloud servers moved to the provider’s managed sessions. Data centre and store servers received SSH certificates signed after single sign-on. Windows servers used managed sessions or a remote desktop gateway.

<a id="tbl-2-3"></a>



Table 2.3: The retailer’s server access methods after the change

| Place | Servers | Method | Inbound SSH after |
|:---|:---|:---|:---|
| Primary cloud | About 450 | Provider managed sessions | Closed |
| Data centre | About 830 Linux and about 360 Windows | SSH certificates, 8-hour lifetime; gateway for Windows | From management network only |
| Stores | 260 | SSH certificates through the store management service | From management network only |
| Colocation | About 40 in year 1, in a cluster sized for 140 | SSH certificates | From management network only |



**Decisions.** Authorized key files were emptied by configuration management after each server group moved. Sessions were recorded and kept for one year. Break-glass access used the provider’s serial console and sealed credentials in the vault. The four bastions were retired in month 16. <a href="#fig-2-6">Figure 2.6</a> shows the retailer’s access after the change and the break-glass path.



<a id="fig-2-6"></a>

![The retailer’s administrative access after the change: identity first, no keys on servers. Dashed: the break-glass path](../../assets/diagrams/rendered/ch02-sessions.png)

*Figure 2.6: The retailer’s administrative access after the change: identity first, no keys on servers. Dashed: the break-glass path*



**Failure scenario.** In month 13 the session agent on 60 cloud servers stopped after an operating system update changed a path. Engineers could not open sessions during a disk incident on one of them. The break-glass path worked, but took 40 minutes because only two people knew the procedure.

**Outcome.** The agent became part of the image tests, with a check after every update. The break-glass procedure went into the runbooks and was tested twice a year. By month 18, no authorized keys remained on servers. Administrative sessions dropped from about 1,900 a month to about 700, because read-only tools answered most questions.

> [!NOTE]
>
> ### Review Checklist — Linux and Cloud Administration
>
> - □ Servers run supported distributions from a short approved list.
> - □ Data and logs live on separate volumes from the operating system.
> - □ Services are supervised by the init system with restart policies in code.
> - □ Logs from every server and container go to a central platform.
> - □ Clocks are synchronized and their offset is monitored.
> - □ Automation uses APIs, command lines or SDKs with retries, not consoles.
> - □ No long-lived cloud keys or SSH keys are stored on workstations or servers.
> - □ Administrative access uses identity, short-lived credentials and recorded sessions, with a tested break-glass path.

*Developed as a case:* [Ten images instead of fifty-eight, SSH keys replaced by sessions, and servers that booted without a name](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/images-and-access/index.html).

<a id="sec_2_7"></a>

## 2.7 Chapter Review

<a id="sec_2_7_1"></a>

### 2.7.1 Key Takeaways

- Linux skills remain essential under containers, clusters and appliances.
- Processes, services, logs and storage are where most diagnoses start.
- Cloud APIs are the single programmable face of providers, used by every tool.
- Read-only access by default and elevation for changes reduce mistakes.
- Managed sessions and SSH certificates replace shared bastions and long-lived keys.

<a id="sec_2_7_2"></a>

### 2.7.2 Review Questions

1.  How many Linux distributions run in your estate, and when does each lose support?
2.  Which of your servers keep their logs only locally?
3.  How many SSH keys are in authorized key files today, and whose are they?
4.  How do administrators reach a server when the identity provider is down?
5.  Which runbooks contain copied commands that should be code?

<a id="sec_2_8"></a>

## 2.8 Further Reading

- *Security Architecture Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security) (Platform and Workload Security): hardening and controls for hosts and workloads.
- <span data-source="fhs-3-0">Filesystem Hierarchy Standard</span>: the standard directory layout of Linux systems.
- <span data-source="systemd-documentation">systemd</span>: unit files, the journal and service supervision.
- <span data-source="nist-sp-800-123">NIST SP 800-123</span>: guidance on general server security.

---

← [1. Infrastructure Engineering Foundations](ch01-infrastructure-engineering-foundations.md) · [Contents](../../README.md) · [3. Base Images for Servers and Containers](ch03-base-images-for-servers-and-containers.md) →
