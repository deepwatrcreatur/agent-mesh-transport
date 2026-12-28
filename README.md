# Agent Mesh Transport

**Serverless Layer-7 Transport, 3-Plane Sync, and Field Autopsies for Multi-Host AI Coding Agents**

> **Read the site:** [https://deepwatrcreatur.github.io/agent-mesh-transport/](https://deepwatrcreatur.github.io/agent-mesh-transport/)

Coding agents now run across laptops, desktops and servers. This monograph describes how to reach them by cryptographic identity instead of VPN address, sync only what is needed, read a sleeping laptop's work from an always-on machine, and keep untrusted agents off the network.

**Status: architecture specification and field research.** The homelab autopsy (corrected after review) and the `pingdotgg/t3code` source audit (at `bb6439df`) are done. The mesh itself is a proposal: nothing here is shipped or benchmarked, and its security design has open questions.

This is the transport, sync and field-autopsy companion to [The Workspace-Native Forge](https://deepwatrcreatur.github.io/next-gen-code-forge/).

## Site Map & Reading Guide

1. **[Overview](https://deepwatrcreatur.github.io/agent-mesh-transport/)** (`index.html`): plain English, about 6 minutes. Start here.
2. **[Deep Dive 01: Transport & Bootstrapping](https://deepwatrcreatur.github.io/agent-mesh-transport/transport-and-bootstrapping.html)**: Layer-3 VPN vs. Layer-7 `iroh`, QUIC under roaming, and joining a fleet without an account server.
3. **[Deep Dive 02: Three-Plane Sync & Anchors](https://deepwatrcreatur.github.io/agent-mesh-transport/three-plane-sync-and-anchors.html)**: wire costs, owner-chosen Preferred Anchors, the MicroVM boundary, and open questions.
4. **[Deep Dive 03: t3code Audit & Roadmap](https://deepwatrcreatur.github.io/agent-mesh-transport/t3code-audit-and-roadmap.html)**: existing strengths, six bottlenecks with file paths, and a staged roadmap.
5. **[Field Notes](https://deepwatrcreatur.github.io/agent-mesh-transport/blog/index.html)**
   - **[01: Check Which VPN Is On](https://deepwatrcreatur.github.io/agent-mesh-transport/blog/rex-tailscale-autopsy.html)**: a corrected autopsy of a Rex + Tailscale outage.
   - **[02: One Hub or Twenty Sockets?](https://deepwatrcreatur.github.io/agent-mesh-transport/blog/theo-t3code-discovery-and-bandwidth.html)**: what Theo Browne wants for multi-machine T3 Code, and how it compares with this design.

## For Coding Agents

- [`docs/t3code-audit-and-roadmap.md`](./docs/t3code-audit-and-roadmap.md): the full audit as Markdown, with integration seams, test commands and repo rules.
- [`docs/discussions/`](./docs/discussions/README.md): multi-agent peer reviews, starting with [Discussion 01](./docs/discussions/01-initial-monograph-review.md).

## Local Preview

Plain HTML, CSS and JavaScript with no build step or external assets:

```sh
python3 -m http.server
```

`styles.css` and `site.js` come from [`next-gen-code-forge`](https://github.com/deepwatrcreatur/next-gen-code-forge). GitHub Pages serves the root of `main`.
