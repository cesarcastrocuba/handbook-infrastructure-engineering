← [2. Linux and Cloud Administration](ch02-linux-and-cloud-administration.md) · [Contents](../../README.md) · [4. Virtualization in Practice](ch04-virtualization-in-practice.md) →

<a id="sec-base-images"></a>

# 3. Base Images for Servers and Containers

Every server and container starts from an image. The image decides which software, libraries and vulnerabilities each workload inherits. A few well-kept base images make patching a routine rebuild. Many unmanaged images make it a hunt. This chapter covers minimal and distroless images, image-based operating systems and images for AI workloads. It then covers how images are built, signed and patched by rebuilding. It closes with the retailer’s weekly rebuild of container base images.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Teams build containers from any image they find on public registries.
> - Vulnerability scans report thousands of findings and nobody knows which matter.
> - Servers run images that were built years ago and patched by hand since.
> - GPU workloads need drivers and libraries that only one engineer can install.
> - Nobody can prove which pipeline built the image running in production.

> [!TIP]
>
> ### Key Takeaway
>
> A short list of base images, owned and rebuilt on a schedule, carries most of the estate’s software. Minimal images reduce what can break or be attacked. Image-based operating systems make hosts replaceable. Images are built by pipelines, signed and recorded with provenance. Patching becomes rebuilding and redeploying, measured in days.

<a id="sec-minimal-images"></a>

## 3.1 Minimal and Distroless Images

Smaller images carry fewer packages to patch and fewer tools for attackers. This section describes the options for container base images. <a href="#fig-3-1">Figure 3.1</a> orders the base image options from full distribution to empty image.



<a id="fig-3-1"></a>

![Container base image options, from full distribution to empty image, with what each removes](../../assets/diagrams/rendered/ch03-minimal.png)

*Figure 3.1: Container base image options, from full distribution to empty image, with what each removes*



<a id="sec_3_1_1"></a>

### 3.1.1 Base Images

**Definition.** A <span data-term="base-image">base image</span> is the image from which other images or servers are built, providing the operating system layer and common libraries.

**Purpose.** It concentrates shared software in one place that can be patched once.

**What it includes.** An operating system layer. Common libraries and certificates. Language runtimes in derived images. Labels with owner, version and source. A published update schedule.

**Why it is needed.** Every image inherits its base’s vulnerabilities. Patching one base and rebuilding fixes hundreds of images at once.

<a id="sec_3_1_2"></a>

### 3.1.2 Minimal Images

**Definition.** A minimal image is a base image with only the packages needed to run its workloads.

**Purpose.** It reduces vulnerabilities, size and start time.

**What it includes.** Slim variants of distributions. Removal of compilers, editors and documentation. A small set of runtime libraries. Regular scans to confirm what remains.

**Why it is needed.** Minimal images contain fewer findings, so real problems stand out. They also start faster and cost less to store and pull.

<a id="sec_3_1_3"></a>

### 3.1.3 Distroless Images

**Definition.** A distroless image contains an application’s runtime and libraries but no shell or package manager.

**Purpose.** It removes tools that attackers use after gaining a foothold.

**What it includes.** Runtime images for common languages. No shell, no package manager. Debug variants for diagnosis outside production. Ephemeral debug containers in Kubernetes. <a href="ch10-kubernetes-internals.md#sec-k8s-internals">Chapter 10</a> describes debugging nodes.

**Why it is needed.** Without a shell, engineers cannot exec into a container to look around. Ephemeral debug containers and good logs replace that habit.

<a id="sec_3_1_4"></a>

### 3.1.4 Hardened Image Catalogues

**Definition.** A hardened image catalogue is a curated set of minimal base images from a vendor or project, rebuilt often and published with provenance.

**Purpose.** It lets small teams use well-maintained images without building them.

**What it includes.** Images rebuilt when upstream fixes appear. Software bills of materials and signatures. Vulnerability statements. Support terms and licences. Mirroring into the internal registry.

