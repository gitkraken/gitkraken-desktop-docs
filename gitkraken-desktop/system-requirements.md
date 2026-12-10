---
title: System Requirements for GitKraken Self-Hosted
description: "GitKraken Self-Hosted needs a Linux server with Docker CE support, at least 2 CPU cores, 4 GB of RAM, and 5 GB of disk space."
post_date: "2022-04-22 21:13:28"
post_excerpt: "GitKraken Self-Hosted needs a Linux server with Docker CE support, at least 2 CPU cores, 4 GB of RAM, and 5 GB of disk space."
product: GitKraken Self-Hosted
feature: System Requirements
content_type: reference
audience: enterprise-admin
plan_required: Enterprise
role_required: [Server Administrator]
os_support: [server-linux]
git_hosts: [n/a]
integrations: []
hosted_variant: self-hosted
status: GA
last_verified: 2026-03
llms_include: true
tags: [system-requirements, self-hosted, docker, ports, storage]
taxonomy:
    category: gitkraken-desktop
custom_fields:
    rank_math_description: "GitKraken Self-Hosted needs a Linux server with Docker CE support, at least 2 CPU cores, 4 GB of RAM, and 5 GB of disk space."
---
<kbd>Last updated: March 2026</kbd>

GitKraken Self-Hosted runs on a Linux server with Docker CE support and needs at least 2 CPU cores, 4 GB of RAM, and 5 GB of disk space. Check these minimums and the supported CentOS, Ubuntu, and Red Hat Enterprise Linux versions before you install or upgrade.

**Requirements summary**
- Deployment target: GitKraken Self-Hosted server
- Minimum CPU: 2 cores
- Minimum RAM: 4 GB
- Minimum disk space: 5 GB
- Host requirement: Linux server with Docker CE support
- Supported Linux families: CentOS, Ubuntu, and Red Hat Enterprise Linux
- Legacy note: Some Ubuntu versions listed are legacy Docker-era requirements and are no longer officially supported upstream

---

## Minimum server requirements

| Resource | Minimum |
|----------|---------|
| CPU | 2 cores |
| RAM | 4 GB |
| Disk Space | 5 GB |

- Linux server with support for Docker CE
- Compatible with CentOS, Ubuntu, or Red Hat Enterprise Linux 7 (RHEL7)

---

## Supported Linux distributions

### CentOS
To install Docker CE on CentOS, you need:
- 64-bit version of CentOS 7
- [Docker CE for CentOS requirements](https://docs.docker.com/engine/installation/linux/docker-ce/centos/)

### Ubuntu
To install Docker CE on Ubuntu, use a 64-bit version of one of the following:
- Ubuntu Zesty 17.04
- Ubuntu Xenial 16.04 (LTS)
- Ubuntu Trusty 14.04 (LTS)
- [Docker CE for Ubuntu requirements](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/)

> Note: These distributions are no longer officially supported by Docker or the Ubuntu team. Proceed with caution and only for legacy deployments.

### Red Hat Enterprise Linux
- RHEL 7 or later is supported with Docker CE

---

## How to get started

Interested in deploying GitKraken Self-Hosted?

Learn more or start a free trial on the [GitKraken On-Premise pricing page](https://www.gitkraken.com/git-client/on-premise-pricing).
