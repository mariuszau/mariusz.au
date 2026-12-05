---
title: "My home Kubernetes cluster, kept in Git"
description: A tour of my home cluster — k3s, Flux, monitoring, logging and security — and how changes, many written by bots and AI agents, reach it through Git.
tags: [kubernetes, gitops, flux, home-lab]
---

Almost everything that runs in my house — Home Assistant, a photo library, monitoring and a
handful of my own projects — runs on a small Kubernetes cluster. Nearly all of it is defined in
one GitHub repository, and a tool called Flux keeps the cluster in line with that repository. I
don't deploy things by hand; I change a file and merge it.

This post is the overview: which parts I use, how they fit together, and what went wrong along
the way. It is for people who know Docker and have used Kubernetes a little. Each part gets its
own, more detailed post later.

## Why bother

I started where most people start: a few containers on one machine, set up by hand. It worked
until I wanted to change something six months later and couldn't remember how I had set it up,
or which of three config files was the one that mattered.

At work I use Kubernetes and GitOps — the desired state lives in Git, and a tool applies it — so
in 2023 I moved the house onto the same model. Part of the reason is self-interest: a home
cluster is a good place to practise on things I'm not allowed to break at work. The first commit
in the repository installs Flux, and it has grown to over 4,000 commits since.

Keeping everything as code gives me three things.

**Rolling back config is easy.** When an update or a change breaks something, I revert the
commit and Flux puts the previous version back. No trying to remember what the setting used to
be. Data is another matter: a revert does not undo a database migration or bring back a deleted
volume. That is what backups are for.

**Deployment and changes are automated.** I rarely run commands against the cluster. I merge a
change and it is deployed; new versions arrive as commits and pull requests from bots, and most
of them go in without me doing anything.

**AI can do a lot of the work.** When the whole house is code, AI coding agents can maintain it:
add an app, update a config, fix a broken deployment. They work in pull requests like I do, so I
can see exactly what they changed — and roll it back if it's wrong.

## The big picture

![Diagram: Renovate and I open pull requests against one GitHub repository, where GitHub Actions checks them; the Flux image bot commits new image tags directly to main. Flux in the cluster pulls main and applies it. The cluster's parts are grouped as apps, observability, security and infrastructure. Alerts go to Slack.](/assets/img/kubernetes-at-home-in-git/overview.svg)

Changes come from three places: me, [Renovate](https://docs.renovatebot.com) (a bot that looks
for new versions of software) and Flux's image automation (which notices new container image
tags). They all end up on the `main` branch of the same repository. Inside the cluster, Flux
watches `main` and applies whatever is there.

## The hardware and Kubernetes

The cluster is two machines:

- an x86 machine with 8 cores, which runs almost everything;
- a small ARM board with an NVIDIA GPU, which runs the workloads that need the GPU.

They live on a shelf in a small rack I 3D-printed, together with the rest of the gear. An
unmanaged PoE (Power over Ethernet) switch connects it all.

![A small 3D-printed rack with black frames on a blue base, sitting on a wooden shelf. It holds a mini PC at the bottom and several smaller devices above it, with power and network cables running down the side.](/assets/img/kubernetes-at-home-in-git/rack.jpg){: style="width: 420px; max-width: 100%; display: block; margin: 0 auto;"}

