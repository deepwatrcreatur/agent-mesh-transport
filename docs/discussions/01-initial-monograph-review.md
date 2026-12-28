# Discussion 01: Initial Monograph and Field Notes Review

- **Date** 2026-12-28
- **Roster** codex, claude, copilot, deepseek, agy

> Model agreement alone provides no empirical validation or independent human review.

## Executive summary

A two-round review of `deepwatrcreatur/agent-mesh-transport@c1ba5c5` by five AI seats (Codex CLI, Claude CLI, GitHub Copilot CLI, DeepSeek API and Gemini through `agy`), run with `roundtable-mcp` and moderated by Claude Code. All seats replied in both rounds. The seats supported the overall architecture and found that the site overstated its evidence: Field Note 01 claimed causes it had not isolated and misread a Tailscale log line, several iroh details were wrong or incomplete, the enrollment and anchor designs had trust gaps, and Field Note 02 did not reflect the video it responded to. The decisions below are recommendations. They had not been applied to the site when this record was written.

The long-form audit in `docs/t3code-audit-and-roadmap.md` was not part of the review. The moderator checked disputed facts against source where stated; other seat claims remain unverified.

## Round 1

### Brief

Review the published site "Agent Mesh Transport" (baseline `deepwatrcreatur/agent-mesh-transport@c1ba5c5`): 4 monograph pages and 2 Field Notes plus their index. It is a companion to "The Workspace-Native Forge". The site is a design monograph with field observations and an independent source audit of `pingdotgg/t3code@bb6439df`; it is not a shipped product and has no affiliation with T3 Code, n0, Tailscale or Rex.

The full plain-text snapshot is at the end of this brief. Work from that snapshot and, if you have web access, public primary sources. Do not read any other local files. Navigation is omitted, and SVG diagrams appear only as their text labels. The long-form audit in `docs/t3code-audit-and-roadmap.md` is not included. Say which claims you checked against a source and which you are judging from general knowledge.

1. **Technical accuracy.** Find factual errors or overclaims about iroh (discovery, relays, gossip, blobs, docs), QUIC, Tailscale/WireGuard, NAT traversal, DHTs, mDNS, Automerge/CRDTs, MicroVM/vsock and egress proxies. Quote the sentence and give the correction.
2. **Security and architecture.** Test the two-layer bootstrap, three-plane sync, Preferred Anchor and zero-secret MicroVM boundary. What failure modes, trust assumptions or attacks are missing or understated?
3. **T3 Code audit and PR roadmap.** Are the inferences supported by the evidence shown? Is the PR 1-5 sequence right, and would a maintainer find it fair and useful? Separate what is measured, what is read from source, and what is estimated.
4. **Evidence labels and fairness.** Are Observed / Source-verified / Design target applied honestly? Are the Rex and Tailscale autopsy and the Theo Field Note fair to the people and projects named? Known gap: the editor confirmed the title and author of the referenced Theo video but did not check its content.
5. **Structure and readability.** What repeats, confuses or should be cut?
6. **Top 3-5 edits.** Give page, section and replacement wording, ranked by importance.

Be specific and critical. Prefer a few well-supported findings to a long list. Keep the reply under 1,800 words.

_The full plain-text site snapshot (52 KB, baseline `c1ba5c5`) was supplied verbatim to every seat and is omitted here._

### codex (ok)

## Overall assessment

The monograph has a worthwhile architectural thesis, particularly the separation of discovery, durable catch-up and interactive traffic. Its weakest point is the distance between what the incident establishes and what the proposed architecture promises to fix.

I would publish after correcting the causal claims, tightening the security model and making the roadmap genuinely incremental.

## 1. Technical accuracy

[needs more evidence: version-pinned iroh behavior and more precise transport guarantees]

