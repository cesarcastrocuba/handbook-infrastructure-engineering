# Infrastructure Engineering Handbook

A vendor-neutral guide to building and running cloud, infrastructure and networks in code: Linux and cloud administration, base images, virtualization, infrastructure as code, configuration and image pipelines, testing and GitOps, Kubernetes internals, storage, backup and operations, TCP/IP, Linux and container networking, networks as code, DNS, proxies, VPNs and certificates, monitoring and troubleshooting, diagnosis, AI-assisted engineering, self-hosted models and agents, identity and hardening, and evolving infrastructure code.

## Overview

- Contributor rules: [`AGENTS.md`](AGENTS.md).
- Licensing and attribution: [`NOTICE.md`](NOTICE.md).
- Canonical manuscript sources live under `manuscript/`.

## Development and checks

Install the pinned toolkit in a local virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install -r requirements.txt
make check
```

`make check` validates the book descriptor, reading order, and cross-references.
`make full` additionally renders and verifies all editions locally.