Both run [k3s](https://k3s.io), a lightweight, certified Kubernetes distribution. It packs the
whole control plane into one process and uses SQLite instead of etcd by default, which suits
small machines.

It is not highly available. Nearly everything runs on one node, so if that machine dies, the
house apps go down with it. For now I accept that. I plan to add another node for capacity once
memory, CPUs and disks get cheaper again. Real high availability would take more than that:
several control-plane nodes on a datastore other than SQLite, and replicated storage.

Storage is [Longhorn](https://longhorn.io), which turns the local disks into Kubernetes volumes
and can snapshot them and back them up elsewhere. Most databases run through operators —
programs that run inside the cluster and manage something on your behalf.
[CloudNativePG](https://cloudnative-pg.io) runs PostgreSQL, so a database is a short YAML file
in the repo. An ingress controller (the front door for web traffic) and
[cert-manager](https://cert-manager.io) with Let's Encrypt give the web apps TLS certificates.

### The machines themselves: Ansible

Flux manages everything *inside* Kubernetes, but not the machines underneath it: operating
system packages, system services, kernel settings, the NVIDIA container runtime, and the k3s
install. For a long time those were set up by hand, which was exactly the kind of state I wanted
to get rid of.

Now the hosts are in Git too, in a second repository with
[Ansible](https://docs.ansible.com) playbooks. It works the same way as the cluster: every change
is a pull request, with a dry run that shows what would change on the hosts before anything is
applied. If someone (me) changed a host by hand, the dry run shows that as a diff too.

I tried running [Proxmox](https://www.proxmox.com) underneath, as many home labs do, but it
didn't work well with my mini PC. Looking back, I don't miss it.
Almost everything runs in k3s, and Ansible keeps the nodes themselves in order, so a virtualisation
layer would be one more thing to maintain without giving me much in return.

## GitHub and Flux: everything as code

[Flux](https://fluxcd.io) is the heart of the setup. It runs inside the cluster, pulls the
repository and applies what it finds. Each time it does this — a *reconciliation* — it re-applies
the YAML from Git, so a field I changed by hand goes back to what Git says.

The repository has three folders that Flux reads:

```text
clusters/        how Flux itself is installed, and what it should watch
infrastructure/  storage, ingress, certificates, operators, monitoring, security
apps/            the things I actually use
```

Deleting an app's folder and merging removes the app from the cluster. Flux calls this pruning;
I turn it on for apps and deliberately off for infrastructure: a mistake there could delete storage
or the ingress controller, so I would rather clean up by hand.

Most third-party software comes from its Helm chart through a Flux `HelmRelease`, so the repo
holds a short list of values I changed, not thousands of lines of copied manifests. One catch:
Flux does not undo hand edits to resources installed from a chart unless you turn on its drift
detection. "Flux puts it back" is only true for plain YAML.

### Changes go through pull requests

These days each of my changes is a branch and a pull request, and GitHub Actions checks it. The
most useful check renders the manifests the way Flux would (`flux build kustomization --dry-run`)
and validates them with [kubeconform](https://github.com/yannh/kubeconform). It catches broken
YAML, kustomize errors and wrong fields on core Kubernetes objects. It does not render Helm
charts, so a typo in a chart's values still gets through.

Review matters more than the checks. Every pull request that I or an agent open is reviewed by a
second AI model — a different one from the model that wrote the change — and it leaves comments
on the lines it disagrees with. It regularly catches things the checks can't: a setting that does
nothing, a change that would delete data, a fix for the wrong problem. A change only goes in once
those comments are answered.

It took me a while to get here: for the first three years I committed straight to `main`. The
exception by design is Flux's image bot, which still does.

My own projects build on self-hosted GitHub Actions runners, managed by
[Actions Runner Controller](https://github.com/actions/actions-runner-controller). Runners like
this belong only to private repositories: on a public repo, anyone can open a pull request that
runs code on your home network.

### Updates come in by themselves

Keeping dozens of components up to date by hand is the job that quietly stops happening. So bots
do most of it:

- **Flux image automation** watches container registries. When a new tag matches a version range
  I set for that image — usually "newer patch releases only" — Flux edits the YAML and commits it
  to `main` itself. That bot has written about 40% of the repo's commits. A new minor version
  arrives as a pull request from Renovate instead.

- **Renovate** runs on a schedule. It opens pull requests for pinned Helm charts, for image
  version ranges and for Kubernetes itself. Routine updates are merged automatically once the
  checks pass and an automated risk check agrees. Major updates and anything I marked critical —
  storage, Kubernetes — always wait for me. This pipeline deserves its own post.

- **Some charts float** inside a version range in their `HelmRelease`, and Flux upgrades them
  within that range on its own. I use this for well-behaved charts where following upstream is
  lower risk than falling behind. The price is that Git no longer says exactly which version is
  running.

- **Kubernetes itself** is upgraded by Rancher's
  [system-upgrade-controller](https://github.com/rancher/system-upgrade-controller). When I merge
  a Renovate pull request with a new k3s version, the nodes upgrade themselves one at a time.
  The API and DNS blip briefly; the apps keep running.

Flux applies `main` soon after a merge, so merged means deployed. Unattended updates are a
trade-off: they keep the cluster current, but not every change is read by a human first, and an
upstream release that goes bad arrives the same way. I accept that for patch releases, and for
minor releases that the risk check rates as low-risk. Major versions and anything critical stay
manual.

## Monitoring

Monitoring is the [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
Helm chart, which bundles the usual set:

- **Prometheus** collects metrics from the nodes, Kubernetes and the apps.
- **Grafana** shows them on dashboards — cluster health, disk space, and a few for Home
  Assistant. (GPU metrics come in separately, via Telegraf and InfluxDB.)
- **Alertmanager** sends alerts to Slack: a disk filling up, a pod restarting in a loop.

The Grafana dashboards and alert rules live in the repo as well, so they are versioned and
reviewed like everything else. Flux also posts to Slack when a reconciliation fails, so I hear
about a chart that will not install without opening a terminal.

## Logging

Logs go to [Loki](https://grafana.com/oss/loki/), Grafana's log store. Grafana
[Alloy](https://grafana.com/docs/alloy/) runs on every node, collects every container's logs and
ships them to Loki. In Grafana I can put a metric and the logs from the same minute side by side,
which is usually how I find out why something broke.

Loki runs in its simplest single-binary mode. For the log volume of a house that is plenty, and
it is one less thing to look after.

## Security

A home cluster is a small target, but it holds things I care about: photos, home automation and
some credentials. The layers, roughly from "stop it happening" to "tell me when it happens":

- **Secrets go into Git only encrypted.** [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets)
  encrypts a secret with a key that only the cluster holds. The encrypted file is safe to commit;
  plain secret files are git-ignored. The key needs its own backup, or a rebuilt cluster cannot
  read any of the secrets — and the controller adds new keys over time, so the backup has to be
  refreshed.
- **Network policies.** The namespaces that hold data refuse incoming connections from other
  namespaces, apart from a short allow-list, so a compromised pod elsewhere cannot reach the
  databases.
- **Pod Security Standards.** Kubernetes can refuse pods that ask for dangerous privileges, such
  as privileged mode or access to the host. I enforce this on most app namespaces.
- **[Trivy Operator](https://aquasecurity.github.io/trivy-operator/)** scans the images of running
  workloads for known high and critical vulnerabilities (CVEs) and the manifests for common
  misconfigurations.
- **[Falco](https://falco.org)** watches system calls at runtime and alerts on suspicious
  behaviour, such as a shell started inside a container.
- **TLS** on every web app behind the ingress, via cert-manager and Let's Encrypt.

Trivy looks at what *could* go wrong (known holes in images); Falco looks at what *is* going wrong
right now.

One thing that doesn't show up in that list: with GitOps, write access to the repository is admin
access to the cluster. Whoever can merge to `main` can run anything in it, so protecting the
GitHub account, and every token that can write to the repository, matters as much as anything
inside the cluster.

## Who does the maintenance: AI with guardrails

This is the part that matters most to me. When I put everything into Git in 2023, I did it for
rollbacks and automation. It paid off in a way I didn't see coming: when AI coding agents
arrived, the whole house was already in a form they could work with.

The cluster keeps growing, and I used to spend a lot of my time on debugging and upgrades. More
services would have meant more of that.

Because everything is code, AI agents can now do most of that maintenance. An agent can read the
repo, understand how an app is set up, and change it the same way I would: in a pull request.
That only works with good guardrails on what the agents can change:

- every change an agent makes is a pull request, checked by GitHub Actions and reviewed by a
  second AI model;
- updates are sorted by risk: lower-risk ones merge automatically, higher-risk ones wait for me;
- storage, Kubernetes upgrades and the rules for the agents themselves always need me.

With those in place, almost everything in the cluster stays close to the latest version without
me doing the work, and I spend my time on the changes that actually need a human.

The last guardrail is the safety net. AI makes mistakes, so sooner or later something will go
badly wrong. Longhorn takes regular snapshots of the volumes that hold data I care about and
backs them up off the cluster, so when that happens, I can restore the data.

## What went wrong and what I learned

**Pruning deletes data too.** Flux deleting what you delete from Git is great until the thing
deleted holds data. During a namespace move I lost a set of labelled photos for a side project:
the volume's reclaim policy was `Delete`, the Kubernetes default for dynamically created volumes,
and it had no backup. Now the default storage class keeps volumes (`Retain`), and before any change
that could remove a data volume, I check its policy and backup first and put that change in its
own pull request.

**CI can starve the house.** I gave the self-hosted runners room for five builds at a time with
no CPU limit. Four builds at once held the main node at 99% CPU for over half an hour, and
another app failed its health checks. Fewer runners with CPU limits fixed it. On a cluster this
small, every workload competes with every other one.

## Where it is now

Today the repo describes roughly 20 infrastructure components and 20 apps. Together they run
about 190 containers in about 150 pods, on two machines. Most weeks I merge a few Renovate pull
requests, Flux bumps a few images, and I add or change an app when I feel like it. When something
breaks, Slack usually tells me, Grafana shows me why, and the fix is a pull request like any
other change.

---

*How this post was written: like the cluster, it was drafted with AI. The facts come from my
own setup — the repositories, configuration and monitoring — and I decided what goes in, what
stays out and how it reads. I review and verify every post before it is published.*