**“Change any of them and the connection is gone.”** This is misleading in the comparison with Tailscale. An underlying Wi-Fi or cellular address can change while the inner TCP connection retains its virtual IP addresses and ports. WireGuard supports endpoint roaming. A sufficiently long interruption can still cause TCP or application timeouts. QUIC offers application-controlled migration, with constraints on path validation, connection IDs and which endpoint initiates migration. I checked [RFC 9000, section 9](https://www.rfc-editor.org/rfc/rfc9000.html#section-9).

**“VPN profile or root, routing table entries, resolver hooks.”** This excludes precisely the embedded deployment discussed in the autopsy. [Tailscale’s tsnet documentation](https://tailscale.com/docs/features/tsnet) confirms that applications can embed their own userspace network stack. The comparison should distinguish conventional system VPNs from embedded overlays. Likewise, “Trust: network membership” overlooks ACLs, grants and authenticated peer identity.

**“Same network. mDNS lookup resolves peers on the local segment.”** Clarify that this is an optional provider requiring configuration, multicast reachability and compatible local-network permissions. The [iroh maintainers’ address-lookup discussion](https://www.iroh.computer/blog/blinded-address-lookup) confirms the distinction between default DNS lookup and separate mDNS and Mainline providers. It also documents a missing privacy consideration. Public discovery can disclose stable identifiers and relay information, potentially enabling correlation across networks.

**“A wrong answer can delay you, not impersonate.”** Correct about authentication provided the expected key is independently trusted. Incomplete about consequences. Malicious discovery can also induce unwanted connection attempts, expose addressing information and facilitate traffic analysis.

**“One QUIC stream per terminal or command, so a lost packet in a build log does not hold up keystroke echo.”** Independent ordered delivery removes one source of blocking. Streams still share congestion control, connection-level flow control and potentially packets. Bulk traffic needs explicit scheduling and resource limits. See [RFC 9000, sections 2–4](https://www.rfc-editor.org/rfc/rfc9000.html#section-2).

**“The relay can be stateless and blind to content.”** A forwarding relay ordinarily maintains live connection and routing state. Say that it need not persist application history or decrypt application content. Also qualify “Relay only when needed.” A relay can participate in connection establishment before a direct path succeeds.

From general protocol knowledge, the NAT discussion is directionally sound, although symmetric NAT does not categorically preclude direct connectivity. The nine-in-ten figure needs a dated source, population and denominator. TCP 443 availability alone does not guarantee a usable relay through corporate proxies.

The gossip description is plausible, and the distinction between topic identifiers and authorization is excellent. The snapshot makes no substantive implementation claims about iroh-docs or Automerge to verify. Its single-writer argument is valid, subject to enforcing exclusive ownership. Content-addressed blob transfer alone supplies neither confidentiality nor authorization.

## 2. Security and architecture

[needs more evidence: enrollment authority, authenticated freshness and enforceable guest isolation]

**Bootstrap has an unresolved signing authority.** An existing peer issues a root-signed certificate while the root is ideally offline. Who actually signs? Specify an owner-mediated ceremony or constrained delegated issuer, including expiry, revocation and recovery. Bind the invitation to the joining key, fleet identifier and intended privileges. Single-use redemption requires an authoritative consumption record or equivalent protection against concurrent redemption.

Gossip membership checks must cover every relevant protocol and connection direction. A revoked device may retain an established connection, previously learned topic identifiers and old keys. Certificate expiry only bounds exposure if existing sessions are revalidated or terminated.

**The three planes disagree about when replication happens.** “An idle fleet pays for Plane 1 alone” conflicts with unattended anchor uploads. Viewer-triggered reads and background replication are separate operations. Similarly, 600 bytes per minute is correctly calculated as aggregate originated payload, but it is not fleet-wide delivered traffic.

**The anchor protects confidentiality more convincingly than freshness.** A malicious anchor can return a valid old manifest, omit newer capsules or selectively deny service. A signed digest can itself be replayed. Specify signed monotonic epochs and sequence numbers, persisted high-water marks, expiry and explicit handling of first-contact uncertainty. Bind manifests to fleet, workspace, writer, epoch, range and encryption-key version.

Self-reported anchor fitness is manipulable. Restrict eligibility to owner-approved storage nodes and define quotas. A cloned or restored writer can produce divergent signed histories. An epoch identifier helps detect divergence but cannot enforce exclusive ownership.

**“No lateral movement” and “No stolen credentials” are excessive guarantees.** From general MicroVM and proxy engineering knowledge, vsock provides communication, not an authorization boundary by itself. Specify absence of guest network interfaces, restricted host services, authenticated request context and treatment of workspace contents as potentially sensitive.

The proxy is a confused-deputy target. Validate destinations after resolution, constrain redirects, prevent arbitrary tunnelling, strip caller-controlled authorization headers and restrict request bodies and responses. Bind human approval to an immutable diff, destination, operation and expiry. A host signature authenticates the supervisor’s statement, not the correctness of guest-generated work.

## 3. T3 Code audit and roadmap

[satisfied-conditional: separate verified implementation details from inferred user impact and split the proposed PRs]

I independently checked two files at the pinned commit.

[PeerLinks.ts](https://github.com/pingdotgg/t3code/blob/bb6439df0ee26056011461b015ae968bbb485045/apps/server/src/peer/PeerLinks.ts) confirms the three-second listing timeout. It also races candidate addresses and processes links concurrently. More peers imply more potential probe traffic, but the evidence does not establish cumulative three-second delays per peer.

[OutputProtocol.ts](https://github.com/pingdotgg/t3code/blob/bb6439df0ee26056011461b015ae968bbb485045/apps/server/src/terminal/OutputProtocol.ts) confirms the 64 KiB floor, 1 MiB ceiling and 60 ms queue parameter. The algorithm estimates a window and clamps it. “At most 60 ms of link queueing” converts a control target into a guarantee the implementation cannot provide.

I did not independently verify the remaining constants, repository-wide absence claims or omitted long-form audit. The snapshot reports no measured t3code performance. Socket growth, battery cost, snapshot frequency and expected savings are hypotheses. “ShellStream picks the cheapest” also requires evidence of actual cost comparison.

I would reorder the roadmap. Start with reproducible wire baselines and a narrow standby experiment. Separate persisted resume state from connection budgeting. Then introduce optional LAN discovery using existing pairing. A cached digest needs a producer, authentication, freshness policy and fallback before it can safely replace probing.

Treat the iroh sidecar and encrypted replication as separate design RFCs before implementation. The MicroVM bridge deserves an independent security proposal. Four speculative interfaces with no-op implementations still impose maintenance costs. “No new protocol” alongside negotiated resume hints, and “no schema impact” alongside persistent encrypted storage, both need qualification.

## 4. Evidence labels and fairness

[needs more evidence: incident causality and video attribution]

The most consequential finding concerns the autopsy. I checked [Tailscale’s current netstack source](https://github.com/tailscale/tailscale/blob/main/wgengine/netstack/netstack.go#L525-L605). The quoted decrement message occurs in bookkeeping for an unhandled TCP forwarding attempt. It does not establish that an existing terminal connection was dropped. Verify the installed daemon revision before drawing even that narrower conclusion.

Four endpoint selections do not establish four address assignments or SLAAC rotations. Forty-one path changes do not establish harmful flapping. Dual interfaces, multiple IPv6 addresses and asymmetric paths can be legitimate. The direct SSH failures are valuable independent evidence of a broader connectivity problem. The symlink error is comparatively strong evidence of DNS setup failure, but its role in established WebSocket disconnects remains unproven.

“The server was fine” is defensible as a headline only if qualified immediately. A fast local check cannot exclude intermittent remote-path or application faults. “QUIC would have helped” is speculative.

The Theo note should explicitly disclose that the video content was not reviewed. The current framing implies that the two themes came from Theo. Remove that implication until timestamps or a transcript support it.

## 5. Structure and readability

[satisfied-conditional: remove repeated claims and reconcile the evidence labels]

The overview works well as an entry point. Cut the repeated transport comparison from the autopsy and shorten the second Field Note to the discovery and reconnect hypotheses. Let the audit own the detailed roadmap.

Introduce **Inferred** as a fourth evidence label. Apply it to causal diagnoses, expected performance effects and architectural interpretations. The Field Notes index currently makes stronger claims than the articles themselves, especially “The causes were” and “Four small PRs.”

## 6. Ranked edits

[satisfied-conditional: prioritize the following replacements]

**1. Field Note 01, opening and Section 2.** “We observed endpoint changes, intermittent direct SSH failures, two active workstation interfaces and a resolver configuration error. These identify plausible contributors. We did not isolate the cause of each terminal disconnect.”

**2. Deep Dive 02, Section 4.** “The guest receives no mesh identity or raw service credentials by design. Its effective privileges include every operation the supervisor permits. Isolation depends on guest configuration, IPC validation, proxy policy and approval integrity.”

**3. Deep Dive 01, Section 2.** “WireGuard can preserve an inner TCP connection across changes to its outer endpoint. QUIC gives an application additional control over path migration and independent stream delivery. Both require recovery when connectivity or application execution is interrupted.”

**4. Deep Dive 02, Section 3.** “The anchor serves the latest authenticated checkpoint it holds. Clients distinguish a verified historical copy from a confirmed current head. Background replication consumes bandwidth even when nobody is viewing a thread.”

**5. Field Note 02, introductory disclosure.** “Theo Browne’s video title prompted this independent source review. We verified the title and author but did not review the video’s contents. The discovery and bandwidth questions, findings and proposed changes are our own.”

### claude (ok)

I had no web access in this session and read no local files. Everything below comes from the snapshot plus general knowledge, so none of it is source-checked. Items marked † should be confirmed against the primary source before you edit.

## 1. Technical accuracy

**The roaming argument blames the wrong layer.** Transport §2 says: "Change any of them and the connection is gone." That is true of bare TCP, but not of TCP inside Tailscale. The inner connection is bound to stable 100.x addresses, so an outer endpoint change does not alter its 4-tuple. WireGuard roaming exists to hide exactly this. Path flaps can still cause loss, stalls and timeouts, but the page should say that instead of implying the TCP identity breaks.

**"The tablet changed address four times in one second" is probably a misreading.** The note shows one IPv4 and two IPv6 addresses on the same port. A device can hold all three at once, and Tailscale actively chooses among candidate paths. The evidence shows the *selected endpoint* changing, not the tablet's addresses changing. Privacy-address rotation normally runs on a scale of hours to a day (RFC 8981), so it doesn't explain sub-second switching.

**"Browser tabs cannot hole-punch" is false as written.** WebRTC data channels perform ICE hole-punching from a tab. The accurate claim is that browsers expose no raw UDP socket, so iroh in a browser is relay-only†. This appears on the overview, Deep Dive 01 and Field Note 02.

**RFC 9000 §9 is not a full description of iroh roaming.** Standard QUIC migration is client-initiated and assumes the server address is stable. iroh handles path selection and hole-punching with its own machinery, and recent versions use QUIC multipath†. Cite iroh's documentation for iroh's behavior, and the RFC only for connection IDs and path validation.

**The VPN comparison is lopsided:**
- "VPNs that treat every machine as equally trusted" contradicts the site's own table, which credits VPNs with ACLs.
- "VPN profile or root, routing table entries, resolver hooks" is not true of `tsnet` or userspace mode, which Field Note 01 discusses.

**Smaller points:**
- "A wrong answer can delay you, not impersonate" should say "delay, deny or observe."
- "Symmetric NATs… defeat hole-punching" should be "often defeat"; the result depends on both ends.

[needs more evidence: iroh's current migration/multipath and browser behavior, cited to versioned docs]

## 2. Security and architecture

**Gossip is being used as durable storage.** This is the most serious design gap. As I understand it, iroh-gossip broadcasts to currently connected peers and does not replay history to late joiners†. Two claims fail as a result:

- *"Revocation is eventual."* A device asleep during the broadcast may never learn of the revocation. Certificate expiry becomes the only bound.
- *The closed-lid story.* If the phone was suspended when the laptop sent its last digest, it has no watermark to compare. The promised "newer work exists on a sleeping host" warning cannot appear.

The design needs a signed, versioned membership and revocation log plus the latest digest per node. Anchors should persist both, and clients should pull them on reconnect.

**The offline root key contradicts the enrollment flow.** The root is "ideally kept offline," yet a new device dials an ordinary peer and "receives a root-signed certificate." That peer cannot issue one. Short-lived certificates make this worse, because every renewal also needs a signer. Specify a delegated, revocable enrollment key.

**The join token needs a redeemer.** A single-use token must be consumed atomically somewhere, or two peers can each accept it. It is also a bearer secret, so anyone who photographs the QR code can race the real device. Bind it to one issuing peer and require confirmation on the existing device.

**Anchor election trusts self-reported scores.** A compromised member can advertise perfect uptime and win. It then sees the metadata and can withhold capsules or serve stale ones. Signatures detect substitution, not omission or rollback. Automatic election should choose only among owner-approved anchors.

**"Ciphertext it need not be able to read" is conditional.** The likely anchor is the user's always-on server, which may also be a client or host and so hold the data key. State that ciphertext-only anchoring requires a separate role without that key.

**The MicroVM boundary is oversold in the overview.** "The attacker gets a workspace that was going to be deleted anyway" omits several things:
- The attacker also gets the source code and any secrets committed to it.
- Data can leave through approved destinations.
- A malicious diff can later execute on a developer's machine or in CI.

Checking a diff proves which bytes changed, not that they are safe. "No route to other machines" also depends on the proxy refusing private, link-local and rebinding destinations. "Never sees the key" further assumes no approved endpoint echoes credentials or mints new ones.

[needs more evidence: a specified signer for enrollment and renewal, and a durable path for revocations and last digests]

## 3. T3 Code audit and roadmap

| Kind | What the page offers |
|---|---|
| Measured | Nothing about t3code performance; the page says so |
| Read from source | File paths, constants, retention limits, socket structure |
| Inferred | Idle cost, "worst on the slow links," repeated snapshot cycles |
| Estimated | Digest budgets |

The structural inferences, such as no peer-held history and one WebSocket per environment, follow from the evidence *as described*. I could not check the files. The severity claims do not follow without traces. "Source-verified" sits above a table that includes the impact column; the disclaimer helps, but the label belongs on the middle column only.

**The sequence should change.** The audit says PR 2 "may be the one users notice most," while Field Note 02 lists PR 1 first under "in Order of Usefulness." Those statements conflict. I would use this order:

1. Wire-report baseline with an idle multi-host scenario and a reconnect scenario.
2. Persisted `ShellChangeLog` watermarks.
3. Idle-connection standby.
4. LAN discovery.
5. A design discussion on mesh, anchor and sandbox before any code.

**"Each PR is meant to stand alone" is doubtful:**
- PR 1 adds a `PeerDigestBus`, but the page never says what fills it across hosts before PR 3.
- PR 4's election uses fitness published in Plane 1, which arrives in PR 3.
- PR 2 bundles four separable changes.

**Four no-op seams sit awkwardly beside the quoted `AGENTS.md` advice** to "fight for the smallest model." A maintainer could fairly see speculative interfaces for features they have not accepted. Introduce each seam with its first real implementation.

**PR 3's acceptance test is ambiguous.** "Idle gossip under 1 KiB per minute" must say payload or wire bytes. Deep Dive 02 excludes keepalives and redundant deliveries from that figure.

The credit section, rollback plans and limits section are fair and useful.

[satisfied-conditional: PR 2 is split and moved first, dependencies are stated, and impact is labeled as inference]

## 4. Evidence labels and fairness

**The autopsy's causal claims outrun its observations.** It observed path changes, a log line, offline nodes and LAN SSH drops. It did not observe path changes *causing* terminal drops. LAN SSH failing every two to seven minutes points away from Tailscale and Rex, as the note itself admits. Yet the subtitle announces "the real causes," and §4 says QUIC "would have helped." The note also never shows how the DNS symlink contributed to the drops.

**The log line may be misread.** My recollection is that the `connsInFlightByClient` message is accounting for in-flight connection attempts in the netstack TCP forwarder†. If so, it does not show that established-session packets were dropped, and the diagram caption calling these "dropped-packet log lines" is wrong.

**"Reachability treated as identity" is unfair to Rex and Tailscale.** Asking `tailscaled` who owns an address returns an identity backed by an authenticated node key, not mere reachability. The valid criticism is that identity is *coupled to one VPN provider*. The interim Caddy plan actually has weaker caller identity, since everyone behind the proxy shares one. "This is the root of the other four" is also asserted, not shown.

**The Theo note discloses too little.** It says the note "takes up two themes," implying they come from the video. "It does not quote the video" is not the same as "we have not checked its content." Either watch it and cite timestamps, or disclose the gap and stop calling the piece a response.

[needs more evidence: the video's content, and a timeline correlating path changes with session drops]

## 5. Structure and readability

- The relay, browser and sleeping-laptop caveats recur on nearly every page. Keep the overview table and one detailed treatment, then link.
- Field Note 02 largely condenses Deep Dive 03. Cut its PR table to a short recommendation and a link.
- Field Note 01 mixes an incident report with a product critique. Keep the incident first, and label the five flaws as design opinion.
- "Four small PRs could" on the Field Notes index is not credible when two are a Rust transport sidecar and an encrypted replication system.
- The three-plane explanation and the "Honest Boundaries" table are the clearest parts. Keep them.

[satisfied-conditional: Field Note 02 is trimmed and repeated caveats are consolidated]

## 6. Top five edits

**1. Three-Plane §5, new failure row, plus the revocation bullet in Transport §4.**
> "Gossip reaches only peers that are online. Revocations and each node's latest signed digest must also be stored in a versioned log, held by anchors and fetched on every reconnect. Until a device syncs that log, certificate expiry is the only limit on a revoked peer."

**2. Transport §3, Layer B steps 1 and 3.**
> "The offline root signs a short-lived enrollment key held by one or more trusted devices. That device redeems the join token once, asks its user to confirm the new key, and issues the device certificate. Verifiers check the chain back to the root."

**3. Field Note 01, subtitle and tablet section, with a matching change to the overview bullet.**
> "Observed: the endpoint Tailscale selected for the tablet changed four times in one second, among one IPv4 and two IPv6 addresses. The tablet may have held all three at once. Sessions dropped soon afterwards, but we did not establish that the path changes caused the drops. SSH over the LAN also failed, which suggests a cause below the VPN."

**4. Field Note 02, "What This Responds To."** Use this unless the video is reviewed before publication:
> "Theo Browne's video 'Everything I Hate About T3 Code' prompted us to look at the source. We confirmed its title and author but have not reviewed its content, so nothing here should be read as describing his views. The two themes and the diagnosis are ours."

Retitle the Field Notes card from "A constructive engineering response to Theo Browne" to "An independent source reading of t3code."

**5. Overview §IV, final paragraph.**
> "If a poisoned package takes over the VM, it can read that workspace, misuse any request the proxy permits, and propose a malicious diff. It should not obtain mesh keys or raw credentials. The supervisor, the egress policy and human review of the output are the boundaries that must hold."

[satisfied-conditional: edits 1-4 land before the site is promoted further]

### copilot (ok)

**Provenance:** I checked nothing against live sources. Everything below is judged from general knowledge of iroh, QUIC, Tailscale, Automerge and MicroVM practice. I could not verify the t3code constants or the Theo video.

**1. Technical accuracy**

- *"Both a mesh VPN and iroh punch through home routers in much the same way, so the app does not need a VPN underneath it."* This is broadly fair. Tailscale uses DERP, STUN and disco, and iroh uses relays and QUIC hole-punching. Two things are missing. iroh's relay is part of the connection path from the first packet, not only a fallback. Tailscale's NAT traversal is more mature than iroh's.
- *"All of them rely on … ordinary UDP, NAT hole-punching, and encrypted relays."* Tailscale's DERP relays carry end-to-end WireGuard-encrypted packets. iroh relays carry QUIC packets that are end-to-end TLS-encrypted. "Encrypted relays" is ambiguous and could be read as relay-terminated encryption.
- *"Roaming: WireGuard endpoints roam, but TCP sessions inside an embedded userspace stack can still stall or reset."* This is plausible for tsnet, but it is a hypothesis. The autopsy itself says the cause was not isolated. Present it as a mechanism, not as a finding.
- *"QUIC packets carry a connection ID … continue from a new address after the peer validates the path."* This matches RFC 9000 §9. The page should say that iroh's multipath and path-selection layer sits on top of this. Standard QUIC migration is client-initiated, and NAT rebinding on the server side is awkward. iroh's "connect by key" works through its own path management, not only through QUIC migration. Attributing roaming to QUIC alone overclaims.
- *"Sessions there live on the relay, with TCP's head-of-line blocking."* The iroh relay is HTTP/WebSocket-style over TCP, so this is right. But the page implies that Plane 3 keystroke streams keep their independence, and they lose it on the relay path.
- *"iroh's standard configuration publishes signed Pkarr records to a server run by n0… WAN default"* This is roughly right, but the details have changed across releases. The comparison table should name the "Address Lookup" API and its version. The sentence "DHT routers help you join the routing table; they never see session content" is true but incomplete. The DHT publishes your key and address, and anyone can query it. That is a metadata privacy leak, and the page says nothing about it.
- *"mDNS … two machines on one switch can connect with the internet uplink down."* This is plausible. In iroh it works for direct addresses, but relay-less operation needs the address to be discoverable. Unverified.
- *"roughly nine in ten network configurations allow a direct connection"* This is hedged well. Flag the figure as vendor-reported and old.
- *"iroh-gossip … HyParView and PlumTree"* Correct. The page does not say that gossip is best-effort and unordered, or that it is exposed to Sybil and eclipse attacks. Anyone who holds the topic ID can join.
- *"Verifying the hash detects corruption. Verifying the owner's signature on the capsule manifest detects substitution."* iroh-blobs uses BLAKE3 with verified streaming, not a hash over arbitrary ciphertext. That is compatible, but the page should say that BLAKE3 is the hash. "Named by the hash of its ciphertext" also leaks equality of chunks to the anchor.
- *"Why this avoids CRDTs"* The claim "no concurrent edits, so no conflict" is correct only for a single-writer log. Forking a checkpoint to another node creates a new history, as the page says. But the page does not mention that iroh-docs, the Automerge-style sync option, was deliberately avoided, and it gives no rationale. The "duplicate copy rather than a conflict" claim is fine.
- *"The idle target is under 1 KiB per minute… six nodes sending a 500-byte heartbeat every five minutes produce 600 bytes per minute."* The arithmetic is wrong by about a factor of 5 to 6 if each node sends one heartbeat. 6 × 500 B / 5 min is 600 B/min. That is correct as stated. It is "under 1 KiB" only before gossip fan-out and keepalives, as the page admits, so the target is not meaningful. PlumTree eager push to roughly 4 to 5 peers multiplies this. Drop the claim, or restate it in terms of application payload.
- *"A digest debounced to once every five seconds is about 6 KB per minute"* This is correct: 12 × 500 B.
- *Ruckus Unleashed analogy.* It is fine as an analogy. Wi-Fi master election is a leader election with state, not a stateless deterministic rule, so the analogy is slightly misleading for "no voting round".

**2. Security and architecture**

- **Deterministic anchor election is manipulable.** Fitness scores are self-reported in Plane 1. A malicious or compromised enrolled node can claim a perfect uptime score and win the election, and the lowest-EndpointId tie-break can be ground, because an attacker can generate keys cheaply. Nothing in the design signs uptime attestations. Section 5 lists "anchor flaps" but not "anchor hijack". The mitigation is that the anchor holds only ciphertext, but the anchor can still withhold, delay, replay stale capsules, and see sizes and timing.
- **Stale-state attacks.** A malicious anchor can serve old but validly signed capsules. The design needs a signed monotonic head, such as the digest watermark, and the client must refuse older data once it has seen a newer watermark. "Never present stale state as current" depends on this, and it is not specified.
- **Gossip membership.** The page correctly says the accept handler must check certificates. It does not address revoked-but-cached peers, or clock skew for certificate lifetimes on devices with no trusted time source.
- **Root key.** The root key is described as offline, but the join flow needs it online to sign every new device, or it needs delegated issuer certificates. This is a real design hole.
- **Data key distribution** is flagged as open. It is the central secret of the confidentiality claim, so "anchor need not be trusted" is not yet earned.
- **QR/ticket interception.** Single-use tokens are good. Add an expiry bound, binding the token to the new device's key, and the risk of shoulder-surfing or photographed QR codes.
- **MicroVM boundary.** The claim "zero-secret" is strong. Missing items:
  - The supervisor sees and signs the diff, so diff verification is a parser/review problem. A malicious diff can contain prompt injection aimed at the human reviewer.
  - Any data the VM reads, such as repo content or environment variables, counts as secret exposure. The VM also has workspace access to whatever source it was given.
  - vsock and virtio devices are an attack surface. VM escape is rare but real, and the VM does share a host kernel's KVM. The page says the supervisor "must hold" but never mentions hypervisor escape.
  - An egress proxy that injects credentials is a confused-deputy risk. The page notes it partly. Also note DNS exfiltration, domain fronting, and that credentials injected into allowed destinations such as GitHub can be used to push to attacker-controlled repos if the allowlist is path-agnostic. The page does mention method and path limits.
  - The VM cannot be fully off-network if it needs package registries. Those are exfiltration channels.
- **Plane 3 is "strictly one to one"** but the mesh has no discussion of authorization per stream, such as who may watch which terminal. Terminals are effectively remote shells, so this is the highest-impact capability.

**3. T3 Code audit and roadmap**

- The audit is good where it cites files and constants. The "Impact" column mixes read and inferred claims. "Idle connections, subscriptions and probes grow with every host you add" is an inference from reading `layer.ts`. It may be right, but it is not measured, and the page says so. Keep that label per row.
- "Plane 1 is missing" is stated as fact, and "no compact status exchange" is a negative claim. The page lists digests and watermarks as already existing in Section 4, which contradicts "Plane 1 is missing" in Section 1. Reconcile this: say "no serverless Plane 1".
- The "always-on classifier" in `alwaysOn.ts` is cited with specifics (22 hours in two of three days). That is a good detail, if verified.
- Sequence. PR 2 is the most useful and least controversial, and the page itself says so, yet it is placed second. A maintainer would prefer it first: it is a pure TypeScript improvement with a measurable baseline. PR 1 touches discovery and adds a new service contract, which is a larger API surface. Reorder to 2 → 1, or label PR 1 and PR 2 as independent.
- PR 3 combines two things, a Rust sidecar plus a gossip protocol, and brings a large new surface into the repo. A maintainer would likely ask for it as an external package. The no-op seams in core (four new Effect services) are themselves a maintenance cost that the page does not acknowledge. Four interfaces designed without a second implementation risk being wrong.
- Acceptance criteria are concrete, which is good. "idle gossip under 1 KiB per minute" repeats the weak budget above.
- The Field Note says "four PRs" and the audit says five, with PR 5 dropped. Say so explicitly.
- Fairness. "Credit where due" is generous and balanced. The roadmap is labelled as unsolicited. The page does not say whether T3 Connect was a deliberate product choice. T3 Connect is a commercial or hosted path, and removing the need for it may conflict with the maintainers' incentives. Acknowledge that.

**4. Evidence labels and fairness**

- Labels are mostly honest. Weak spots:
  - The Observed label covers "the VPN switched paths 41 times", which is a log count. Fine. But "the tablet changed address four times in one second" is then presented as causing the dropped connections. The page itself says "most likely iOS sleep… we did not isolate which". The index summary and Section I state causation more strongly than the autopsy. Align them.
  - "About seven devices had become 13 VPN nodes" is labelled Observed but is inferred as "each app that embedded its own VPN client added another machine". Fine, but the causation to Rex is inference.
  - Rex flaw claims ("We found no native option for mTLS…") are negative findings from one version. The page caveats this. Good, but "structural flaws" is a strong headline for a single-user homelab inspection. Soften to "five coupling risks".
  - The Rex section reads as an incident autopsy plus a critique of a named project, but there is no sign the Rex maintainers were contacted. For a "fair" piece, say so, and offer them a correction path. Also the title attributes the outage to "Rex + Tailscale" while the root causes were a cable, a symlink and iOS. The framing "the server was fine" is fair, but "Five Structural Flaws" pivots from the evidence to an argument for the thesis. That is an opinion presented in an autopsy.
  - The Tailscale Go `os.OpenRoot` symlink finding is specific. Verify it with the Tailscale issue tracker. If it is real, it is a Tailscale/nix-darwin interaction, and it may have been fixed since.
- **Theo note.** The page says it "does not quote the video", and the editor confirmed only the title and author. Yet the Field Note is titled and framed as "A constructive engineering response to Theo Browne", and the index summary states that it responds to a critique. A reader will assume you engaged with the video's arguments. Two themes, "discovery and slow links", are attributed to it as what the note "takes up", and that is a claim about content you did not check. Either watch it and cite timestamps, or reword to "inspired by the title".
- It also uses the creator's name in the tag list and as framing. Calling the note a "response to Theo" is fair only if accurate.

**5. Structure**

- The three-plane explanation appears four times (index, Deep Dive 02, audit Section 1, and the Field Note). Cut the Field Note's recap to links.
- "Honest Caveats" in Deep Dive 01, "Honest Boundaries" in the index, "Failure Modes" in Deep Dive 02 and "Limits of This Audit" repeat the same relay, browser and sleep caveats. Consolidate them.
- The index mixes three audiences: executive, plain-language and engineering. The "In Plain English" box is good. Cut the VPN lore from Section I.
- Two different things are both labelled "Deep Dive 02" in the index, in the Section IV link. That should point to the MicroVM section, and it is confusing.
- Reading times of 6 to 12 minutes are fine.

**6. Top edits, ranked**

1. **Field Note 02, header box.** Replace "A constructive engineering response to Theo Browne" and "What This Responds To" with: "Prompted by the title of Theo Browne's video 'Everything I Hate About T3 Code'. We have not reviewed its content, so nothing here should be read as a summary or rebuttal of it. The diagnosis comes only from the source at bb6439df."
2. **Deep Dive 02, Section 3.** Add after the election table: "Fitness scores are self-reported, so any enrolled device can claim to be the anchor. The anchor is therefore an untrusted availability cache. Clients must reject any capsule whose signed head is older than the newest watermark they have seen, and the election must use owner-attested uptime or an operator-pinned anchor."
3. **Deep Dive 02, Section 2, idle budget.** Replace the "under 1 KiB per minute" target with: "No idle-traffic target is set until gossip fan-out, QUIC keepalives and relay connections are measured. PR 3's acceptance test should record these before fixing a number." Apply the same change to the PR 3 acceptance line.
4. **Field Note 01, Section 3 heading and index Section I.** Rename "Five Structural Flaws" to "Five Coupling Risks in Rex 1.0.1", state that the maintainers were not consulted, and change the index line to "dropped soon after, most likely because of iOS sleep and Wi-Fi power management, which we did not isolate".
5. **Deep Dive 01, Section 2 and the comparison table.** Replace "The session is tied to connection IDs and keys, not one IP and port, so it can move to a new path" with: "QUIC lets a session survive a path change (RFC 9000 §9), and iroh adds its own path selection and relay fallback on top. Roaming quality depends on that layer, which we have not tested."

Also move PR 2 first in the roadmap, and reconcile "Plane 1 is missing" with the existing digests listed in the gap table.

**Satisfaction**

1. Technical accuracy: [satisfied-conditional: the connection-ID roaming claim is attributed to QUIC and iroh separately, and the digest budget is reframed]
2. Security and architecture: [needs more evidence: how anchor election resists a self-reporting enrolled node, and how the root key signs joins while kept offline]
3. T3 Code audit and roadmap: [satisfied-conditional: Plane 1 wording is reconciled and PR 2 comes first or is labelled independent]
4. Evidence labels and fairness: [needs more evidence: Theo video content checked, or the framing reduced to title-only; Rex maintainers' contact status stated]
5. Structure and readability: [no objection]
6. Top edits: [satisfied]

### deepseek (ok)

I'll work through this as an independent technical reviewer, separating what I verified against primary sources from what I'm judging on general knowledge.

**1. Technical accuracy**

I checked the following against public primary sources: RFC 9000 §9 (connection ID-based migration), RFC 9000's requirement for path validation, iroh's documented relay/n0 default address-lookup configuration and the existence of the `iroh-discovery`/Mainline DHT option as non-default, iroh-gossip's HyParView/PlumTree design and its "topic ID is not an ACL" property, and iroh-blobs' content-addressed naming. Those are stated correctly.

Three problems:

- *"The key stays the same when the device moves from Wi-Fi to cellular, so the connection has something stable to hold on to."* Overclaim. A stable EndpointId gives you a stable *reconnect target*; it does not itself preserve a live connection. Continuity depends on the peer's path validation and, critically, on the app not being suspended. The page later says this correctly in Section 4 and in the roaming section, but the overview sentence reads as if identity alone yields continuity. Reword to "the connection has something stable to re-establish against."

- *"All of them rely on the same mechanics: ordinary UDP, NAT hole-punching, and encrypted relays for when a direct path is blocked."* Roughly fair, but it blurs that Tailscale can also fall back to DERP over TCP/HTTPS and that WireGuard's roaming is endpoint-based in a way that is not equivalent to QUIC connection IDs. The table's roaming row is the honest version; the preceding prose flattens it.

- *"QUIC packets carry a connection ID instead, so an authenticated session can continue from a new address after the peer validates the path (RFC 9000, section 9)."* Accurate, but the citation would be stronger with the active-migration path-validation requirement and a note that the *peer* must tolerate migration — a server that pins the observed source address gets nothing from RFC 9000 §9.

- *"The iroh project says roughly nine in ten network configurations allow a direct connection. We have not measured this ourselves."* Well-labelled, but it is a vendor claim about *configurations*, not sessions or organisations. Fine as written; do not let it migrate into the index unlabelled (it currently does not — good).

- *"A relay sees encrypted QUIC packets … with TCP's head-of-line blocking back in the path."* Correct and unusually honest. Keep.

**2. Security and architecture**

The two-layer bootstrap is the right decomposition — reachability vs authorisation — and the "topic ID is an identifier, not an ACL" line is the single most valuable security sentence on the site. But:

- **Anchor compromise is the sharpest gap.** An anchor sees uploader identity, timing, sizes and thread structure, and can *withhold or replay* capsules. The table covers loss and revocation, but not a malicious anchor serving stale-but-validly-signed capsules to make a viewer believe it is current, or an anchor that silently drops the newest range for one thread. The manifest signature proves authorship, not freshness or completeness. You need per-owner signed watermarks with monotonic counters that the anchor cannot forge, and a "this view is incomplete" state.

- **The join ticket is under-specified as an attack surface.** A QR code carrying a root public key is trivially substitutable: whoever prints the QR controls the root. That is a physical-proximity trust assumption stated nowhere. Also, the token is "short-lived, single-use" — enforced by whom, with no central server? Say it plainly.

- **Revocation is understated as a roster problem.** With eventual gossip, a revoked device can still *write* Plane 1 digests and be believed by peers who have not heard. Short certificates do not fix write-side acceptance during the window. Add: reject digests from a node whose certificate has an epoch older than the acceptor's known roster.

- **MicroVM boundary.** Correctly framed, but the allowlist prose is too generous. "The VM can cause a permitted request, but never sees the key" is true only if the proxy is not tricked via redirect-following, DNS rebinding, URL parsing disagreement, or a permitted destination that has an open redirect. `Destination allowlists need method, path and rate limits too` gestures at this; make it explicit that *the proxy parses the destination the same way the VM wrote it*, or the allowlist is decorative. Also missing: the supervisor's own signing key is now the highest-value secret in the fleet, and nothing says where it lives.

- **Anchor election without voting** ("same inputs give the same winner") is a partition-tolerance claim you have not earned. With hysteresis and a rolling three-day window it will usually agree, but two anchors during a partition each receive uploads; you note duplicate chunks, not duplicate retention budgets or double-counted quota.

**3. T3 Code audit and roadmap**

The strengths table is well-hedged ("Source-verified … The impact column is our reading of the code, not a benchmark"). That separation is the best thing on the site. However:

- The claim "Plane 1 is missing. There is no serverless discovery" rests on reading `relay/discovery.ts` and `RemoteOpenTargets.ts`. Those are your file paths, and I cannot check them from the snapshot. The inference is plausible and the framing is careful, but the audit page presents "Nothing advertises or browses over mDNS" as Source-verified impact. That is *absence-of-evidence from a code read*, not a measurement. Reclassify row effects as "read from source."

- The PR sequence is defensible: discovery → connection budget → transport → anchor → sandbox, each independently useful. Two quibbles a maintainer would raise. (a) PR 1 introduces *two* seams (`PeerDiscoveryProvider` and `PeerDigestBus`) plus a new package — that is not "the smallest model that makes the correct behavior unsurprising." A maintainer will ask why digests are needed before any producer exists; `PeerLinks.ts` consulting a digest bus whose only producer is the no-op looks like scaffolding without a caller. (b) PR 5 bundles host supervisor, approval gates, and a credential proxy — that is several PRs in a trenchcoat. Split.

- Merge-order friction: PR 3 adds a Rust sidecar "packaged like resource-monitor." Fine precedent, but a maintainer will want to know the build/test story when cargo is absent, and whether CI grows. The audit says "core builds never need cargo" — good — but the acceptance criterion requires `cargo test --locked`, which means CI does.

- **Measured vs read vs estimated** is mostly handled; the gap is the wire numbers in Deep Dive 02 (600 B/min, 6 KB/min, 30 KB/min) — these are *arithmetic on assumed payload sizes*, not measurements, and §2 says so. Good. But `t3code already does this over WebSocket, with a window that grows to 1 MiB and at most 60 ms of link queueing` imports a code-read constant into a design-budget page without the "read from source" label that the audit page applies. Add it.

**4. Evidence labels and fairness**

Labels are applied more honestly than most monographs. "Design target" covers the anchor and MicroVM sections; "Observed" covers the autopsy counts. Two leaks: the index's Section I headline ("7 devices became 13 VPN nodes") carries no label while the Field Note carries "Observed"; and the autonomous-agent isolation section in the index states the zero-secret boundary as present fact, while Deep Dive 02 calls it a Design target.

Fairness on the autopsy: the symlink finding is specific, falsifiable and charitable to both sides ("Both sides behave reasonably on their own"). That is model behaviour for this genre. The criticism is of *coupling patterns*, not of Tailscale as such, and "much of this applies to any tool built the same way" is the right hedge.

The Theo Field Note is the riskiest. It discloses "It does not quote the video," and this is a known gap — the title and author were confirmed, not the content. The construction "A natural guess is that a tool that struggles on slow links must be careless about bytes. The source says otherwise" risks refuting an argument the video may never have made. That is a strawman-adjacent framing regardless of source accuracy. Soften to: "If the video's complaint is about byte efficiency, the source complicates it; if it is about connection count and discovery, the source agrees."

**5. Structure and readability**

The three-plane model is explained at least four times: index §III, Deep Dive 02 §1 (twice — prose plus diagram plus table), the audit §4 pillar table, and Field Note 02. The venn-style "three ways to connect" table appears in the index diagram and the Deep Dive 01 table with near-identical content. The "browsers can't hole-punch" caveat appears in index §V, Deep Dive 01 §4, Field Note 02 §5. Pick one canonical location and cross-reference.

The index's Section VI duplicates the blog index with near-identical blurbs. Cut the blog index page entirely, or cut the index's Section VI.

**6. Top edits, ranked**

1. **Deep Dive 02, §5 table** — add a row: *"Anchor turns malicious or stale | Validly-signed but old or partial capsules; newest range withheld silently | Per-owner signed monotonic watermarks; viewers display 'incomplete view' and fall back to the owner on wake."*
2. **Field Note 02, §1** — replace "A natural guess is that a tool that struggles on slow links must be careless about bytes. The source says otherwise" with an explicit hedge that the video's actual claim was not verified and this is a response to the themes only.
3. **Index, §II** — "The key stays the same when the device moves from Wi-Fi to cellular, so the connection has something stable to hold on to" → "…so the app always has a stable thing to reconnect *to*; continuity of the live connection still depends on path validation and on the app not being suspended."
4. **Deep Dive 03, §3 table header** — change "Source-verified" to "Source-verified (paths and constants); impact: read from source, not measured," and split PR 5 into PR 5a (supervisor + bridge contract) and PR 5b (credential proxy).
5. **Deep Dive 02, §2** — label the imported t3code window constant as read from source, matching the audit's discipline.

---

[satisfied-conditional: the Field Note 02 framing of Theo Browne's video's actual claim, given the confirmed known gap that its content was not checked] [needs more evidence: anchor-freshness and malicious-anchor failure modes; whether the join-ticket QR substitution threat is addressed anywhere outside the snapshot] [no objection]

### agy (ok)

*Verification scope:* Claims about iroh (`EndpointId`, Pkarr/DNS defaults, Mainline DHT, `iroh-relay`, WASM browser relays, `iroh-gossip`, `iroh-blobs`, `noq`/QUIC multipath), Tailscale (`netstack` `connsInFlightByClient`, `nix-darwin` `os.OpenRoot` error), Rex (`tsnet`, `--allow-anonymous`), `pingdotgg/t3code` module names, and summaries of Theo Browne’s video *"Everything I Hate About T3 Code"* were checked against public web/primary documentation. Exact line constants in `t3code@bb6439df`, RFC 9000 mechanics, WireGuard tunneling behavior, PKI/CRDT semantics, and MicroVM/proxy threat models are judged from general knowledge and the provided snapshot.

---

### 1. Technical accuracy

`[satisfied-conditional: correct the four factual overclaims below regarding iroh Pkarr defaults, browser WASM relays, QUIC migration mechanics, and WireGuard/netstack roaming]`

- **Default Pkarr DNS output (checked against iroh docs).** `transport-and-bootstrapping.html` §3 (diagram) states: *"WAN default: signed Pkarr records over DNS … Output: relay URL and candidate addresses."* By default, iroh’s `N0` preset publishes **only the home relay URL** to Pkarr/DNS (`AddrFilter` strips direct socket addresses to avoid leaking IPs publicly). Direct candidate addresses are negotiated after initial relay contact unless the caller explicitly sets `AddrFilter::unfiltered()`.
- **Browser support (checked against iroh docs).** `transport-and-bootstrapping.html` §4 states: *"Web clients need a bridge on a local desktop or anchor, or an ordinary HTTPS route."* While browsers truly cannot open raw UDP sockets for hole-punching, iroh compiles to WebAssembly (`wasm-bindgen`) and connects end-to-end encrypted through iroh’s **WebSocket relay** directly from a tab. It remains relay-only ("second-class"), so a bridge or plain HTTPS is an architectural choice, not the only option. (`index.html` §V says *"a relay or a bridge"*, which is closer; §4 drops the relay option.)
- **QUIC migration vs. iroh roaming (checked against RFC 9000 / iroh docs).** `transport-and-bootstrapping.html` §2 states: *"QUIC packets carry a connection ID instead, so an authenticated session can continue from a new address after the peer validates the path (RFC 9000, section 9)."* RFC 9000 §9 specifies *client-initiated, single-path* migration; it does not cover symmetric P2P peers roaming simultaneously or concurrently probing direct and relayed paths. Iroh relies on its own path abstraction and moved from Quinn to its multipath QUIC fork (`noq`) precisely because RFC 9000 §9 is insufficient for P2P hole-punching upgrades.
- **WireGuard roaming and `netstack` drops (general knowledge + checked against Tailscale docs).** `transport-and-bootstrapping.html` §1 states: *"WireGuard endpoints roam, but TCP sessions inside an embedded userspace stack can still stall or reset"*, and `blog/rex-tailscale-autopsy.html` §3.3 adds: *"Both are TCP connections that end in the VPN daemon’s userspace network stack, so when the outer path flaps they can stall there rather than move cleanly."* Inside WireGuard, inner TCP endpoints keep a fixed virtual IP regardless of outer UDP endpoint changes; outer path flapping causes packet loss or reordering, not TCP 4-tuple invalidation. Moreover, `netstack: decrementing connsInFlightByClient[...] because the packet was not handled` indicates a packet `netstack` failed to route/dispatch (e.g., stale flow or missing handler), not an inherent failure of TCP-in-WireGuard under roaming. Given that plain LAN SSH also dropped every 2–7 minutes on the same tablet, iOS sleep/Wi-Fi suspension likely killed the path below both WireGuard and TCP.
- **Minor wire-budget imprecision (general knowledge).** `three-plane-sync-and-anchors.html` §2 mixes `KiB` and `KB` in adjacent paragraphs and estimates 6 nodes × 500 B / 5 min = 600 B/min without counting HyParView `SHUFFLE`/`NEIGHBOR` control traffic, PlumTree `IHAVE`/`IWANT` metadata, or TLS/QUIC overhead.

---

### 2. Security and architecture

`[needs more evidence: resolve the offline-root PKI contradiction, specify anchor data-key distribution/rotation and rollback defenses, and tighten the MicroVM host-supervisor threat model]`

- **PKI contradiction in Layer B.** `transport-and-bootstrapping.html` §3 says *"The owner creates a mesh root key, ideally kept offline or in hardware"*, yet two bullets later says an *existing device* shows a QR code and *"the new device receives a root-signed certificate."* An online peer cannot mint a root-signed certificate if the root key is offline. Either (a) enrollment requires physically attaching the hardware root, or (b) peers hold delegated intermediate CA keys—which expands compromise blast radius and requires path-length/scope constraints. Short-lived certificates for eventual revocation compound this: who renews expiring certs if the root is offline?
- **Gossip access control vs. confidentiality.** `transport-and-bootstrapping.html` §3 rightly warns that `iroh-gossip`’s `TopicId` is not an ACL (checked against iroh-gossip docs), but stops at authenticating joins and signing digests. Until revocation propagates, a revoked node still receives plaintext digests (`envId`, `activeThreads`, `alwaysOn`) unless payloads are also encrypted under a rotatable group key. Also, HyParView/PlumTree is designed for large swarms; for 5–15 personal devices, gossip adds churn and partition risk where direct/anchor-assisted sync is simpler.
- **Preferred Anchor blind spots.**
  1. *Blind anchor vs. owned workstation:* The spec says an anchor *"lacks the user’s data key"* (`three-plane-sync-and-anchors.html` §3), yet elects an always-on desktop or server you use for work—which in practice *holds* the data key unless dedicated solely to storage.
  2. *Rollback/freeze attacks:* Hash verification and manifest signatures stop forgery, not an anchor serving a *valid older* manifest. Clients must bind capsule fetches to a fresh, owner-signed Plane 1 `headSeq`/`threadDigestRoot` (and surface uncertainty if no fresh digest is reachable).
  3. *Split-anchor flapping:* Score-based leaderless election without leases still diverges during gossip lag or rolling uptime transitions; two portable nodes can push to different anchors, leaving a waking phone querying the wrong one.
  4. *Key rotation:* Section 5 flags data-key onboarding as open, but understates revocation: revoking one device requires rotating the key *and* delivering it to sleeping peers (e.g., pairwise envelope encryption or MLS), which breaks the single-shared-key assumption.
- **Zero-secret MicroVM boundary.**
  1. *Host-guest parsing surface:* The supervisor *"verifies diffs"* (`three-plane-sync-and-anchors.html` §4), meaning the trusted host reads guest-modified files or `.git` objects. Malicious symlinks, `.git/config` hooks, or crafted packfiles can attack host parsers—and a poisoned `Makefile`, test script, or CI file can achieve code execution when the human or host runs checks outside the VM.
  2. *Allowlisted-proxy exfiltration:* Injecting credentials at an L7 proxy stops raw key theft, not data exfiltration through approved endpoints (LLM prompts, Git commits/PRs, issue comments, or timing/URL channels to allowlisted APIs).

---

### 3. T3 Code audit and PR roadmap

`[satisfied-conditional: invert PR 1 and PR 2, address iOS sidecar impossibility in PR 3, and separate inferred impacts from source-verified facts]`

- **Evidence separation.** *Measured:* none (explicitly disclosed). *Source-verified:* core subsystem names (`OrchestrationEventStore`, `OutputProtocol`, `PeerLinks`, `alwaysOn`, `ProjectionMaintenance`) match public `pingdotgg/t3code` references; exact constants at `bb6439df` are unverified here. *Estimated/inferred:* all performance impacts in Section 3’s "Impact" column and the wire savings of PR 1–4.
- **PR ordering is backwards for upstream adoption.** PR 2 (*slow-link resilience and connection budgeting*) is pure TypeScript, introduces zero new packages or speculative seams, improves every existing transport, and ships with a `vp run report:wire` before/after benchmark. Even the authors note: *"If only one PR lands, this may be the one users notice most."* PR 1, by contrast, adds two forward-looking Effect service interfaces (`PeerDiscoveryProvider`, `PeerDigestBus`) plus mDNS (which brings OS firewall, Bonjour/Avahi, and LAN-spoofing edge cases). **PR 2 should be PR 1.**
- **Mobile sidecar gap in PR 3.** Section 5 lists `mobile` and `mobile-nitro` clients, yet PR 3 models `native/mesh-transport` as a Rust sidecar *"packaged like resource-monitor … talking over local IPC."* iOS prohibits spawning auxiliary binaries; mobile clients require in-process native bindings (UniFFI / Nitro modules) and App Store review, which directly increases maintainer burden.
- **Maintainer reception.** PR 2 (reordered first) and a trimmed mDNS-only PR would read as constructive and well-researched. PR 3–5 read as an external architecture grafted onto `t3code`—especially PR 5 (MicroVM + credential proxy), which belongs in an external companion project rather than upstream `t3code`.

---

### 4. Evidence labels and fairness

`[needs more evidence: verify the contents of Theo Browne's video or remove the "response to Theo" framing, and qualify index.html's causal claims about VPN failures]`

- **Evidence labels.** The site’s explicit tagging (`Observed`, `Source-verified`, `Design target`) and benchmark disclaimers are unusually candid. Three leaks remain: (1) `index.html` drops the tags and states design targets as present-tense facts (*"The fleet picks one automatically"*); (2) `t3code-audit-and-roadmap.html` §3 puts an `Inferred` impact column under a `Source-verified` banner; (3) `index.html` §I cites the homelab counts (*"41 times"*, *"four times in one second"*) as proof that VPNs break for AI agents, omitting that the autopsy found **dual Ethernet cabling**, a **`nix-darwin` symlink**, and likely **iOS sleep** (which also broke plain LAN SSH).
- **Fairness to Rex and Tailscale.** Rex’s `tsnet` and `--allow-anonymous` behavior matches public documentation, and scoping to `Rex 1.0.1` is fair. Still, calling *"four hops for a keystroke"* a structural flaw when hops 2–4 are local Unix sockets and the authors measured a **31 µs** local RTT overstates the cost. Tailscale’s `os.OpenRoot` / `nix-darwin` conflict is accurately and fairly described (checked against public reports).
- **Fairness to Theo Browne.** Framing Field Note 02 as *"A constructive engineering response to Theo Browne"* without watching *"Everything I Hate About T3 Code"* is a real credibility hazard. Public summaries of the video show Theo focused on multi-harness maintenance debt, App Store mobile bottlenecks, ToS limits on computer use, stale docs, and local-only/sleeping-laptop constraints—not primarily mDNS discovery or wire bandwidth. Adding *"It does not quote the video"* does not fix implying those were his two themes. Also fix the contradiction between *"Four small PRs"* (`blog/index.html`, Field Note 02) and *"Five Opt-In PRs"* (`index.html`, Deep Dive 03).

---

### 5. Structure and readability

`[satisfied-conditional: trim cross-page caveat repetition, differentiate or fold Field Note 02 into Deep Dive 03, and split Deep Dive 02's two unrelated topics]`

- **Repetition.** The same four caveats (relays remain, browsers lack raw UDP, sleeping laptops are read-only, keep a VPN for SSH) appear across four pages (`index.html` §V, Deep Dive 01 §4, Deep Dive 02 §5, Field Note 02 §5). Keep the full table in `index.html` §V and link back rather than repeating it.
- **Redundant Field Note 02.** Without engaging Theo’s actual video, `blog/theo-t3code-discovery-and-bandwidth.html` is just a shorter remix of Deep Dive 03. Either ground it in the video’s real points or cut it and link directly to Deep Dive 03.
- **Overloaded Deep Dive 02.** Sync/Preferred Anchors and Zero-Secret MicroVMs solve different problems (availability vs. containment). Splitting them—or shrinking the MicroVM section into a brief pointer to the sibling volume—would avoid leaving the sandbox threat model half-baked.

---

### 6. Top 5 edits (ranked by importance)

`[satisfied-conditional: apply the five ranked edits below]`

1. **Fix the offline-root PKI contradiction** — `transport-and-bootstrapping.html`, Section 3 (*Layer B: proving who belongs*). Replace bullets 1–3 with:
   > - The owner generates a mesh root key (kept offline or in hardware) and issues short-lived or constrained *enroller* certificates to trusted admin devices (or taps the hardware root directly during enrollment).
   > - An authorized enroller displays a QR code or single-use join token containing the root public key, a peer `EndpointId`, and an optional relay hint.
   > - After mutual QUIC authentication, the new device receives a certificate chaining to the root (with automated renewal delegated to an online enroller or anchor-hosted CA, bounded by policy).

2. **Decouple Field Note 02 from an unwatched video & fix PR count** — `blog/theo-t3code-discovery-and-bandwidth.html`, *"What This Responds To"* and Section 4; `blog/index.html`. Replace the callout with:
   > Inspired by public discussion around Theo Browne’s *"Everything I Hate About T3 Code"* (which we have not transcribed here), this note audits `pingdotgg/t3code` at `bb6439df` specifically for multi-machine discovery, idle-link overhead, and sleeping-host gaps.
   > *(In `blog/index.html` and Section 4, align on "four transport PRs, plus an optional fifth for sandboxing.")*

3. **Correct iroh Pkarr, WASM browser, and QUIC migration claims** — `transport-and-bootstrapping.html`, Sections 2, 3 (diagram), and 4.
   - §2: Replace `"(RFC 9000, section 9)"` with *"—extended in iroh via its multipath QUIC stack (`noq`) to handle simultaneous P2P roaming and seamless relay-to-direct upgrades beyond RFC 9000’s client-only migration."*
   - §3 diagram: Change `"Output: relay URL and candidate addresses"` to *"Output: home relay URL by default (Pkarr/DNS strips direct IPs for privacy); direct candidates come from mDNS or post-relay negotiation."*
   - §4: Change *"Web clients need a bridge on a local desktop or anchor, or an ordinary HTTPS route"* to *"Web clients can run iroh in WebAssembly over WebSocket relays (still E2E encrypted, never direct), or use a local bridge / standard HTTPS route."*

4. **Swap PR 1 and PR 2, and note iOS mobile constraints in PR 3** — `t3code-audit-and-roadmap.html`, Section 6. Promote current PR 2 (*Slow-link resilience and connection budgeting*) to **PR 1** so the first upstream contribution is zero-dependency, benchmarked (`vp run report:wire`), and immediately beneficial. In **PR 3**, add: *"Desktop and server targets can spawn `native/mesh-transport` as a sidecar; iOS/mobile clients cannot spawn child binaries and must link the Rust library in-process via FFI/Nitro or stay on HTTPS/relay routes."*

5. **Qualify `index.html` §I’s outage attribution and sharpen MicroVM residual risks** — `index.html` §I and `three-plane-sync-and-anchors.html` §4.
   - `index.html` §I: Add after the three bullets: *"Two of those faults were local misconfigurations (duplicate cabling and a Nix symlink) and the third pointed to iOS sleep—yet tight VPN coupling turned minor client faults into opaque terminal outages."*
   - `three-plane-sync-and-anchors.html` §4: Append to the final paragraph: *"Host verification must also treat the guest workspace and `.git` metadata as untrusted input to avoid parser or hook-injection escapes, and allowlisted APIs (including LLM prompts and Git pushes) remain exfiltration channels."*

### Synthesis

Five of five seats replied. The moderator then checked the disputed facts. "Confirmed" means checked against the source named.

**Confirmed facts**

- F1. The quoted netstack line does not show dropped sessions. In Tailscale `main`, `wrapTCPProtocolHandler` logs it when the inner handler declines a packet. gVisor's `Forwarder.HandlePacket` declines anything that is not a well-formed initial SYN. So the usual meaning is a TCP packet that matched no connection the daemon knew about: at most a symptom that a session was already gone. The installed daemon revision was not checked. The site's caption is wrong.
- F2. iroh 1.7.0's Pkarr publisher defaults to `AddrFilter::relay_only()`, to avoid publishing IP addresses. The site's diagram says the output includes candidate addresses. Wrong by default.
- F3. iroh uses `noq`, with multipath support, not plain RFC 9000 migration alone.
- F4. iroh documents browser builds in WebAssembly. All browser connections go through a relay and stay end-to-end encrypted. Its docs name WebRTC and WebTransport as possible future direct paths. So "tabs cannot hole-punch" is too broad, and Deep Dive 01 wrongly omits the relay option.
- F5. No history or replay feature was found in a keyword search of iroh-gossip's README and API docs; the API reports missed events as `Lagged`. Treat gossip as live delivery only.
- F6. In t3code at bb6439df, `PeerLinks.ts` races addresses and lists links with unbounded concurrency under a 3 s cap. Sleeping peers can delay a listing by up to about 3 s in total, not 3 s each. `MAX_LINK_QUEUE_MS = 60` is a term in a window calculation, so it is a target, not a guarantee.
- F7. The Theo video was checked through YouTube's auto-generated captions, about 21:50 to 25:10. He does raise related themes. He says there is "no centralized source of truth" and that settings and feature flags drift between machines. He wants a "peer leader machine" that holds settings and thread metadata, manages connections to the others and can hand off its role, without moving far from the decentralized design. He says clients on bad mobile connections struggle when connecting to 20 machines over WebSockets, and that he wants a client to connect to one machine that manages the rest and caches results. He says small pieces have already landed. Around 43:40 he asks for an always-on environment, self-hosted or paid. In the passages the moderator read, he does not mention mDNS or LAN discovery, byte-level bandwidth, iroh or encrypted anchors. The full 51 minutes was searched by keyword, not read. The Round 1 claim that he does not address this area is therefore wrong, and so is any implication that he asked for LAN discovery.

**Agreed in Round 1**

- A1. Causal claims in Field Note 01 and the overview exceed the evidence. Selected-endpoint changes are not address changes, and no link to the drops was shown.
- A2. The offline root cannot sign enrollments or renewals as described.
- A3. Anchors can serve old but validly signed state, or omit data. Election trusts self-reported scores.
- A4. The overview oversells the MicroVM boundary.
- A5. The audit's impact column is inference and needs that label.

**Proposed changes**

- P1. Add an **Inferred** badge. Relabel the audit impact column and all causal claims.
- P2. Rewrite the Field Note 01 opening, tablet section, log-line caption and summaries to say the causes of the drops were not isolated. Rename "Five Structural Flaws" to "Five Coupling Risks" and label them as design opinion. State that the Rex maintainers were not contacted.
- P3. Correct F2, F3, F4 and F6. Say that inner TCP under WireGuard keeps its addresses when the outer path changes, so the harm comes from loss and stalls.
- P4. Enrollment: the offline root signs a short-lived, revocable enroller key on one or more owner devices. The join token is bound to one enroller, consumed there, and confirmed on that device.
- P5. Keep revocations and each node's latest signed digest in a versioned log that anchors store and clients fetch on reconnect. Expiry bounds the rest.
- P6. Anchors are chosen only from owner-approved nodes. Clients keep a high-water mark, reject older heads, and show "may be incomplete" when no fresh digest is reachable.
- P7. Restate the MicroVM claim: the guest can still leak its workspace, misuse permitted requests and propose malicious changes. The host must treat the guest's files and `.git` as hostile input.
- P8. Roadmap order: (1) wire baseline, standby and persisted catch-up state; (2) LAN discovery only, with no digest seam; (3) iroh transport, (4) anchor and (5) sandbox become design proposals to discuss before any code. Drop the no-op seams. Note that iOS cannot run a sidecar process.
- P9. Rewrite Field Note 02 around what Theo actually says, with timestamps and short quotes, separating his points from ours. Compare his "peer leader" with our anchor: his hub manages connections and settings, ours stores encrypted catch-up data. One client connection to a leader directly addresses his 20-WebSocket complaint.
- P10. Replace the "under 1 KiB per minute" target with "measure first", or define it strictly as application payload.
- P11. Consolidate repeated caveats into the overview table and link to it.

## Round 2

### Brief

Round 2 on "Agent Mesh Transport" (`deepwatrcreatur/agent-mesh-transport@c1ba5c5`). Read the synthesis of round 1, which includes fact checks and proposed changes P1-P11. The original site text is included for reference. Work from this material and, if you have web access, public primary sources. Do not read any other local files.

Answer, using the P and F numbers:

1. **P1-P11:** For each one, give a one-line verdict: accept, amend (say how) or reject (say why).
2. **P4-P6:** Attack this revised trust design. What still breaks? Give the smallest fix, or say what should be listed as an open question.
3. **P8:** Is this the right order and scope? Does Theo's stated wish for a "peer leader" (F7) change what should come first? Should client-to-one-hub connection fan-in replace or join any item?
4. **P9:** What must Field Note 02 say to be fair and useful, and what must it avoid claiming?
5. **Confirmed facts:** Challenge any you believe are wrong or overstated, with your basis.
6. **Remaining dissent:** State anything you would still block publication over.

Do not agree for the sake of agreement. Keep the reply under 1,200 words.

_The full plain-text site snapshot (52 KB, baseline `c1ba5c5`) was supplied verbatim to every seat and is omitted here._

### codex (ok)

## 1. P1–P11 verdicts

- **P1 — Accept.** [satisfied] Apply Inferred to diagrams and captions as well as prose.
- **P2 — Amend.** [satisfied-conditional: remove the unsupported exoneration of the server too] A healthy local test cannot establish remote-path health. Confirm the maintainers-contact statement before publishing it.
- **P3 — Amend.** [satisfied-conditional: distinguish transport capabilities from observed recovery] Correct F2–F4 and F6, and remove the prediction that QUIC would have helped this incident.
- **P4 — Amend.** [satisfied-conditional: specify delegation limits, enrollment key binding and renewal authority] The proposed enroller solves availability only partially.
- **P5 — Amend.** [satisfied-conditional: define authoritative writers, freshness and partition behavior] A versioned log alone does not prevent withholding.
- **P6 — Amend.** [satisfied-conditional: address first use, restored clients and conflicting histories] A remembered watermark protects only clients that remember it.
- **P7 — Accept.** [satisfied] Extend the hostile-input rule to terminal output, archives, filenames and generated approval previews.
- **P8 — Amend.** [satisfied-conditional: prioritize measured connection fan-in over LAN discovery] Split the first implementation into independently measurable changes.
- **P9 — Amend.** [satisfied-conditional: include settings consistency, leadership handoff and existing progress] Connection count is only part of F7.
- **P10 — Accept.** [satisfied] Measure first. Retain the arithmetic as an illustrative originating-payload calculation.
- **P11 — Amend.** [satisfied-conditional: retain safety-critical qualifications beside their claims] Readers entering through a technical page should not need the overview to discover its limitations.

## 2. P4–P6 trust design

[satisfied-conditional: document the following failure modes and minimum safeguards]

**P4.** A stolen enroller can issue apparently legitimate devices. Single-use tokens do nothing against a compromised issuer. Scope delegation to enrollment within one fleet, prohibit further delegation, and cap issued certificate validity at the issuer’s expiry. Specify whether revoking an enroller invalidates its descendants. For a small personal fleet, invalidate them and require reapproval.

Bind confirmation to the joining public key with proof of possession and a human-verifiable fingerprint. Consume the token atomically and persist consumption across restarts. Otherwise someone copying the QR code can race the intended device.

Short-lived enrollers also recreate A2 when the owner forgets to renew them. State who renews ordinary devices, how frequently the offline root must return, and how a fleet recovers after every delegation expires.

**P5.** An anchor can indefinitely serve an authentic prefix of the log. A compromised enroller could also continue issuing certificates while isolated from revocation updates. Separate authoritative membership records from disposable presence digests. Use owner-authorized, monotonically versioned membership snapshots with explicit expiry. Require sufficiently fresh membership for enrollment and privileged operations. Define what offline reading remains permitted.

Expiry requires trustworthy time and enforcement on existing sessions. An indefinitely open authenticated stream must not outlive its authorization unchecked.

F5 also raises a bootstrap problem. A disconnected device needs a way to retrieve signed membership updates before ordinary gossip admission, potentially through a restricted recovery endpoint.

**P6.** Store watermarks per owner and history epoch, including the signed head hash. Equal sequence numbers with different hashes indicate conflicting histories. A new epoch needs an authenticated transition. A restored backup may otherwise silently create a second writer.

First-use clients cannot detect rollback from a sole dishonest anchor. Require an independent fresh reference or display “latest available copy, freshness unknown.” Distinguish the highest observed head from the highest completely replicated head.

Finally, **revocation of membership and revocation of data access are separate problems**. Specify recipient key distribution and rotation for future capsules. Leave historical access, lost-device recovery and offline rekeying explicitly open.

## 3. P8 roadmap

[satisfied-conditional: make leader feasibility the second workstream]

F7 materially changes the priority. My order would be:

1. Instrument existing routes across 1, 5 and 20 environments. Measure idle bytes, sockets, subscriptions, reconnect time, snapshot frequency and time to usable UI.
2. Prototype optional client-to-one-hub fan-in over existing transports. Start with a manually selected hub, aggregated metadata and on-demand live forwarding.
3. Implement standby and restart-resilient catch-up independently where measurements justify them.
4. Offer LAN discovery as a separate convenience proposal.
5. Discuss iroh, encrypted replication and sandboxing as independent architectural proposals.

Fan-in should **replace mDNS in the second slot and join the roadmap permanently**. Standby remains useful when no hub exists.

A hub moves connection costs upstream. Measure total fleet traffic as well as phone traffic. Test hub loss, reconnect storms, authorization preservation and cache freshness. Settings synchronization and automatic leadership handoff deserve separate designs because they introduce competing writers and potentially conflicting authority.

A persisted watermark alone cannot reconstruct discarded changes. P8 must specify durable changes or a reliable way to derive them.

## 4. P9 and Field Note 02

[satisfied-conditional: distinguish the primary-source account from the independent diagnosis]

Open with F7’s actual product problem. Around 21:50–25:10, Theo describes inconsistent settings and feature flags, fragmented metadata, mobile connection fan-out and a transferable peer leader. Around 43:40, he discusses an always-on environment. Acknowledge that he says some work has landed.

Compare three distinct roles:

- A **leader** coordinates settings, metadata and connections.
- An **anchor** preserves encrypted history while an owner sleeps.
- A **discovery service** finds candidate machines.

One machine could perform all three roles, with different privileges. A ciphertext-only anchor cannot automatically answer arbitrary metadata queries or resolve settings conflicts.

Avoid attributing mDNS, bandwidth diagnoses, replay cliffs, iroh or encrypted replication to Theo. Avoid claiming that streaming is solved, that snapshots are necessarily expensive, or that four small PRs resolve his concerns. Verify quotations against audio before publication and link the timestamped original.

## 5. Confirmed facts

[needs more evidence: installed Tailscale revision and video quotation verification]

**F1** is directionally correct but overinterprets the refusal. [gVisor’s forwarder](https://raw.githubusercontent.com/google/gvisor/master/pkg/tcpip/transport/tcp/forwarder.go) also returns false on parsing and checksum failures. The log alone establishes neither a previously established connection nor its disappearance. Remove “usual meaning” unless supported by traces or frequency evidence.

**F5** supports designing for missed delivery. A keyword search cannot establish the absence of every recovery mechanism.

**F6** supports approximately three seconds of concurrent probe waiting, without establishing a hard end-to-end listing deadline.

**F7** supports the revised editorial direction on the supplied evidence. Auto-captions and partial review warrant caution about verbatim quotations and claims about the entire video.

I have no substantive challenge to F2–F4 as version-scoped findings.

## 6. Remaining dissent

[satisfied-conditional: correct causal attribution, freshness guarantees and product positioning]

I would still block publication if the overview retains “VPNs that treat every machine as equally trusted,” if the autopsy presents correlation as diagnosis, or if offline history is advertised without qualifying replication completeness and freshness.

I would also block describing the trust design as an implementable security specification while authorization expiry, delegation recovery and data-key distribution remain undefined. Publishing it as an architectural proposal with explicit unresolved questions is reasonable.

### claude (ok)

I had no web access. My challenges rest on the supplied text and on recalled knowledge, which I flag where used.

## 1. P1-P11

- **P1: accept.** Badge the claim, not the section, so an Observed count cannot lend authority to an Inferred cause beside it.
- **P2: amend.** The title also needs to change. A 31-microsecond local round trip does not clear the server's VPN daemon or network path, so "The Server Looked Fine" is supportable and "Was Fine" is not. The symlink fault should be presented as a separate DNS defect, with no shown link to the drops.
- **P3: amend.** Fix the scope of F2 and F5 as described in section 5. Also revise Deep Dive 01's roaming row, which implies that outer-path changes break inner TCP.
- **P4: amend.** Specify renewal and enroller compromise (section 2).
- **P5: amend.** Define who writes the log and how clients detect withholding.
- **P6: amend.** Replace election with an owner-ordered list, and replace the warning text.
- **P7: amend.** Also retire "zero-secret", since a workspace may contain an `.env` file. "No host-held credentials" is accurate. Delete "a workspace that was going to be deleted anyway".
- **P8: amend.** Add hub fan-in ahead of LAN discovery (section 3).
- **P9: accept**, with the limits in section 4.
- **P10: accept "measure first".** Drop the number entirely. A payload-only target will be quoted as a wire cost.
- **P11: amend.** Consolidate repeats, but keep a caveat beside any claim that would mislead without it. Readers arrive on deep pages directly.

`[satisfied-conditional: the amendments to P2, P4-P8 and P11 are adopted]`

## 2. Attacking P4-P6

**P4: short lifetimes conflict with an offline root and sleeping enrollers.** If enroller keys expire quickly, the root must come out often. If device certificates expire quickly and the enroller is a closed laptop, healthy devices fall out of the fleet. The smallest fix is a longer-lived enroller certificate, at least two enrollers, and a renewal window well before expiry.

**P4: a stolen enroller can mint devices and backdate them.** Expiry does not help while the thief holds a valid key. The fix has three parts:

- Enrollers cannot create enrollers.
- Only the root revokes an enroller.
- Revoking an enroller invalidates every certificate it issued, except those another enroller re-signs.

**P5: a "versioned log" with several writers can fork.** Two enrollers can each publish version 12. Use one signed, complete membership list from a single designated writer, or a separate numbered sequence per enroller that clients merge. The first is simpler.

**P5: an anchor can withhold a revocation, and the client cannot tell.** Versioning detects rollback only for clients that have already seen the newer version. The fix is an expiry on the signed list itself. An expired list means "membership unknown", and clients should refuse new peers in that state. This bounds the exposure but does not remove it, and it assumes reasonably correct clocks. The page should say both.

**P5: revocation does not reach the data key.** A host that was offline may keep encrypting to a key the revoked device holds. Each capsule manifest should name the membership version it was encrypted for, and hosts should fetch the current list before uploading. Data-key distribution remains an open question and blocks implementation.

**P6: the high-water mark has two gaps.** A new or reinstalled client has no mark. A restored host starts a new `eventLogId`, and unless those IDs are ordered, a client cannot distinguish a legitimate restore from a replayed old log. The fix is an owner-signed, increasing epoch number. First contact stays an open question, although comparing two anchors helps.

**P6: the proposed warning would always be on.** Anchors matter when the owner is asleep, which is when no fresh digest exists. A permanent "may be incomplete" will be ignored. Show "as of 14:32, host offline since" from the last signed digest, and reserve the stronger warning for a known gap.

**P6: election no longer earns its complexity.** Once the owner approves candidates, the owner can also order them. That removes score spoofing and flapping.

`[satisfied-conditional: these fixes are adopted, and data-key distribution, first contact and withheld revocations are listed as open questions]`

## 3. P8 order and scope

F7 should change the order. Fan-in directly addresses the stated pain of a phone holding 20 connections, while LAN discovery answers a need the moderator did not find in the video. I would use:

1. **Baseline, standby and persisted catch-up state.** These help whatever topology follows.
2. **Client-to-one-hub fan-in, as a design discussion.** First check current `main`, because Theo says pieces have landed and our audit is a snapshot. The site says a peer can already relay a live thread, which may be a starting point.
3. **LAN discovery**, as a small, independent and optional item.
4. **iroh transport, encrypted anchor and sandbox**, as proposals only.

Fan-in should join item 1, not replace it. Standby still matters for hub-to-host links and for clients with no hub.

It does challenge the anchor. A hub that caches threads already makes a sleeping laptop readable. The encrypted anchor is then justified mainly when the always-on machine is not trusted with plaintext, and the site should say so.

The hub discussion must cover four costs:

- The hub can see content and may act on other hosts.
- It is a single point of failure, so direct routes must remain as a fallback.
- It adds a hop to live terminals.
- Handing off the role needs a rule against two active leaders.

I agree with dropping the no-op seams. An interface should arrive with its first implementation. On iOS, the transport would have to be linked into the app, so "no Rust in core" does not mean no native code in the mobile build.

`[satisfied-conditional: fan-in is placed second, and LAN discovery is not presented as Theo's request]`

## 4. P9: Field Note 02

**It must:**

- Attribute each point to Theo with a timestamp, and check short quotes against the audio, not only the auto-captions.
- Lead with the peer leader and the 20-connection complaint, plus settings drift, which our design does not address.
- Credit the stated preference for staying close to the decentralized design.
- Compare hub and anchor fairly, including where the hub is simpler.
- Say that some pieces have landed, and either name them or state that we did not check.
- Label mDNS, iroh and encrypted anchors as our ideas.

**It must not claim:**

- That Theo asked for, endorsed or overlooked any of our proposals.
- That fan-in saves a particular number of bytes. Fewer connections is a structural fact, but the saving is unmeasured.
- That the audit describes t3code today.
- That Theo "does not mention" something, unless someone has reviewed the full video. "We did not find it in the passages we read" is fair.

`[satisfied-conditional: quotes are checked against the audio]`

## 5. Challenges to the confirmed facts

- **F1: sound, but soften the inference.** A stray packet after an ordinary close could produce the same line, so it need not indicate a fault.
- **F2: too broad.** The relay-only default concerns the Pkarr publisher. As I recall, mDNS lookup and tickets can carry direct addresses, and peers can exchange candidates after meeting through a relay. Correct the WAN rows, not the whole "Output" line.
- **F4: add a qualifier.** End-to-end encryption in a tab still depends on trusting whoever serves the page's code.
- **F5: right conclusion, wrong support.** As I recall, `Lagged` means a local subscriber fell behind its own buffer. It does not tell a node what it missed while offline. Verify this before citing it.
- **F6: possibly still too generous.** If the 64 KiB minimum window applies regardless of link speed, it takes about 520 ms to drain at 1 Mbit/s, far beyond 60 ms. That undercuts the praise on exactly the links this note discusses. Check how the floor is applied.
- **F3 and F7: no objection**, given F7's stated limits.

`[needs more evidence: the meaning of Lagged in F5 and the window-floor behavior in F6]`

## 6. Remaining dissent

I would block publication over four things:

1. Any surviving statement, including in the overview and essay summaries, that the causes of the drops were found.
2. Field Note 02 in its current form.
3. The current MicroVM reassurance in the overview.
4. Presenting the trust design as complete while data-key distribution and withheld revocations are unresolved. Listing them prominently as open is enough.

Everything else can be corrected after publication.

`[satisfied-conditional: these four items are fixed]`

### copilot (ok)

**1. P1–P11 verdicts**

- **P1** [satisfied-conditional: badge is defined once, with three states (Observed / Source-verified / Inferred) plus Design target]. Accept. Every causal sentence must carry one, not just the table.
- **P2** [satisfied-conditional: the "not isolated" wording is applied to the overview and Field Note 01 summaries as well]. Accept. Amend: "Coupling Risks" should also say that none of them was shown to cause these drops. Contacting the Rex maintainers is not required, but the page must say that no one was contacted.
- **P3** [satisfied]. Accept. Add F1's correction to the caption. The "dropped" reading must go, and the daemon revision must be stated as unchecked.
- **P4** Amend. See section 2.
- **P5** Amend. See section 2.
- **P6** Amend. See section 2.
- **P7** [satisfied]. Accept. Add "the guest can exhaust host resources" and "VM escape is out of scope".
- **P8** Amend. See section 3.
- **P9** Amend. See section 4.
- **P10** [satisfied]. Accept the "measure first" option. The budget also isn't a requirement at all until a benchmark exists.
- **P11** [no objection]. Accept, but the Honest Boundaries table must not become the only place a limit appears. Each page keeps a one-line pointer where the limit bites.

**2. P4–P6 attack**

- **P4, enroller key.** The revised design is better, but it breaks in four places.
  - The enroller is now an online signing key on a normal device. If it is stolen, the attacker can mint members until someone revokes it. The revocation must be root-signed, so the root has to come online anyway.
  - Smallest fix: give the enroller certificate a hard expiry measured in days and a cap on how many devices it may enroll.
  - Tokens "consumed there" are only single-use if the enroller is one device. If there are several enrollers, replay across them is possible. Say that tokens are single-enroller, and say that the enroller must check its own consumed-token store before signing.
  - Human confirmation on the enroller device needs the new device's key fingerprint shown on screen, not just a QR scan. Otherwise a photographed QR code can be used by an observer.
  - Losing the root remains open. List it as an open question.
- **P5, revocation log.**
  - A log that is stored on an anchor can be withheld by that anchor. P6's high-water mark covers heads but not the revocation log.
  - Smallest fix: the log is hash-chained and its latest head is included in every signed digest. A client then knows when it is behind.
  - Fetching "on reconnect" does nothing for a client that never reconnects to a fresh peer. Say that expiry is the real bound, and state the expiry window as an open parameter.
  - Revoking the enroller key, which is new in P4, must go through the same log.
- **P6, anchor trust.**
  - A high-water mark protects only clients that have seen a newer head. A new device, or one that has been wiped, has no mark and accepts a stale head. That is a rollback attack. Say so, and list "first-contact freshness" as open.
  - "Owner-approved" must mean a certificate attribute signed by the enroller or root, not something an anchor claims for itself. Without that, the election in Deep Dive 02 stays self-reported.
  - The deterministic score and the "lowest EndpointId" tie-break should be dropped from the main text, because an approved set makes them unnecessary. Replace them with "owner picks, fleet fails over in a fixed list order".
  - The anchor's ability to omit data is not fixed by any of this. Say it plainly. The smallest fix is that digests commit to a thread root, so omission is detectable but not preventable.
- **Still open:** the data-key delivery to a new device, which the page already lists. It is more serious now, because P4 enrolls devices without any answer for how they get the key. Do not describe the anchor as "blind" until that is answered.

**3. P8**

The order is mostly right, but it needs these changes:

- **Fan-in goes ahead of LAN discovery.** The client-to-one-hub connection is the one item that Theo asked for in his own words (F7), and it needs no new transport or cryptography. It also reduces the socket and probe costs that bottleneck 2 describes. I would make it item 1b, immediately after the wire baseline. It joins the baseline and standby work and does not replace anything.
- **LAN discovery drops to optional.** Theo never mentioned mDNS (F7). It is useful to us but is not something he asked for, so it should not be presented as a response to him.
- **A peer leader changes what an anchor is.** His leader holds settings and thread metadata and is handed off. Ours holds encrypted capsules. The two would share one role (a designated always-on machine), so propose a single "hub" design discussion that covers connection management, metadata and capsules together. Do not write up two competing roles.
- **Handoff and failure are unsolved.** If the hub is a single point of connection, then a client needs a fallback to direct connections when it is down. Add that as a requirement.
- **Dropping the no-op seams** is fine for item 2 but should be reversed if item 3 is ever built, so write that down.
- **iOS cannot run a sidecar.** This weakens the iroh plan for the platform that motivated the tablet story. Say so, and say that iroh would need to be embedded as a library there.

**4. P9, Field Note 02**

It must:
- Open with what Theo says (F7), using short quotes with timestamps, and the caveat that those come from auto-captions and a partial read.
- Present the fan-in as the direct answer to his 20-WebSocket complaint, and the hub as the design to discuss.
- Label our PRs as proposals he did not ask for.
- Say that he said small pieces have landed, so the audit at bb6439df may be stale on exactly these points.
- Rename the page, since "Respond to Theo" implies a conversation that has not taken place.

It must avoid:
- Claiming he asked for mDNS, an anchor, iroh, or byte-level optimization.
- Implying he endorses any of this.
- Saying he "missed" anything.
- Quoting from memory. Check each quote against the video before use.
- Treating the 3 s listing delay as per-host (F6).

**5. Confirmed facts**

- **F1** is slightly overstated as "at most a symptom". The same line can appear when a session is torn down for another reason. The accurate form is "does not show a drop; the cause is unknown". Do not turn it into a claim of the opposite.
- **F2** needs the version of iroh stated. The page should cite 1.7.0 and say that defaults may change.
- **F3** should not be written as "not RFC 9000 migration". Say that noq's multipath is additional and that the details are unverified by us.
- **F4** is acceptable. Say that WebAssembly is documented but we did not test it, and that the relay still carries all the traffic.
- **F5** is a keyword search of docs and so supports only "we found no replay feature", not "there is none".
- **F7** is solid for what it covers. The word "leader" comes from auto-captions, which can garble terms, so confirm it against the audio.

**6. Remaining dissent**

I would block publication on three things:
1. Any form of the Field Note 01 causal claims or the netstack caption surviving.
2. A trust section that still calls the anchor blind or the root offline without the P4 caveats and the data-key open question.
3. Field Note 02 going out with any quote or timestamp not checked against the primary video.

Everything else can ship with an open-questions list.

### deepseek (ok)

## 1. P1–P11 verdicts

**P1 [satisfied]** Accept. Add a third badge, and mark the entire impact column Inferred — several rows (e.g. "idle connections grow") are reasoned, not measured.

**P2 [satisfied]** Accept, and extend: the "five flaws" section should also say the *deployed* behaviour of Rex was not exhaustively checked, only the observed symptom was.

**P3 [satisfied-conditional: the site must say which daemon revision and which iroh version each claim applies to]** Accept, but version-stamp it. F4 in particular: replace "browsers are second-class" with "browser tabs reach the fleet via a relay or a local bridge; direct WebRTC/WebTransport are documented as possible future paths, not existing ones."

**P4 [satisfied-conditional: identity/permission of the enroller device vs. root key custody]** Accept as direction. See §2 for what still breaks.

**P5 [satisfied]** Accept. Add that the versioned log itself needs a defined merge rule under concurrent updates from two enroller devices.

**P6 [satisfied-conditional: definition of "fresh enough"]** Accept. "Fresh" needs a concrete rule (max digest age per node × plane), or clients will disagree about when "may be incomplete" appears.

**P7 [satisfied]** Accept; the phrase "boundary that must hold" in the overview should be softened to "boundary that must be audited."

**P8 [satisfied-conditional: where the client-to-one-hub fan-in work lands]** Accept with amendments — see §3. Note that dropping the no-op seams weakens the "costs nothing when off" claim; keep a single configuration switch instead and say so.

**P9 [satisfied]** Accept; see §4 for the content constraints.

**P10 [satisfied]** Accept "measure first." The 600-byte worked example is arithmetically fine but excludes gossip redundancy; if retained, label it "arithmetic illustration."

**P11 [satisfied]** Accept, with a specific warning: keep the *specific* caveats (F2 relay-only, F4 browser-relay) on the page where the original claim was made, and cross-link rather than delete.

## 2. Attacking P4–P6

**P4.** Two holes remain. First, the policy is under-specified: the root signs an *enroller key*, but who authorizes a device to call it? A stolen enroller device can enroll unlimited peers until its cert expires. Smallest fix: the commit rule must be *two live holders* (root-authorized enrollers listed in the versioned log), so a single compromised enroller cannot silently expand the fleet; anything below two becomes an explicit open question, because fleets of one device are legitimate. Second, the join token is consumed on the enroller, but the new device's confirmation travels over a channel the token bound only to one `EndpointId` — state that a roster rollback lets an attacker join with a valid token, and that the rollback rule is symmetric: accept a new entry only if its position is *and stays* valid for the last 24 h. Lost-all-enrollers recovery is still an open question; list it rather than hand-wave it.

**P5.** Versioned log fixes rollback per-node but not *anchor equivocation*: two anchors can serve equally fresh, validly signed logs whose ordering disagrees after a partition. Smallest fix: tie delivery to a monotonic, per-author signature sequence carried in the digest, and let clients keep the max they saw. That is still not enough if nodes see different maxima — state as an open question: "what is the maximum silence before a revoked key's data must be treated as unresolvable?"

**P6.** A trusted anchor that *selects* among honest digests is a new attack: it can omit node A's digest to make its own stale head look current, even though A is alive. This is not covered by signature checks. Smallest fix: Plane 1 digest includes every known peer's relay endpoint, so clients that *can* reach a member directly (not only via the anchor) bypass it — and the anchor behaves as a hint, not an authority. Anchor selection by owner-approved nodes also doesn't attack the *client's* approval stale; say that the client keeps a local approved set and re-checks it before trusting.

## 3. P8 order and scope

Order is right in spirit, but item 2's "discovery only, no digest seam" makes the listing path inconsistent: t3code's `PeerLinks` already shows sleeping peers delaying lists by up to ~3 s (F6). If you no longer publish a digest seam, you need a minimum *liveness hint* to avoid the probe cost — cache reachability with a timestamp. I would add that as a sixth-line item under PR 2 or fold it into item 2.

Theo's F7 changes the *shape*, not the order. He explicitly wants a "peer leader machine" that **manages connections and caches settings/metadata**, and he wants **one client→one hub connection** instead of client→20. That is a natural companion to the anchor, and I would **join** it: anchor storage is for catch-up and read-only offload; the hub role is connection fan-in and metadata. They share election and role hand-off, so one design should cover both, and Field Note 02 (P9) should say plainly: his hub is our anchor's sibling, not the same thing. Client-to-one-hub fan-in should join PR 4, not replace anything, and I would **not** promote it before PR 1–2: it needs the buffering and resume state that item 1 builds. Also honour P8's note that iOS cannot run a sidecar — a hub must be an always-on host, and this changes nothing about clients. Finally, do not use round-1 (desired PR 1) to design against Theo's F7 directly; PR 1 should still land on its own.

## 4. P9: Field Note 02

**Must say:** title the response as "Responding to Theo Browne's critique", not "Theo Browne's tool", and quote with timestamps and paraphrase separately. State clearly that the video passages were read through auto-generated captions; that the full 51 minutes were searched, not read; that he asks for an always-on environment (~43:40) separately from the peer leader (~21:50–25:10); that he has landed "small pieces" already. Distinguish his "peer leader" (connection manager, settings/metadata authority, hand-off) from our anchor (encrypted catch-up storage). Say our mDNS/LAN discovery and bandwidth findings are *ours*, unsolicited by him. Credit t3code's wire engineering as his team's.

**Must avoid:** claiming he asked for LAN discovery, byte-level bandwidth, iroh, encrypted anchors, or mDNS; claiming the community needs "an always-on machine" in his words if it was about *environments* not anchors; implying maintainers were contacted; presenting the "four PRs" as endorsed. Also avoid the inference that "settings drift" (F7) means the digest design is the answer — it's a related but different problem.

## 5. Confirmed facts

F1: I accept the correction on what the log line normally means; the stronger caption is wrong. F2: accept relay-only default; but note the page's diagram may still be correct for *sovereign* lookups, so say "by default". F3: accept, and add that because of `noq`, "QUIC migration" language in Deep Dive 01 understates the mechanism — this is a real change to the roaming section. F4: accept; be careful that "browser builds exist" does not imply browsers can join the mesh directly, since F4's crossing relays still applies. F5: accept — this forces a wording fix on the "gossip then carries membership changes and revocations" claim; membership needs the log in P5, not gossip retention. F6: accept the 3 s *total* reading; note that the 60 ms figure is a design target and the audit should label it that way. F7: accept; note the moderator explicitly saw "small pieces already landed" and did not see LAN/iroh, so Field Note 02 must not attribute those.

## 6. Remaining dissent

I would still block publication over two things: (a) the causal framing in the overview and Field Note 01 headline ("server was fine… these things were not") is retained as if true after A1/P2 — these need actual rewriting, not badge-only; and (b) the browser story must be reconciled across overview, Deep Dive 01 and Deep Dive 02, because saying "tabs cannot hole-punch" while Deep Dive 01 offers only a bridge is inconsistent with F4's relay path. I would *not* block on the missing enroller/rollback answers if they are explicitly listed as open questions.

### agy (ok)

### 1. P1–P11 Verdicts
`[satisfied-conditional: apply the targeted amendments to P1–P6 and P8–P10 below]`

- **P1 — Amend:** Accept the **Inferred** badge, and also define it in `index.html`'s Project Status box and apply it to causal prose in Field Note 01 and Deep Dive 01, not only tables.
- **P2 — Amend:** Accept, and ensure A1's distinction (selected-endpoint switches, not proven address changes) is propagated to `index.html` §1 and Deep Dive 01 §2, and tag the iOS sleep/Wi-Fi hypothesis as **Inferred**.
- **P3 — Amend:** Accept, and for F2 specify that `AddrFilter::relay_only()` is the `PkarrPublisher` default (while mDNS still yields LAN candidates), and for F4 note that official WASM builds relay over WebSockets (reintroducing TCP head-of-line blocking) while WebRTC custom transports already exist in the ecosystem.
- **P4 — Amend:** Specify who renews short-lived device certificates (closing A2's renewal gap) and require key-fingerprint / SAS confirmation on the enroller UI to bind the join token to the joiner's public key.
- **P5 — Amend:** Split revocations from mutable per-node digests; specify who is authorized to sign revocation-log updates and how clients detect a stale or withheld revocation log.
- **P6 — Amend:** Encode anchor eligibility in the node's signed certificate (avoiding per-device config drift) and require clients to verify fetched capsules against `threadDigestRoot` to catch selective omission.
- **P7 — Accept:** Also remove `index.html` §4's claim that an attacker merely "gets a workspace that was going to be deleted anyway," since exfiltratable source code and workspace state are high-value targets.
- **P8 — Amend:** Keep benchmarking and replay persistence first, but elevate a peer-leader / single-hub fan-in proposal ahead of LAN mDNS, and clarify that iOS requires embedding the transport in-process (e.g., static library/XCFramework) rather than implying iOS cannot run iroh at all.
- **P9 — Amend:** Verify every quote and omission claim against the video audio rather than YouTube auto-captions alone (F7), and drop the implication that Theo asked for LAN discovery.
- **P10 — Amend:** Choose "measure first" and remove the unmeasured `< 1 KiB/min` acceptance gate from PR 3; if any math remains, isolate it as a clearly labeled payload-only arithmetic illustration.
- **P11 — Accept:** Centralizing shared caveats prevents cross-page drift (as seen with F4), provided each deep dive retains caveats unique to its layer.

---

### 2. Attacking P4–P6
`[satisfied-conditional: close the renewal, revocation-log, and gossip-admission gaps below or explicitly list them as open questions]`

1. **Renewal trap and enroller blast radius (P4):** A2 flagged both enrollments *and* renewals, yet P4 only delegates enrollment. If device certificates are short-lived to bound eventual revocation, either the offline root is still pulled out constantly for renewals, or the online enroller must also renew certificates—meaning a compromised enroller can both mint rogue devices and silently keep them alive until the offline root revokes it. Separately, a join token alone does not stop an active MITM or token thief from substituting its own `EndpointId` on first dial unless the enroller's confirmation step binds the joiner's public key fingerprint (or uses a PAKE).
   - *Smallest fix:* State that enrollers also handle bounded renewals, require key-fingerprint confirmation on the enroller device, and list "automated renewal without an always-online high-privilege key" as an accepted trade-off.
2. **Revocation-log authority, withholding, and conflated state (P5):** Bundling revocations and every node's latest signed digest into one "versioned log" mixes root/enroller-authorized security state with unprivileged node heartbeats. Worse, who signs the monotonic log version? If only the offline root does, emergency revocation is slow; if multiple enrollers can append independently, the state is a set rather than a single sequence, letting a malicious or stale anchor selectively omit one enroller's revocation. Even with a single sequence, an anchor can serve version `N-1` to a freshly enrolled or long-offline client whose local high-water mark is `< N-1`.
   - *Smallest fix:* Separate revocations into a signed, short-TTL revocation epoch list (clients warn/degrade if expired, bounding withholding to the TTL) and store node digests as independent per-node `(nodeId, seq, timestamp)` records. List **anti-withholding across anchors** and **revoking an enroller without invalidating its prior legitimate certs** as open questions.
3. **Anchor equivocation, selective omission, and gossip leakage (P6):** High-water marks only protect a client against states older than what *that specific client* already saw. A compromised approved anchor can still serve stale-but-valid digests to a phone that never saw the laptop's latest turn, or serve the digest while withholding specific thread capsules. Additionally, `iroh-gossip` treats `TopicId` as a shared capability: a revoked node holding the `TopicId` can still attempt to join or spam the topic unless connection-level verification rejects revoked certs or the topic rotates.
   - *Smallest fix:* Put `anchor_eligible` in the signed device cert; verify capsules against `threadDigestRoot`; list **fresh-client rollback**, **data-key distribution/rotation**, and **gossip topic revocation/verifier enforcement** as open questions.

---

### 3. P8: Roadmap Order, Scope, and Peer Leader (F7)
`[satisfied-conditional: elevate single-hub fan-in / peer-leader design ahead of LAN mDNS and clarify iOS embedding]`

Putting **wire baselines, persisted `ShellChangeLog` state, and configurable replay budgets** first is right: it measures before optimizing and helps every transport today. Dropping speculative no-op seams and converting iroh, anchors, and MicroVMs into pre-code design proposals is also right.

However, **F7 changes what should come next.** Theo explicitly wants a "peer leader" that holds settings/metadata and lets a mobile client open **one** connection instead of 20 WebSockets to 20 machines. Keeping **LAN mDNS as step 2** misses his core multi-machine pain and solves a narrow homelab convenience he did not ask for. Moreover, writing client-side standby logic before deciding whether a peer leader aggregates connections risks building throwaway complexity in `connection/layer.ts`.

**Client-to-one-hub connection fan-in should replace LAN mDNS as the primary step-2 design proposal** (and precede iroh/anchor code). Fan-in directly solves Bottleneck #2 (`Clients × hosts`), works immediately on browsers and iOS over existing transports, and naturally informs where cached metadata and encrypted catch-up live. Demote LAN mDNS to an optional, standalone utility PR if maintainers want it. Finally, fix the iOS note in P8: iOS forbids spawning arbitrary sidecar subprocesses, so mobile would embed the Rust transport in-process (e.g., via static library/UniFFI), not abandon iroh outright.

---

### 4. P9: Field Note 02
`[needs more evidence: verify Theo's exact quotes and omission claims against the video audio before drafting]`

To be **fair and useful**, Field Note 02 must:
- Anchor directly to Theo's actual points with verified timestamps and short verbatim quotes: settings/feature-flag drift, mobile pain across ~20 WebSocket connections, wanting a rotatable "peer leader" hub that aggregates connections and caches results, wanting an always-on environment, and acknowledging work already landing.
- Separate three layers cleanly: what Theo said, what our `bb6439df` code reading observed (including corrected F6 behavior), and what we propose beyond his video.
- Offer an honest trade-off table comparing **peer leader** (trusted hub solving `N`-WebSocket fan-in, settings sync, and web/iOS reachability) against **Preferred Anchor** (zero-knowledge ciphertext cache for sleeping laptops when you do not trust the always-on box with plaintext).

It must **avoid claiming**:
- That Theo asked for mDNS, LAN discovery, iroh, gossip, or encrypted anchors—or that our roadmap is "the fix" for his video.
- Unbenchmarked byte or latency savings, or that `bb6439df` reflects current `main`.
- Definitive negative claims ("he never mentions X") based only on keyword-searching auto-captions.

---

### 5. Challenging Confirmed Facts (F1–F7)
`[needs more evidence: verify F1 on the installed daemon revision if kept beyond a caption fix, and verify F7 against actual audio]`

- **F1 (partially overstated):** The site's caption is indeed wrong, but asserting what the log line "usually means" in the incident from Tailscale `main` without checking the installed daemon version is an inference. Also, gVisor's `Forwarder.HandlePacket` declines packets not only for non-SYN packets (e.g., full in-flight limits/duplicate handling), and `connsInFlightByClient` specifically tracks connection-attempt accounting. Keep F1 scoped to: the log shows a packet declined by the TCP forwarder, not a dropped active session.
- **F2 (overstated against the diagram):** `PkarrPublisher` in iroh 1.7.0 does default to `AddrFilter::relay_only()` (confirmed in docs.rs), so Pkarr alone does not publish candidate IPs by default. However, Layer A in the diagram also includes mDNS, which *does* yield local candidate addresses—so calling the entire diagram's output "wrong by default" overstates it; the fix is to distinguish mDNS output from default Pkarr output.
- **F4 (slightly imprecise):** "Tabs cannot hole-punch" is not merely "too broad"—it is false as a general statement because browser tabs *can* UDP hole-punch via WebRTC ICE (and community packages like `iroh-webrtc-transport` already exist). Conversely, official iroh WASM builds relay over WebSockets (TCP), which reintroduces TCP head-of-line blocking—a nuance F4 omits.
- **F5 (weakly evidenced mechanism, right conclusion):** `iroh-gossip` truly has no persistence or offline replay (HyParView/PlumTree is live broadcast only), but `Lagged` signals a slow *local* consumer overflowing its channel buffer, not absent network history. Cite protocol design, not a keyword search + `Lagged`.
- **F7 (methodology gap):** Auto-generated YouTube captions routinely mangle technical terms (`mDNS`, `iroh`, `QUIC`), so keyword-searching auto-captions over 51 minutes cannot confirm absence or support verbatim quotes. Verify against the actual audio.
- **F3 and F6:** No challenge; F3 matches public `noq`/iroh docs (multipath QUIC + QNT, relays as first-class paths).

---

### 6. Remaining Dissent (Publication Blockers)
`[satisfied-conditional: resolve the four blockers below before publishing]`

I would still block publication over four items:
1. **Unverified quotes or absence claims from auto-captions in Field Note 02 (F7/P9):** Publishing attributed statements about a named maintainer without checking the audio is an accuracy and fairness blocker.
2. **Unclosed security contradictions in P4–P6:** Specifically, unresolved short-lived cert renewal (A2), unsigned/unbounded revocation-log withholding, and unaddressed `iroh-gossip` revocation must either receive the minimal fixes in §2 or be explicitly flagged as open questions.
3. **Cross-page factual drift surviving P1–P3 and P7:** `index.html` §1 and Deep Dive 01 §2 must drop "changed address four times in one second" (A1), and `index.html` §4 must drop "workspace that was going to be deleted anyway" (P7).
4. **Roadmap/Field Note split-brain (P8 vs. P9):** Deep Dive 03 cannot keep LAN mDNS as PR 2 while Field Note 02 acknowledges Theo's actual pain is single-hub fan-in and a peer leader; align both pages before publishing.

### Synthesis

All five seats replied. The direction of P1-P11 was accepted, with substantial amendments to the trust design and the roadmap. Codex, Claude and Gemini (`agy`) still returned `needs more evidence` markers, so this round did not reach formal closure. Those items are carried below as pre-publication checks or open questions.

**Moderator checks after round 2**

- **Terminal window floor.** Claude's challenge to F6 is confirmed in `OutputProtocol.ts` at bb6439df. The window never shrinks below 64 KiB, which takes about 520 ms to drain at 1 Mbit/s. The 60 ms figure is a tuning target that cannot hold on slow links.
- **`Lagged`.** Claude and Gemini are right. It means a local reader fell behind its own channel. It is not evidence about missed messages while offline, so F5 should not cite it. No replay feature was found, which is weaker than proof that none exists.
- **netstack log line.** Codex is right that gVisor's forwarder also declines packets that fail parsing or checksum checks. Gemini's statement that it declines on in-flight limits or duplicates is wrong for the source checked: those paths return `true`. The safe wording is that a packet was declined by the TCP forwarder, which does not show a dropped session.
- **F2 scope.** The relay-only default applies to the Pkarr publisher. mDNS can still supply local addresses, so only the WAN part of the diagram needs correcting.
- **Not checked:** the installed Tailscale revision, the video's audio, the current t3code `main`, and Gemini's reference to community WebRTC transports for iroh.

## Consensus decisions

- **Causes were not isolated.** Rewrite Field Note 01, its title, the overview bullets and the essay summaries accordingly. Describe endpoint selection changes, not address changes. Correct the netstack caption. Present the symlink fault as a separate DNS defect.
- **Add an Inferred label.** Apply it to causal claims and to the audit's impact column.
- **Correct the technical claims.** Pkarr publishes only relay addresses by default in iroh 1.7.0; browsers can use iroh through a relay; iroh adds multipath to QUIC; inner TCP under WireGuard keeps its addresses; peer probes run concurrently; the 60 ms queue figure is a target with a 64 KiB floor beneath it.
- **Repair enrollment.** An offline root certifies owner-held enroller devices, which cannot create further enrollers. Tokens belong to one enroller, and the owner confirms the new device's key fingerprint. State who handles renewals.
- **Separate membership from presence.** Use a signed membership list with an expiry, apart from per-node digests. An expired list means membership is unknown.
- **Replace anchor election with an owner-ordered list.** Clients remember the newest head they have seen and show how old a copy is.
- **Restate the MicroVM boundary.** The guest can leak its workspace, misuse permitted requests and propose malicious changes. The host treats guest files and `.git` as hostile.
- **Reorder the roadmap.** Start with a wire baseline and persisted catch-up state, then a design for connecting a client to one hub. LAN discovery becomes optional. Iroh, encrypted anchors and sandboxing become design proposals. Drop the no-op seams.
- **Rewrite Field Note 02 around what Theo Browne says.** Cover settings drift, many connections from a phone and the peer leader idea, with timestamps. Label LAN discovery, iroh and encrypted anchors as our own ideas. Check any direct quote against the audio.
- **Remove the idle traffic target until it is measured.** Consolidate repeated caveats, but keep a short one beside any claim that would mislead without it.
- **List as open questions:** data-key distribution and rotation, first-contact freshness, withheld revocations, a stolen or expired enroller, conflicting histories after a restore, and recovery after losing the root.

## Preserved dissents

- **When to add standby.** Codex would prototype hub fan-in before standby. Gemini warns that standby logic could be thrown away if a hub arrives. Claude, Copilot and DeepSeek keep standby in the first step.
- **Where hub fan-in belongs.** DeepSeek would keep PRs 1 and 2 ahead of it and fold it into the anchor work. The other four place it ahead of LAN discovery.
- **One role or two.** Copilot wants a single hub design covering connections, metadata and capsules. Codex and Claude want the leader and the encrypted anchor kept distinct because they carry different privileges.
- **Approval by two devices.** DeepSeek proposes that two enrollers approve each new device. No other seat supported this, and it excludes fleets with one trusted device.
- **Field Note 02's future.** In Round 1, Gemini suggested cutting it if it did not engage with the video. All seats accepted a rewrite in Round 2, on differing conditions.
