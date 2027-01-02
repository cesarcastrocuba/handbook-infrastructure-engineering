← [6. Modules, Environments and Repositories](ch06-modules-environments-and-repositories.md) · [Contents](../../README.md) · [8. Testing Infrastructure Code](ch08-testing-infrastructure-code.md) →

<a id="sec-config-images"></a>

# 7. Configuration Management and Image Pipelines

Infrastructure code creates servers; something must decide what runs inside them. Two approaches compete: configure each server after it starts, or bake everything into an image and replace the server to change it. Most estates use both. This chapter covers configuration management, golden images and the pipelines that build them. It then covers operating system images as code and immutable servers. It closes with the retailer’s single pipeline for server and container images.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Servers built from the same template behave differently after a few months.
> - Configuration management runs fail on some servers and nobody notices.
> - Each team builds its own virtual machine images by hand.
> - Server images for cloud, colocation and stores are built three different ways.
> - Patching means logging in to servers one by one.

> [!TIP]
>
> ### Key Takeaway
>
> Configuration management keeps long-lived servers in a declared state. Golden images move configuration to build time, so servers start ready and identical. An image pipeline builds, tests and publishes images for every platform from one definition. Operating system images defined as code go through the same reviews as other code. Immutable servers are replaced, not changed, which removes drift by design.

<a id="sec-configuration-management"></a>

## 7.1 Configuration Management

Configuration management tools keep servers in a declared state. This section describes how they work and where they still fit. <a href="#fig-7-1">Figure 7.1</a> shows a declared state applied to many servers, with change and failure reports.



<a id="fig-7-1"></a>

![Configuration management: a declared state applied to many servers, with reports of changes and failures](../../assets/diagrams/rendered/ch07-cm.png)

*Figure 7.1: Configuration management: a declared state applied to many servers, with reports of changes and failures*



<a id="sec_7_1_1"></a>

### 7.1.1 Configuration Management

**Definition.** <span data-term="configuration-management">Configuration management</span> is the practice of declaring the desired configuration of servers and applying it repeatedly with a tool.

**Purpose.** It keeps many servers consistent and corrects drift.

**What it includes.** Roles or recipes for packages, files, users and services. Inventory of target servers. Agent-based or agentless runs. Idempotent tasks. Reports of changes and failures.

**Why it is needed.** Servers configured by hand diverge within months. A declared configuration, applied regularly, keeps them aligned.

<a id="sec_7_1_2"></a>

### 7.1.2 Agent and Agentless Models

**Definition.** Agent-based tools run a process on each server that pulls configuration; agentless tools push configuration over remote connections.

**Purpose.** The model affects scale, security and network design.

**What it includes.** Agents that check in on a schedule. Push over SSH or remote management. Central servers or none. Credentials needed for each model. Behaviour when servers are unreachable.

**Why it is needed.** Agentless push needs inbound access to every server. Agents need outbound access and their own patching. Choose with the access model of <a href="ch02-linux-and-cloud-administration.md#sec-linux-cloud-admin">Chapter 2</a> in mind.

<a id="sec_7_1_3"></a>

### 7.1.3 Inventories

**Definition.** A configuration inventory is the list of servers and their groups that the tool targets.

**Purpose.** It decides which configuration reaches which server.

**What it includes.** Dynamic inventories from cloud and platform APIs. Groups by role, environment and location. Variables per group. No hand-kept lists.

**Why it is needed.** Hand-kept inventories miss new servers and keep retired ones. Dynamic inventories follow the estate.

<a id="sec_7_1_4"></a>

### 7.1.4 Roles and Reuse

**Definition.** Configuration roles are reusable units that configure one function, such as a web server or a monitoring agent.

**Purpose.** They let teams share configuration like modules.

**What it includes.** Roles per function. Variables with defaults. Tests in containers or virtual machines. Versions and owners. A shared role library.

**Why it is needed.** Copied playbooks diverge as quickly as copied servers. Shared, tested roles keep them aligned.

<a id="sec_7_1_5"></a>

### 7.1.5 Where Configuration Management Still Fits

**Definition.** The fit of configuration management is the set of systems where runtime configuration remains the best method.

**Purpose.** It focuses the tool where images and containers do not reach.

