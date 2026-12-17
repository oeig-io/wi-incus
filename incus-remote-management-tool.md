---
name: incus-remote-management-tool
description: Connect an incus client to a remote server, and give a person or a script access to one project without admin over the host — use when someone needs to deploy to, exec into, or manage containers in a single project from their own machine. Covers the restricted certificate and the project restriction that must accompany it.
compatibility: opencode
metadata:
  type: tool
  original_file: incus-remote-management-tool.md
  category: configuration
  scope: incus
---

# Incus Remote Management

## Install Incus Server and Client

https://github.com/zabbly/incus

- for desktop: best to use Stable
- for server: best to use LTS

## Add a New Remote Server

On the client - get/generate a certificate. Note this is a public key. It is OK to pass in plain text. Keep it under your private `$TMPDIR`, never directly in `/tmp/` on a shared host. The certificate is per-user: it is generated in the current user's `~/.config/incus/` and authenticates only that user, so each user of a shared machine needs their own certificate added to the server.

> ⚠️ **Warning** - Do not share one credential across users via a global remote config (`/etc/incus/config.yml` with `clientcerts/`) - it authenticates every user of the machine and must not be used in a shared environment.

```
incus remote get-client-certificate | tee $TMPDIR/cert.txt
```

On the server - add the client certificate

```
incus config trust add-certificate /path/to/cert.txt
```

On the client - give the remote a meaningful name

```
incus remote add <remote-name> https://<server-ip>:<port:8443>
```

## Connect and Manage Remote Clusters

Connect to a remote server:

```
incus remote switch some-remote
```
Confirm looking at remote to ensure you see different instances:

```
incus list
```

While in the remote cluster, you might belong to more than one project. To list projects:

```
incus project list
```

The table will indicate the current project. To switch projects:

```
incus project switch some-other-project
```

Switch back to your local cluster/server:

```
incus remote switch local
```

## Project-Scoped User Access

The purpose of this section is to give a user access to one project without making them an admin of the host.

This is important because confinement takes two settings, and either one alone fails open. A **restricted certificate** decides *which* projects a user reaches. The **project's own restriction** decides *what* they can do inside it. A user with a restricted certificate in an unrestricted project can attach a host path or mark a container privileged — root on the host, and every other project with it.

So every grant is both halves, in this order:

1. [ ] [Restrict the Project](#restrict-the-project) — before the certificate exists
1. [ ] [Add Restricted Certificate](#add-restricted-certificate)
1. [ ] [Verify Restricted Access](#verify-restricted-access) — as the user, not as the admin

> ⚠️ **Warning** - Never put `default` in a restricted certificate's `projects`. The `default` project cannot be restricted, and it holds the managed networks every other project uses.

### Restrict the Project

Turn the restriction on, pin the project to its own network, and cap its instance count:

```
incus project set acme restricted=true restricted.networks.access=acme-net limits.instances=2
```

The command checks the project's existing instances and profiles and refuses, naming the key, if any of them would break. Loosen only the key it names. NixOS containers need nesting, so a NixOS payload project also sets:

```
incus project set acme restricted.containers.nesting=allow
```

Restrictions bind the admin too, which is why they are not a project-creation default — see incus-project-management-tool => "Restrict a Project".

### Get the User's Certificate

The user runs this on their client machine and shares the output with the admin:

```
incus remote get-client-certificate | tee $TMPDIR/cert.txt
```

### Add Restricted Certificate

The admin adds the certificate to the server, confined to one or more projects. Name it `<client-host>.<user>` so the trust list says whose it is:

```
incus config trust add-certificate $TMPDIR/cert.txt --projects acme --restricted --name client-host.user
```

To grant access to multiple projects, use a comma-separated list — and restrict each one first:

```
incus config trust add-certificate $TMPDIR/cert.txt --projects acme,example --restricted --name client-host.user
```

> **📝 Note** - You can also use token-based authentication (`incus config trust add --projects acme --restricted`) where the user redeems a one-time token instead of sharing their certificate file. The user redeems it with `incus remote add <remote-name> <token>`; tokens expire after `core.remote_token_expiry` or first use.

### Verify Restricted Access

List trusted certificates and confirm the restriction:

```
incus config trust list
```

To inspect or modify restrictions on an existing certificate:

```
incus config trust edit <fingerprint>
```

Ensure `restricted` is `true` and the `projects` list contains only the intended projects. To grant access to additional projects later, restrict each new project first, then add it to the `projects` list — no client-side changes are needed.

Then prove it from the user's side once they have connected (see [User Connects to the Remote](#user-connects-to-the-remote)). Each probe below must be refused; the instance probe is `--empty`, so it never starts even if a guard is missing:

```
incus project set <remote>:acme restricted=false                                # Certificate is restricted
incus create <remote>:probe --empty --project acme -c security.privileged=true  # Failed checking if instance creation allowed
incus exec --project <other-project> <remote>:<instance> -- true                # User does not have permission for project
```

> 📝 **Note** - Listing another project returns an empty table rather than an error. Judge confinement by `exec` and by the probes above, not by `incus list`.

To revoke a client's access entirely, remove its certificate from the server (find the fingerprint with `incus config trust list`):

```
incus config trust remove <fingerprint>
```

### User Connects to the Remote

The user adds the remote in the usual way:

```
incus remote add <remote-name> https://<server-ip>:8443
```

The user will only see resources in their assigned project(s). If the user has access to multiple projects, they switch between them:

```
incus project switch acme
incus list

incus project switch example
incus list
```

Or target a project directly without switching:

```
incus list --project acme
```
