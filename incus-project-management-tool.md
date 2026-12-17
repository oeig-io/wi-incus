---
name: incus-project-management-tool
description: Instructions for creating and configuring incus projects with dedicated networks and profiles
compatibility: opencode
metadata:
  type: tool
  original_file: incus-project-management-tool.md
  category: configuration
  scope: incus
---

# Incus Project Management

The purpose of this tool is to create and configure incus projects with dedicated networks and default profiles.

This is important because projects provide resource isolation between teams or workloads while sharing the same incus host.

## Create a Project

A project requires three resources: the network, the project itself, and a default profile with root disk and NIC.

### Naming Convention

| Resource | Pattern | Example |
|----------|---------|---------|
| Project | `<name>` | `acme` |
| Network | `<name>-net` | `acme-net` |

### Step 1: Create the Network

```bash
incus network create acme-net
```

This creates a managed bridge in the `default` project with auto-assigned IPv4/IPv6 subnets and NAT enabled.

### Step 2: Create the Project

```bash
incus project create acme \
  --config features.images=true \
  --config features.profiles=true \
  --config features.storage.volumes=true \
  --config features.storage.buckets=true
```

> 📝 **Note** - `features.networks` is intentionally left at the default (`false`). The network lives in the `default` project so the admin manages all networks in one place.

### Step 3: Configure the Default Profile

New projects with `features.profiles=true` get an empty default profile. Containers need a root disk and NIC to launch:

```bash
incus profile device add default root disk path=/ pool=default --project acme
incus profile device add default eth0 nic network=acme-net --project acme
```

Set the IPv6 temporary-address sysctls on that profile, so the project's containers get stable IPv6 addresses:

```bash
incus profile set default \
  linux.sysctl.net.ipv6.conf.all.use_tempaddr=0 \
  linux.sysctl.net.ipv6.conf.default.use_tempaddr=0 \
  --project acme
```

> 📝 **Note** - Profiles are project-scoped: the host's `default` profile does not reach a project's instances. A payload must disable temporary addresses itself.
>
> 🔗 **Reference** - incus-environment-management-task — the stable-IPv6 standard and the payload half.

### Verify

```bash
incus project list
incus network list
incus profile show default --project acme
```

Creating a project is an infrastructure change: record it in the host's `/opt/changelog.md` — see incus-environment-management-task for the format.

## List Projects

```bash
incus project list
```

## Switch Projects

```bash
incus project switch acme
```

## Restrict a Project

The purpose of a project restriction is to stop anyone working in the project from reaching the host — privileged containers, host-path disks, proxy devices, low-level options.

Restrict a project when you give someone other than an admin access to it. Do not restrict it at creation: restrictions bind the admin as well, and they block the proxy device that `launch.sh` adds to payloads with an inbound port. A project only admins reach gains nothing, because an admin can lift the restriction.

The steps, and the order they go in, are in incus-remote-management-tool => "Project-Scoped User Access". To cap resources without restricting: `incus project set acme limits.instances=10`.

## Delete a Project

A project must be empty (no instances, images, profiles beyond default, or volumes) before deletion:

```bash
incus project delete acme
```

> ⚠️ **Warning** - Deleting a project does not remove the companion network. Remove it separately with `incus network delete acme-net` if no longer needed.

Tags: #role-system-admin