**What it includes.** Long-lived servers with vendor software. Network devices without image support. Configuration inside golden image builds. Store and data centre servers before retirement.

**Why it is needed.** Running configuration management on immutable servers adds a second source of truth. Use it at build time there, not at run time.

**Example.** In year 1 the retailer’s server operations team ran an agentless configuration tool against about 830 Linux servers in the data centre. Weekly runs failed on about 4 % of servers, often unnoticed for weeks.

<a id="tbl-7-1"></a>



Table 7.1: Market examples of configuration management and first-boot tools (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Configuration management | <span data-product="ansible">Ansible</span>, <span data-product="chef">Chef</span>, <span data-product="puppet">Puppet</span>, <span data-product="salt">Salt</span> | Agent model, language and scale |
| First-boot configuration | <span data-product="cloud-init">cloud-init</span> | Platforms and data sources supported |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Failures nobody reads. Configuration runs report failures by email to a shared mailbox. A security setting fails to apply on 40 servers for two months. Send failures to the owning team’s alerts and track them like incidents.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how long-lived servers are kept configured.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Manual changes with checklists | A handful of servers | No tooling; drift guaranteed |
> | Configuration management on a schedule | Long-lived servers in numbers | Consistent; runs and failures to watch |
> | Replace with images on change | Servers that can be rebuilt | No drift; needs image pipeline and stateless design |

<a id="sec-golden-images"></a>

## 7.2 Golden Images

A golden image carries configuration into the server before it starts. This section describes golden images and how to keep them few and fresh. <a href="#fig-7-2">Figure 7.2</a> builds one golden image from a base and roles for every platform.



<a id="fig-7-2"></a>

![A golden image built from a base and roles, then used on every platform](../../assets/diagrams/rendered/ch07-golden.png)

*Figure 7.2: A golden image built from a base and roles, then used on every platform*



<a id="sec_7_2_1"></a>

### 7.2.1 Golden Images

**Definition.** A <span data-term="golden-image">golden image</span> is a pre-built server image with the operating system, hardening and common agents already installed and configured.

**Purpose.** It makes new servers start ready and identical.

**What it includes.** An approved base operating system. Hardening settings. Monitoring, logging and security agents. Time, DNS and certificate settings. Labels with version, date and source.

**Why it is needed.** Servers that configure everything at first boot start slowly and fail differently. Golden images move that work to a tested build.

<a id="sec_7_2_2"></a>

### 7.2.2 Few Images, Many Uses

**Definition.** Keeping few golden images means building a small set of images and adding role-specific software at deploy time.

**Purpose.** It reduces the number of images to patch and test.

**What it includes.** One image per operating system and major version. Role software from packages or containers at start. Variants only for hardware or platform differences. A published list of supported images.

**Why it is needed.** An image per application multiplies patching by the number of applications. A few shared images keep the work bounded.

<a id="sec_7_2_3"></a>

### 7.2.3 Hardening in Images

**Definition.** Hardening in images is the application of security settings at build time, often following <span data-source="cis-benchmarks">CIS Benchmarks</span>.

**Purpose.** It gives every server a secure starting point.

**What it includes.** Disabled unused services. Secure kernel and network settings. Logging and auditing configuration. Removed default accounts. Scans against the chosen benchmark in the pipeline.

**Why it is needed.** Hardening applied after start can fail silently on some servers. Applied in the image, it is tested once and present everywhere.

<a id="sec_7_2_4"></a>

### 7.2.4 Image Freshness

**Definition.** Image freshness is how recently an image was rebuilt with current patches.

**Purpose.** It bounds how far behind new servers start.

**What it includes.** Monthly or weekly rebuilds. Emergency rebuilds for critical flaws. Expiry of old images in catalogues. Reports of servers running old images. <a href="ch03-base-images-for-servers-and-containers.md#sec-base-images">Chapter 3</a> describes patching by rebuilding.

**Why it is needed.** A golden image built a year ago starts every new server a year behind. Rebuild on a schedule and retire old images.

<a id="sec_7_2_5"></a>

### 7.2.5 First-Boot Configuration

**Definition.** First-boot configuration is the small set of instance-specific settings applied when a server starts from an image.

**Purpose.** It adapts a shared image to one server without baking secrets or names into it.

**What it includes.** Host names, network settings and disks. Enrolment in management and monitoring. Fetching of secrets with the instance identity. Role selection. A tool such as cloud-init.

**Why it is needed.** First-boot scripts that grow into full configuration bring back slow, variable starts. Keep them small.

**Example.** In year 1 the retailer had 17 server images, several built by hand. The target was four golden images: two Linux distributions, one Windows Server version and one store edge image.

> [!WARNING]
>
> ### Common Pitfall
>
> The image per app. Each team builds its own server image with its software inside. The estate soon has 60 images, most months old. Keep a few shared golden images and install role software at deploy time.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much goes into a golden image.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Base and hardening only | Many roles with frequent software changes | Few images; more work at start |
> | Base, hardening and common agents | Most estates | Ready servers; agents updated with images |
> | Full application in the image | Fleets of identical servers that scale out | Fast start; an image per application to patch |

*Developed as a case:* [Ten images instead of fifty-eight, SSH keys replaced by sessions, and servers that booted without a name](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/images-and-access/index.html).

<a id="sec-image-pipelines"></a>

## 7.3 Image Pipelines

Images need the same pipelines as code. This section describes how images are built, tested and published. <a href="#fig-7-3">Figure 7.3</a> follows an image through build, test and scan to each platform’s catalogue.



<a id="fig-7-3"></a>

![An image pipeline: build from code, test, scan, publish to each platform’s catalogue](../../assets/diagrams/rendered/ch07-pipeline.png)

*Figure 7.3: An image pipeline: build from code, test, scan, publish to each platform’s catalogue*



<a id="sec_7_3_1"></a>

### 7.3.1 Image Builds from Code

**Definition.** An image build from code is the automated creation of an image from a definition file kept in version control.

**Purpose.** It makes images reproducible and reviewable.

**What it includes.** Definitions for the base, roles and settings. Builds on clean, ephemeral runners. Pinned base versions and packages. Build logs kept with the image. Version numbers and dates.

**Why it is needed.** Images built by hand from a running server carry its history, logs and mistakes. Images built from code carry only what the definition says.

<a id="sec_7_3_2"></a>

### 7.3.2 Image Tests

**Definition.** Image tests boot an image and check that it behaves as expected.

**Purpose.** They catch broken images before servers use them.

**What it includes.** Boot tests on each target platform. Checks that agents start and report. Network and DNS checks. Benchmark scans. Application smoke tests for role images.

**Why it is needed.** An image that fails to boot on one platform can stop scaling for every service on it. Test on each target platform.

<a id="sec_7_3_3"></a>

### 7.3.3 Publishing to Catalogues

**Definition.** Publishing is the distribution of a tested image to the catalogues of each platform.

**Purpose.** It makes the same image available wherever servers start.

**What it includes.** Cloud machine image catalogues per region and account. Templates on virtual machine platforms. Edge image repositories. Sharing rules between accounts. Retention of previous versions for rollback.

**Why it is needed.** Images copied by hand to each region diverge. Publishing from the pipeline keeps every region on the same version.

<a id="sec_7_3_4"></a>

### 7.3.4 Image Promotion

**Definition.** Image promotion moves an image version from test to production catalogues after it passes checks.

**Purpose.** It limits the impact of a bad image.

**What it includes.** Channels such as test, candidate and production. Automatic promotion after time without problems. Pinning of critical services to known versions. Rollback by pointing to the previous version.

**Why it is needed.** Publishing straight to production means a bad image reaches every new server at once. Channels let early users catch problems.

<a id="sec_7_3_5"></a>

### 7.3.5 Ownership of Images

**Definition.** Image ownership assigns each image to a team that builds, tests and supports it.

**Purpose.** It keeps images current and answers questions about them.

**What it includes.** An owner per image family. Release notes. Support channels. Removal of unused images. A schedule published to users.

**Why it is needed.** Images without owners age quietly. Teams then build their own, and the number of images grows again.

**Example.** The retailer’s image pipeline published golden images to two cloud regions, the colocation hypervisor and the store image repository. Images moved from test to production channels after one week without problems.

<a id="tbl-7-2"></a>



Table 7.2: Market examples of machine image builders (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Machine image builders | <span data-product="aws-ec2-image-builder">AWS EC2 Image Builder</span>, <span data-product="azure-vm-image-builder">Azure VM Image Builder</span>, <span data-product="packer">Packer</span> | Platforms targeted, definition format and licence |
| Bootable container tooling | <span data-product="bootc">bootc</span> | Distributions supported and update model |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Published untested. An image goes straight from build to every catalogue. It contains a broken monitoring agent, and every new server starts invisible to operations. Boot-test on each platform and promote through channels.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how image versions reach production.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Latest image always | Very small estates | Simple; bad images spread at once |
> | Channels with timed promotion | Most estates | Early users catch problems; small delay |
> | Pinned versions per service | Critical services | Full control; services must update deliberately |

<a id="sec-os-images-as-code"></a>

## 7.4 Operating System Images as Code

Operating system images can be defined and versioned like application code. This section describes how. <a href="#fig-7-4">Figure 7.4</a> produces several output formats from one definition in Git.



<a id="fig-7-4"></a>

![One operating system definition in Git producing several output formats](../../assets/diagrams/rendered/ch07-osascode.png)

*Figure 7.4: One operating system definition in Git producing several output formats*



<a id="sec_7_4_1"></a>

### 7.4.1 Definitions as Code

**Definition.** An operating system image definition is the code that lists the base, packages, files and settings of an image.

**Purpose.** It lets reviewers see exactly what an image contains.

**What it includes.** Container build files or image builder definitions. Package lists with versions. Configuration files. Scripts with tests. Pull requests for every change.

**Why it is needed.** Image changes made in a builder’s console have no review and no history. Definitions in Git have both.

<a id="sec_7_4_2"></a>

### 7.4.2 Bootable Container Images in Practice

**Definition.** Bootable container images in practice are operating system images built with container tools and converted into disk or machine images.

**Purpose.** They give one build method for containers and hosts.

**What it includes.** A container build file starting from a bootable base. Push to a registry like any image. Conversion to cloud machine images and disk images. Host updates by pulling a new image. Signing and scanning in the same pipeline.

**Why it is needed.** Bootable container tooling is still young on some distributions. Pilot it on edge devices or nodes before servers with vendor software.

<a id="sec_7_4_3"></a>

### 7.4.3 Layering and Inheritance

**Definition.** Image layering builds role images from a shared base by adding layers.

**Purpose.** It lets one base fix reach every role image.

**What it includes.** A base layer with hardening. Role layers for monitoring, databases or web servers. Rebuild of role images when the base changes. Limits on layer depth.

**Why it is needed.** Deep inheritance chains make it hard to know where a setting came from. Two or three levels are enough.

<a id="sec_7_4_4"></a>

### 7.4.4 Reproducibility

**Definition.** Image reproducibility is the ability to build the same image content from the same definition at another time.

**Purpose.** It makes images verifiable and rebuilds predictable.

**What it includes.** Pinned base digests. Package repositories snapshotted by date. Fixed build tool versions. Comparison of package lists between builds.

**Why it is needed.** Builds that pull “latest” from repositories change content each day. Snapshots make the same definition produce the same image.

<a id="sec_7_4_5"></a>

### 7.4.5 Testing Definitions

**Definition.** Testing image definitions checks code changes before an image is built and published.

**Purpose.** It catches mistakes early and cheaply.

**What it includes.** Linting of build files. Policy checks for forbidden packages or settings. Quick container builds before full machine image builds. Tests that boot the result.

**Why it is needed.** Full machine image builds take long. Quick checks in pull requests save hours of failed builds.

**Example.** In year 2 the retailer moved its Linux golden images and store edge image to bootable container definitions. One definition per image produced cloud, hypervisor and edge formats.

> [!WARNING]
>
> ### Common Pitfall
>
> Repositories that move. An image definition installs packages from live repositories. Two builds a day apart differ, and a test passes on one and fails on the other. Snapshot package repositories by date for each build.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how operating system images are defined.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Machine image builder templates | Estates with mostly cloud and hypervisor targets | Mature tools; separate from container builds |
> | Bootable container definitions | Estates wanting one method for hosts and containers | One pipeline and registry; younger tooling |
> | Distribution installer files | Bare-metal fleets | Traditional and well understood; slower to iterate |

*Developed as a case:* [Ten images instead of fifty-eight, SSH keys replaced by sessions, and servers that booted without a name](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/images-and-access/index.html).

<a id="sec-immutable-servers"></a>

## 7.5 Immutable Servers

Immutable servers are replaced instead of changed. This section describes how to run them and what they need. <a href="#fig-7-5">Figure 7.5</a> replaces old instances with new ones from a new image.



<a id="fig-7-5"></a>

![Changing an immutable server group: new instances from a new image replace the old ones](../../assets/diagrams/rendered/ch07-immutable.png)

*Figure 7.5: Changing an immutable server group: new instances from a new image replace the old ones*



<a id="sec_7_5_1"></a>

### 7.5.1 Immutable Servers

**Definition.** An immutable server is a server that is never changed after it starts; every change creates a new server from a new image.

**Purpose.** It removes drift and makes rollback a redeploy.

**What it includes.** Servers in groups behind load balancers. New instances for every image or configuration change. Rolling or blue-green replacement. No login for changes. State kept outside the server.

**Why it is needed.** A server that is never changed is never different from its image. Diagnosis compares an image version, not a server’s history.

<a id="sec_7_5_2"></a>

### 7.5.2 State outside Servers

**Definition.** Keeping state outside servers means storing data, sessions and files in managed stores, not on instance disks.

**Purpose.** It makes servers replaceable at any time.

**What it includes.** Databases and caches as services. Object storage for files. Sessions in shared stores. Logs shipped off the server. Attached volumes only where needed, with clear ownership.

**Why it is needed.** A server with local data cannot be replaced without data loss. Moving state out is the main work of going immutable.

<a id="sec_7_5_3"></a>

### 7.5.3 Rolling Replacement

**Definition.** Rolling replacement swaps servers in a group in batches while the service stays up.

**Purpose.** It deploys new images without downtime.

**What it includes.** Batch sizes and pauses. Health checks before continuing. Automatic stop and rollback on failures. Minimum healthy capacity. Draining of connections.

**Why it is needed.** Replacement without health checks can roll a broken image across every server. Health checks are the safety net.

<a id="sec_7_5_4"></a>

### 7.5.4 Debugging without Changing

**Definition.** Debugging without changing is diagnosing immutable servers without altering them.

**Purpose.** It keeps servers identical to their image during investigation.

**What it includes.** Read-only managed sessions. Central logs and metrics. Removal of a suspect server from service for analysis. Snapshots for forensics. Fixes through a new image.

**Why it is needed.** A hot fix on one server makes it unique again. Fix the image and replace the server instead.

<a id="sec_7_5_5"></a>

### 7.5.5 Exceptions

**Definition.** Exceptions to immutability are servers that must be changed in place, such as some databases and vendor appliances.

**Purpose.** They need their own process until they can change.

**What it includes.** A list of exceptions with owners. Configuration management for them. Patch windows. Plans to replace or move them to managed services.

**Why it is needed.** Exceptions tend to grow. Review them each quarter and retire or rebuild what can be.

**Example.** By year 2 the retailer’s cloud servers outside Kubernetes ran in immutable groups. Patching a group meant publishing a new image and letting the rolling update replace instances.

> [!WARNING]
>
> ### Common Pitfall
>
> Immutable except at 2 am. A team runs immutable servers but fixes an incident by logging in and changing a file. The next scale-out starts servers without the fix and the incident returns. Fix the image and roll it out.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how cloud servers outside Kubernetes are updated.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Patch in place with configuration management | Long-lived servers with state | Familiar; drift and maintenance windows |
> | Rolling replacement from new images | Stateless server groups | No drift; needs state outside servers |
> | Move to containers or managed services | Workloads that can change | Removes server work; migration effort |

<a id="sec-one-pipeline"></a>

## 7.6 Worked Example — One Pipeline for Server and Container Images

**Context and constraints.** In year 1 the retailer built server images three ways. Cloud images used a machine image builder. Colocation templates were cloned by hand. Store edge images came from a supplier tool. The container base images of <a href="ch03-base-images-for-servers-and-containers.md#sec-base-images">Chapter 3</a> had their own pipeline. Two engineers maintained all images.

**Approach.** The observability and tooling team moved every Linux image to bootable container definitions in one repository. The same pipeline built container bases and host images, signed both and converted host images into each platform’s format. Windows Server images stayed on the machine image builder.

<a id="tbl-7-3"></a>



Table 7.3: The retailer’s image methods in year 1 and year 2

| Image | Year 1 method | Year 2 method | Rebuild |
|:---|:---|:---|:---|
| Linux golden images (2) | Builder and hand clones | Bootable container | Weekly, emergency within 48 hours |
| Windows Server golden image | Builder | Builder in the same pipeline | Weekly |
| Store edge image | Supplier tool | Bootable container | Weekly |
| Container bases (6) | Separate pipeline | Same pipeline | Weekly |



**Decisions.** Images moved through test, candidate and production channels. Boot tests ran on the cloud, the colocation hypervisor and a store test node before promotion. Package repositories were snapshotted for each build. <a href="#fig-7-6">Figure 7.6</a> shows one pipeline feeding four targets and the data source missing on one.



<a id="fig-7-6"></a>

![The retailer’s single image pipeline: one repository, one pipeline, four targets. Dashed: the data source missing on one platform](../../assets/diagrams/rendered/ch07-onepipe.png)

*Figure 7.6: The retailer’s single image pipeline: one repository, one pipeline, four targets. Dashed: the data source missing on one platform*



**Failure scenario.** In month 15 the first colocation virtual machines from the new pipeline started without host names or network settings. The first-boot tool had no data source enabled for the colocation hypervisor, because boot tests there used a pre-configured test network. Eight new servers for a warehouse integration had to be rebuilt by hand that night.

**Outcome.** Boot tests on each platform began to use the real provisioning path, including first-boot data. The team added a check that each image listed its enabled data sources. By the end of year 2 the estate had four server images and one pipeline, still run by two engineers. New server builds went from about 40 minutes of configuration after start to about 4 minutes.

> [!NOTE]
>
> ### Review Checklist — Configuration Management and Image Pipelines
>
> - □ Long-lived servers are configured by a tool, and failed runs alert the owning team.
> - □ Inventories come from platform APIs, not hand-kept lists.
> - □ A few golden images, hardened at build time, cover the server estate.
> - □ Images are built from code, boot-tested on every target platform and scanned.
> - □ Images move through channels, and previous versions remain for rollback.
> - □ Package repositories are snapshotted so builds are reproducible.
> - □ Stateless server groups are replaced from new images instead of being patched.
> - □ Exceptions to immutability are listed, owned and reviewed each quarter.

*Developed as a case:* [Ten images instead of fifty-eight, SSH keys replaced by sessions, and servers that booted without a name](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/images-and-access/index.html).

<a id="sec_7_7"></a>

## 7.7 Chapter Review

<a id="sec_7_7_1"></a>

### 7.7.1 Key Takeaways

- Configuration management keeps long-lived servers in a declared state.
- Golden images move configuration to build time and make servers start ready.
- Image pipelines build, test and publish one definition to every platform.
- Operating system images as code bring reviews, history and reproducibility to hosts.
- Immutable servers are replaced, not changed, once state lives outside them.

<a id="sec_7_7_2"></a>

### 7.7.2 Review Questions

1.  How many server images exist in your estate, and who owns each?
2.  What share of configuration runs failed last week, and who saw it?
3.  How long does a new server take from start to ready?
4.  Which platforms do your image tests boot on?
5.  Which servers would you still need to change by hand tomorrow?

<a id="sec_7_8"></a>

## 7.8 Further Reading

- *Secure Software Delivery Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security) (Container and Kubernetes Delivery Security): securing images in delivery.
- *Security Architecture Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security) (Platform and Workload Security): hardening hosts and workloads.
- <span data-source="cis-benchmarks">CIS Benchmarks</span>: consensus hardening guides for operating systems and platforms.
- <span data-source="morris-infrastructure-as-code">Kief Morris</span>, *Infrastructure as Code*: server images and immutable infrastructure.

---

← [6. Modules, Environments and Repositories](ch06-modules-environments-and-repositories.md) · [Contents](../../README.md) · [8. Testing Infrastructure Code](ch08-testing-infrastructure-code.md) →