**Why it is needed.** A hardened catalogue moves maintenance to a supplier. The enterprise still needs its own registry, policies and rebuilds of derived images.

<a id="sec_3_1_5"></a>

### 3.1.5 Multi-Stage Builds

**Definition.** A multi-stage build compiles software in one image and copies only the results into a smaller runtime image.

**Purpose.** It keeps build tools out of production images.

**What it includes.** A build stage with compilers and dependencies. A runtime stage from a minimal or distroless base. Copying only binaries and assets. Pinned base images by digest. Cached layers for speed.

**Why it is needed.** Images that ship compilers and package caches are larger and expose more. A runtime stage keeps only what runs.

**Example.** In year 1, the retailer found 41 different container base images in its registries. Many came from public registries without owners. The target was six owned base images.

<a id="tbl-3-1"></a>



Table 3.1: Market examples of hardened and minimal container images (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Hardened and minimal container images | <span data-product="chainguard-containers">Chainguard Containers</span>, <span data-product="docker-hardened-images">Docker Hardened Images</span>, <span data-product="red-hat-hardened-images">Red Hat Hardened Images</span> | Coverage, rebuild speed, licence and support |
| Open-source minimal images | <span data-product="distroless">Distroless</span>, <span data-product="wolfi">Wolfi</span> | Languages covered, build tooling and support |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Latest from anywhere. Teams build from public images tagged “latest”. A tag changes under them and a build breaks or pulls in a compromised layer. Use owned base images from the internal registry, pinned by digest.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where container base images come from.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Public images pinned by digest | Small estates with few images | No build effort; little control over updates |
> | A hardened catalogue mirrored internally | Most estates | Maintained images with provenance; subscription or licence terms |
> | Owned images built in house | Large estates with special needs | Full control; needs a team and pipelines |

*Developed as a case:* [Ten images instead of fifty-eight, SSH keys replaced by sessions, and servers that booted without a name](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/images-and-access/index.html).

<a id="sec-image-based-os"></a>

## 3.2 Image-Based Operating Systems

Hosts can also be treated as images. This section describes operating systems built to be replaced rather than updated in place. <a href="#fig-3-2">Figure 3.2</a> shows a new host image written beside the old one and switched at reboot.



<a id="fig-3-2"></a>

![Updating an image-based host: a new image is written beside the old one and the host switches at reboot](../../assets/diagrams/rendered/ch03-imageos.png)

*Figure 3.2: Updating an image-based host: a new image is written beside the old one and the host switches at reboot*



<a id="sec_3_2_1"></a>

### 3.2.1 Image-Based Operating Systems

**Definition.** An <span data-term="image-based-operating-system">image-based operating system</span> is an operating system installed and updated as a whole image, with a read-only system partition.

**Purpose.** It makes hosts identical, predictable and easy to roll back.

**What it includes.** A read-only root file system. Atomic updates to an inactive slot. Rollback to the previous image. Minimal packages and no package manager on the host. Configuration at boot from a declarative file.

**Why it is needed.** A host that cannot be changed by hand cannot drift. Debugging needs different habits, such as tools in containers.

<a id="sec_3_2_2"></a>

### 3.2.2 Container-Optimized Hosts

**Definition.** A container-optimized host is an image-based operating system designed only to run containers and Kubernetes.

**Purpose.** It reduces the attack surface and work of Kubernetes nodes.

**What it includes.** A minimal host with a container runtime. Kubernetes components or an API instead of SSH. Updates coordinated with the cluster. Provider-supplied node images in managed services.

**Why it is needed.** General-purpose distributions on nodes carry software that nobody uses. Container-optimized hosts carry only what nodes need.

<a id="sec_3_2_3"></a>

### 3.2.3 Bootable Container Images

**Definition.** Bootable container images are operating system images built and distributed with container tools and registries.

**Purpose.** They let teams use the same pipelines for host images and container images.

**What it includes.** Images defined in container build files. Storage in the same registries. Signing and scanning like application images. Installation to disk or cloud images. Updates by pulling a new image.

**Why it is needed.** Two pipelines for hosts and containers double the work. Bootable container images let one pipeline serve both. <a href="ch07-configuration-management-and-image-pipelines.md#sec-config-images">Chapter 7</a> describes the pipeline.

<a id="sec_3_2_4"></a>

### 3.2.4 Configuration at Boot

**Definition.** Configuration at boot is the declarative file that sets users, network, storage and services when an image-based host first starts.

**Purpose.** It replaces hand configuration with a reviewed definition.

**What it includes.** Provisioning files read at first boot. Users and keys or certificates. Network settings and host names. Services to start. Secrets fetched from a vault, not embedded.

**Why it is needed.** Secrets written into boot files leak through consoles and metadata services. Fetch them at run time with the host’s identity.

<a id="sec_3_2_5"></a>

### 3.2.5 Where Image-Based Hosts Fit

**Definition.** The fit of image-based hosts is the set of systems that benefit from being replaced rather than updated.

**Purpose.** It focuses the change on hosts where it pays.

**What it includes.** Kubernetes nodes. Edge and store devices. Appliances such as proxies and gateways. Build agents. Less fit for long-lived servers with installed vendor software.

**Why it is needed.** Converting every server at once stalls on vendor software. Starting with nodes and edge devices gives results quickly.

**Example.** In year 2, the retailer’s store edge clusters moved to an image-based operating system. Updates went to an inactive slot and rolled back automatically if the store node failed its health check.

<a id="tbl-3-2"></a>



Table 3.2: Market examples of container-optimized and image-based hosts (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Container-optimized and image-based hosts | <span data-product="bottlerocket">Bottlerocket</span>, <span data-product="fedora-coreos">Fedora CoreOS</span>, <span data-product="flatcar-container-linux">Flatcar Container Linux</span>, <span data-product="talos-linux">Talos Linux</span> | Management model, update method and support |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Mutable by habit. A team moves to an image-based host and then installs tools on it by remounting the root file system. The host drifts and updates fail. Put tools in containers and change hosts only through new images.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which hosts become image-based.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | None yet | Estates without Kubernetes or edge fleets | No change; drift remains |
> | Kubernetes nodes and edge devices | Most estates with clusters or many sites | High benefit where hosts are many and alike |
> | All hosts | Estates with modern software only | Uniform and replaceable; vendor software may not fit |

<a id="sec-ai-images"></a>

## 3.3 Images for AI Workloads and Local Models

AI workloads need drivers, libraries and sometimes model files. This section describes how to build images for them without losing control. <a href="#fig-3-3">Figure 3.3</a> stacks the layers of a GPU workload image, with the model kept outside.



<a id="fig-3-3"></a>

![Layers of an image for a GPU workload, with the model kept outside the image](../../assets/diagrams/rendered/ch03-aiimage.png)

*Figure 3.3: Layers of an image for a GPU workload, with the model kept outside the image*



<a id="sec_3_3_1"></a>

### 3.3.1 GPU Drivers and Runtimes

**Definition.** GPU drivers and runtimes are the kernel modules and user libraries that let software use accelerators.

**Purpose.** They must match the hardware, the host and the frameworks above them.

**What it includes.** Kernel drivers on the host. User-space runtime libraries in images. Version compatibility tables. Driver installation by operators on Kubernetes. <a href="ch21-infrastructure-for-self-hosted-models-and-agents.md#sec-self-hosted-ai-infrastructure">Chapter 21</a> covers GPU nodes.

**Why it is needed.** A driver update on the host can break every container built for the old version. Pin and test driver and runtime pairs together.

<a id="sec_3_3_2"></a>

### 3.3.2 Framework Images

**Definition.** Framework images are base images that contain machine learning frameworks and serving engines.

**Purpose.** They give data and AI teams a supported starting point.

**What it includes.** Vendor framework images or owned equivalents. Versions of frameworks, runtimes and Python. Scans and licences. Large sizes and caching on nodes. A rebuild schedule like other bases.

**Why it is needed.** Framework images are often several gigabytes and full of tools. Owning a few derived images keeps them patched and cached.

<a id="sec_3_3_3"></a>

### 3.3.3 Models Outside Images

**Definition.** Keeping models outside images means loading model files at start from a model registry or volume instead of building them into images.

**Purpose.** It separates model updates from software updates and keeps images small.

**What it includes.** A model registry or object storage. Download or mount at start. Checksums and signatures on model files. Caches on nodes. Access controls per model.

**Why it is needed.** Models baked into images make every model update a new image of many gigabytes. They also put models wherever images go.

<a id="sec_3_3_4"></a>

### 3.3.4 Images for Local and Developer Models

**Definition.** Images for local models are packaged runtimes that let engineers and edge devices run small open-weight models.

**Purpose.** They support testing and offline use under the same controls as other images.

**What it includes.** Approved runtimes for local inference. Model files from the approved catalogue. CPU and small GPU variants. Network limits for local agents. Licences of models.

**Why it is needed.** Engineers who download any model and runtime from the internet create unmanaged AI estates. Approved images give them a safe default.

<a id="sec_3_3_5"></a>

### 3.3.5 Enterprise AI Operating System Images

**Definition.** Enterprise AI operating system images are vendor distributions that bundle drivers, runtimes and model tools for AI hosts.

**Purpose.** They reduce integration work for dedicated AI servers.

**What it includes.** Bundled drivers and runtimes. Supported model tools. Vendor support terms. Update cycles tied to the vendor. Fit with existing image pipelines.

**Why it is needed.** Bundles save effort but add another image family. Weigh them against the enterprise’s standard host image.

**Example.** The retailer’s AI platform used two framework images, one for serving and one for batch work. Model files came from the model registry at start and were cached on nodes.

> [!WARNING]
>
> ### Common Pitfall
>
> Models in every image. A team builds each model version into its serving image. Images reach 30 gigabytes and node start-up takes 20 minutes. Load models from a registry and cache them on nodes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where model files live at run time.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Inside the image | Small models that rarely change | Simple deployment; large images and slow updates |
> | Downloaded at start from a registry | Most serving workloads | Small images; start-up depends on the registry |
> | Mounted from shared storage | Large models on many nodes | Fast start; shared storage becomes critical |

<a id="sec-building-signing"></a>

## 3.4 Building and Signing Images

Images must be built reproducibly and their origin proven. This section covers image pipelines, signatures and provenance. <a href="#fig-3-4">Figure 3.4</a> follows an image from source through build, signing and verification to admission.



<a id="fig-3-4"></a>

![Image build, sign and verify chain from source to cluster admission](../../assets/diagrams/rendered/ch03-signing.png)

*Figure 3.4: Image build, sign and verify chain from source to cluster admission*



<a id="sec_3_4_1"></a>

### 3.4.1 Image Pipelines

**Definition.** An image pipeline is the automated process that builds, tests, scans and publishes images.

**Purpose.** It makes every image reproducible from source.

**What it includes.** Build files in repositories. Builds on clean, ephemeral runners. Tests that start the image and check key behaviour. Scans for vulnerabilities and secrets. Publication to the internal registry with tags and digests.

**Why it is needed.** Images built on engineers’ laptops cannot be reproduced or trusted. Only pipeline-built images should reach production.

<a id="sec_3_4_2"></a>

### 3.4.2 The Open Container Image Format

**Definition.** The <span data-source="oci-image-spec">OCI Image Format</span> is the open specification for container images and their layers, manifests and metadata.

**Purpose.** It lets images move between build tools, registries and runtimes.

**What it includes.** Layers and manifests. Image indexes for several architectures. Digests that identify content. Annotations for metadata. Attached artifacts such as signatures and bills of materials.

**Why it is needed.** Tags can move; digests cannot. Deployments that refer to digests run exactly what was tested.

<a id="sec_3_4_3"></a>

### 3.4.3 Signatures

**Definition.** An image signature is a cryptographic statement that a known identity published a specific image digest.

**Purpose.** It lets clusters refuse images that the enterprise did not build.

**What it includes.** Keyless signing with workload identities or keys in a vault. Signatures stored beside images in the registry. Verification at admission. Transparency logs for public signatures. Tools from projects such as <span data-source="sigstore">Sigstore</span>.

**Why it is needed.** A signature proves who published an image, not that it is safe. Combine it with scans and provenance.

<a id="sec_3_4_4"></a>

### 3.4.4 Provenance and Bills of Materials

**Definition.** Provenance is the signed record of how, where and from what source an image was built; a software bill of materials lists its components.

**Purpose.** They show what an image contains and whether its build can be trusted.

**What it includes.** Build provenance following <span data-source="slsa-spec">SLSA</span>. Bills of materials in standard formats. Attachment to the image in the registry. Queries for affected images when a vulnerability appears. The *Secure Software Delivery Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch13-build-integrity-and-provenance.md#sec-build-integrity-provenance) (Build Integrity and Provenance), covers both in depth.

**Why it is needed.** When a critical library flaw appears, the first question is where it runs. Bills of materials answer in minutes instead of days.

<a id="sec_3_4_5"></a>

### 3.4.5 Registries and Mirrors

**Definition.** An internal registry stores the enterprise’s images and mirrors approved external ones.

**Purpose.** It controls what can be pulled and keeps builds working when public registries fail.

**What it includes.** Repositories per team or purpose. Mirrors of approved upstream images. Retention rules for old images. Replication across regions. Pull limits and authentication.

**Why it is needed.** Builds that pull directly from public registries break when those registries limit or remove images. Mirrors keep the estate independent.

**Example.** From year 2, the retailer’s clusters admitted only images signed by the enterprise pipelines. Bills of materials let the security team list affected images within an hour when a critical library flaw appeared.

<a id="tbl-3-3"></a>



Table 3.3: Market examples of image build, scanning and registry tools (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Image build tools | <span data-product="buildkit">BuildKit</span>, <span data-product="buildah">Buildah</span>, <span data-product="packer">Packer</span> | Targets (containers, machine images), rootless builds |
| Image scanners and SBOM tools | <span data-product="grype">Grype</span>, <span data-product="syft">Syft</span>, <span data-product="trivy">Trivy</span> | Data sources, formats and coverage |
| Container registries | <span data-product="amazon-ecr">Amazon ECR</span>, <span data-product="azure-container-registry">Azure Container Registry</span>, <span data-product="google-artifact-registry">Google Artifact Registry</span>, <span data-product="harbor">Harbor</span> | Replication, signatures and scanning |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Signatures nobody checks. A team signs every image but no cluster verifies signatures. An unsigned image runs in production without anyone noticing. Enforce verification at admission, starting in audit mode.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how clusters treat unsigned images.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Allow and report | First months of signing | No disruption; no protection |
> | Block in production, report elsewhere | Most estates | Protects production; development stays flexible |
> | Block everywhere | Mature estates | Strongest control; every image needs the pipeline |

<a id="sec-patching-by-rebuilding"></a>

## 3.5 Patching by Rebuilding

With owned images and pipelines, patching becomes a rebuild. This section describes the schedule and the risks. <a href="#fig-3-5">Figure 3.5</a> rebuilds base images first, then derived images, then redeploys within a set time.



<a id="fig-3-5"></a>

![Patching by rebuilding: base images first, then derived images, then redeployment within a set time](../../assets/diagrams/rendered/ch03-rebuild.png)

*Figure 3.5: Patching by rebuilding: base images first, then derived images, then redeployment within a set time*



<a id="sec_3_5_1"></a>

### 3.5.1 Rebuild Schedules

**Definition.** A rebuild schedule sets how often base and derived images are rebuilt from current packages.

**Purpose.** It bounds how old the software in production can be.

**What it includes.** Weekly rebuilds of base images. Rebuilds of derived images when their base changes. Emergency rebuilds for critical flaws. Notices to image users. Version tags with dates.

**Why it is needed.** Rebuilding only when a scanner shouts leaves images months behind. A schedule keeps them current by default.

<a id="sec_3_5_2"></a>

### 3.5.2 Redeployment Windows

**Definition.** A redeployment window is the maximum time a workload may keep running an image after a newer base is available.

**Purpose.** It turns rebuilt images into patched production.

**What it includes.** A window such as 14 days for cloud workloads. Automated pull requests that update image digests. Staged rollout through environments. Reports of workloads past the window. Exceptions with end dates.

**Why it is needed.** A rebuilt image in the registry patches nothing. Only redeployment does, so the window is the real measure.

<a id="sec_3_5_3"></a>

### 3.5.3 Image Age as a Measure

**Definition.** Image age is the time since the base of a running image was built.

**Purpose.** It shows patch status more simply than lists of vulnerabilities.

**What it includes.** Age per workload and per team. Targets per environment. Trends over months. Links to the owning team. Alerts past the window.

**Why it is needed.** Thousands of vulnerability findings are hard to act on. One number per team, such as the oldest image age, is easy to act on.

<a id="sec_3_5_4"></a>

### 3.5.4 Testing Rebuilt Images

**Definition.** Testing rebuilt images checks that a new base does not break the images built on it.

**Purpose.** It makes weekly rebuilds safe.

**What it includes.** Start-up tests for every derived image. Smoke tests of key functions. Comparison of package lists between versions. Canary deployment of the first workloads. Fast rollback to the previous digest.

**Why it is needed.** Rebuilds without tests eventually ship a breaking change. Tests catch most of them before production.

<a id="sec_3_5_5"></a>

### 3.5.5 Servers That Cannot Be Rebuilt

**Definition.** Servers that cannot be rebuilt are long-lived systems patched in place because their software or licences prevent replacement.

**Purpose.** They need their own patch process until they retire or change.

**What it includes.** Monthly patch windows. Configuration management for packages. Snapshots before patching. A list of such servers with owners and reasons. Plans to move them to images.

**Why it is needed.** Exceptions tend to grow. Review the list each quarter and retire or rebuild what can be.

**Example.** In year 2, cloud workloads at the retailer had to redeploy within 14 days of a new base image. The image maintenance work needed about two engineers.

> [!WARNING]
>
> ### Common Pitfall
>
> Rebuilt but not redeployed. The pipeline rebuilds images weekly, but services deploy only when their code changes. Some run images a year old. Measure running image age and open automatic update requests.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how quickly workloads must take new base images.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Within a month | Low-risk internal services | Light load on teams; slower patching |
> | Within 14 days | Most production workloads | Balanced; needs automated update requests |
> | Within 72 hours for critical flaws | Internet-facing and payment services | Fast patching; needs strong tests and rollout |

*Developed as a case:* [Ten images instead of fifty-eight, SSH keys replaced by sessions, and servers that booted without a name](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/images-and-access/index.html).

<a id="sec-weekly-rebuilds"></a>

## 3.6 Worked Example — Rebuilding the Container Base Images Weekly

**Context and constraints.** At the end of year 0 the retailer’s registries held images built on 41 different container base images. About a third came from public registries without owners. Scans reported more than 18,000 findings across running images. Server base images numbered 17. Two engineers in the observability and tooling team could spend time on images. The *Enterprise Cloud Strategy Handbook*, <a href="ch20-ai-assisted-infrastructure-engineering.md#sec-ai-assisted-infrastructure">Chapter 20</a> (Infrastructure Standards and Lifecycle), sets the policy: four server images and six container bases, rebuilt weekly. This example covers the engineering.

**Approach.** The team defined six owned container base images and four server images. A hardened catalogue supplied the minimal operating system layer, mirrored into the internal registry. The pipeline rebuilt bases weekly and opened automated update requests in every repository that used them.

<a id="tbl-3-4"></a>



Table 3.4: The retailer’s container base images

| Base image | Used by | Variant |
|:---|:---|:---|
| Minimal operating system | Static binaries and Go services | Distroless |
| Java runtime | Order and integration services | Distroless and debug |
| Python runtime | Data and AI jobs | Slim |
| Node.js runtime | Web front ends | Distroless |
| .NET runtime | Store back-office services | Slim |
| GPU framework | AI serving and batch | Framework image |



**Decisions.** Clusters admitted only signed images from the internal registry, at first in audit mode for two months. Running image age became a team measure, with 14 days as the limit in production. Server images were rebuilt weekly too, in the same pipeline from year 2 (<a href="ch07-configuration-management-and-image-pipelines.md#sec-config-images">Chapter 7</a>). Data centre servers were patched in place until exit. <a href="#fig-3-6">Figure 3.6</a> shows the weekly rebuild of six bases and the failure found in month 9.



<a id="fig-3-6"></a>

![The retailer’s weekly rebuild: six bases, automated update requests and admission of signed images only. Dashed: the failure path found in month 9](../../assets/diagrams/rendered/ch03-weekly.png)

*Figure 3.6: The retailer’s weekly rebuild: six bases, automated update requests and admission of signed images only. Dashed: the failure path found in month 9*



**Failure scenario.** In month 9 a weekly rebuild removed the shell from the Python slim image’s runtime stage. A reporting job started through a shell script and had no start-up test. Its update request merged automatically, and the nightly sales report to store managers failed for one night.

**Outcome.** Start-up tests became mandatory for automatic merges. Entry scripts were replaced with direct commands. By the end of year 2, the estate used six container base images and four server images. Findings in running images fell by about 85 %, and the median running image age in production was six days.

> [!NOTE]
>
> ### Review Checklist — Base Images for Servers and Containers
>
> - □ A short list of owned base images covers containers and servers.
> - □ Base images are minimal, and production images contain no build tools.
> - □ Kubernetes nodes and edge devices use image-based or container-optimized hosts where possible.
> - □ GPU driver and runtime versions are pinned and tested together.
> - □ Models load from a registry or storage, not from images.
> - □ Images are built by pipelines, signed and published with provenance and bills of materials.
> - □ Clusters verify signatures at admission, at least in production.
> - □ Base images are rebuilt on a schedule, and running image age is measured against a window.

*Developed as a case:* [Ten images instead of fifty-eight, SSH keys replaced by sessions, and servers that booted without a name](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/images-and-access/index.html).

<a id="sec_3_7"></a>

## 3.7 Chapter Review

<a id="sec_3_7_1"></a>

### 3.7.1 Key Takeaways

- Base images carry most of the estate’s software, so a few owned bases make patching manageable.
- Minimal and distroless images reduce findings and the tools available to attackers.
- Image-based hosts make nodes and edge devices identical and easy to roll back.
- AI images keep drivers, frameworks and models in separate, versioned layers.
- Signatures, provenance and bills of materials prove where an image came from and what it holds.
- Patching is rebuilding plus redeployment, measured by running image age.

<a id="sec_3_7_2"></a>

### 3.7.2 Review Questions

1.  How many base images run in your production estate, and who owns each?
2.  How old is the oldest image running in production today?
3.  Which of your clusters would run an image built on a laptop?
4.  Where are your model files stored, and how are they updated?
5.  How long would it take to list every image with a given vulnerable library?

<a id="sec_3_8"></a>

## 3.8 Further Reading

- *Secure Software Delivery Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch18-container-and-kubernetes-delivery-security.md#sec-container-kubernetes-security) (Container and Kubernetes Delivery Security): securing images and their delivery.
- *Security Architecture Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security) (Platform and Workload Security): host and workload hardening.
- <span data-source="oci-image-spec">OCI Image Format</span>: the open specification for container images.
- <span data-source="slsa-spec">SLSA</span>: levels for build integrity and provenance.
- <span data-source="nist-sp-800-190">NIST SP 800-190</span>: guidance on application container security.

---

← [2. Linux and Cloud Administration](ch02-linux-and-cloud-administration.md) · [Contents](../../README.md) · [4. Virtualization in Practice](ch04-virtualization-in-practice.md) →
