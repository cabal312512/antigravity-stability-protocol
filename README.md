<div align="center">

# Antigravity Session Stability & Anti-Hang Protocol

**A drop-in, 37-line standing instruction that eliminates `Working` upload stalls, `wsasend` TCP resets, and 10-minute `unexpected EOF` hangs in Antigravity sessions over proxy/TUN links.**

[![Protocol](https://img.shields.io/badge/Standing%20Rules-37%20Lines%20Zero--Bloat-0f766e?style=for-the-badge)](./ANTIGRAVITY_STABILITY_RULES.md)
[![Evidence](https://img.shields.io/badge/Backed%20By-3%20Verified%20Log%20Forensics-2563eb?style=for-the-badge)](./INCIDENT_EVIDENCE.md)
[![Target](https://img.shields.io/badge/Target-Antigravity%20IDE%20%7C%20CLI%20%7C%20App-7c3aed?style=for-the-badge)](./ANTIGRAVITY_STABILITY_RULES.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-d97706?style=for-the-badge)](./LICENSE)

*Empirically derived from real client/language-server crash logs — universal across coding, visual iteration, research, and long-horizon workflows.*

</div>

---

## Why Sessions Hang (And Why Waiting Never Helps)

When running Antigravity over a local proxy or Fake-IP TUN interface (e.g., Clash / mihomo / Sing-box) to `/v1internal:streamGenerateContent?alt=sse`, sessions do **not** hang because server-side prompt caching missed—logs show crashes happening even at **98%–99.5% cache hit**.

Instead, log forensics ([`INCIDENT_EVIDENCE.md`](./INCIDENT_EVIDENCE.md)) pinpointed **three distinct transport failure modes**:

| Failure Mode | UI Symptom | Observed Log Signature | Root Cause | Protocol Countermeasure |
| :--- | :--- | :--- | :--- | :--- |
| **1. Multi-MB Upload Stall** | Stuck on `Working` (never enters `Thinking`) | `wsasend: An existing connection was forcibly closed by the remote host` | Server cache doesn't reduce client upload bytes; embedded base64 images/PDFs re-upload on every `POST` | Keep binary media out of the main thread (delegate to subagents or local scripts); early `/compact` |
| **2. Oversized Single-Turn Stream** | Stuck in `Thinking` / pre-tool spinner for ~10 min | `stream reading error: unexpected EOF` / `stream idle timeout (10m0s)` | Large `write_file` / inline script arguments hold SSE open for minutes until middlebox drop | Cap **combined per-turn output** at ~150–200 lines; write 1 idempotent numbered part file per turn |
| **3. Heavy-Context Visual Pause** | Tiny output (~210 tokens), then 10 min freeze | `235K` context + new PNG read → `10m 14s` → `unexpected EOF` | Long silent visual-reasoning pause over TUN causes silent half-open drop | Stop pulling new media past `>3–5` images or heavy threads; prompt `/compact` proactively |

```mermaid
flowchart TD
    S["Antigravity Turn over Proxy / TUN"] --> U{"Upstream HTTP POST<br/>(Full Serialized History)"}
    U -- "Multi-MB Base64 Media<br/>(Images / PDFs in Main Thread)" --> E1["wsasend TCP Reset<br/>Stuck on Working (No Thinking)"]
    U -- "Lean Text History<br/>(Media Isolated in Subagents)" --> D{"Downstream SSE Stream<br/>(streamGenerateContent)"}
    D -- "Massive Single-Turn Write<br/>or >150K Visual Thinking Pause" --> E2["Half-Open Idle Drop<br/>10m0s Timeout -> unexpected EOF"]
    D -- "Combined Turn <= 150-200 Lines<br/>Idempotent Part Files + Early /compact" --> OK["Fast 15-45s Completion<br/>Zero Hangs & Resumable"]
```

---

## Network vs. Client: Is an Unstable VPN the Root Cause?

**It is a two-factor resonance—your VPN/proxy is typically the biggest trigger/amplifier, while Antigravity's request pattern creates the fragile window:**

- **What your proxy / TUN causes (the amplifier):** Routing multi-MB `POST` uploads and silent SSE streams through a local Fake-IP TUN (`198.18.0.0/15`), relay nodes, or congested exits magnifies packet loss, MTU fragmentation, and aggressive NAT idle cleanup (30–60s without traffic dropped silently with no TCP RST/FIN → client waits the full `10m0s` timeout).
- **What happens even without a VPN (the structural window):** Public `google.dev` reports show direct-connection users also hit `unexpected EOF` on max-effort reasoning (`XHigh`) or huge single-turn writes, and stateless `POST` re-uploading of embedded images/PDFs makes every turn progressively heavier regardless of link quality.

### Recommended Network-Side Fixes (Pair With This Protocol)
1. **Pin `*.googleapis.com` to one stable manual node — disable auto-failover / auto-speedtest switching:** Switching proxy nodes mid-turn instantly severs open SSE streams into silent half-open hangs.
2. **Bypass TUN for local loopback (`127.0.0.1`, `localhost`):** Prevents virtual routing interference with Antigravity's local Language Server IPC.
3. **Optimize for TCP long-connection stability over peak speed:** A 500 Mbps node that reaps idle sockets every 45s will still hang Antigravity. If `wsasend` resets persist on TUN mode, compare against an explicit HTTP/SOCKS5 system proxy.

Pairing a stable pinned node with this 37-line protocol (shrinking uploads from ~10 MB to ~10 KB and turns from minutes to 15–45s) eliminates both halves of the failure mode.

---

## Quick Start

### Option A — Global Standing Rule (Recommended)
Place [`ANTIGRAVITY_STABILITY_RULES.md`](./ANTIGRAVITY_STABILITY_RULES.md) in your Antigravity **global rules** (or workspace `.agents/rules/` / project instructions) so every new conversation inherits it automatically.

### Option B — Per-Session Paste / Attach
Paste or attach [`ANTIGRAVITY_STABILITY_RULES.md`](./ANTIGRAVITY_STABILITY_RULES.md) at the start of any session. Its top `Standing Instruction` ensures the agent applies all rules **silently** without commenting on the protocol unless you explicitly ask.

> **Note on Mid-Session Attachment:** Loading these rules into an already media-heavy thread does not purge images/PDFs already embedded in earlier turns—run `/compact` or open a fresh session if you already hit `>3–5` embedded images.

---

## Design Philosophy: Stability Without Rigidity

- **Universal, not task-crippling:** Isolating raw images/PDFs in a subagent cuts upload bloat by **~1,000×** (~10 MB base64 vs. ~10 KB text). Subagents are **not** artificially throttled to tiny line caps—they can return full structured text diagnostics/extractions freely (and write huge multi-page extractions to a file + summary).
- **Idempotent recovery:** Splitting large files into numbered part files (`part1`, `part2`, … with `Overwrite: true`) plus a 1-command assembly script guarantees a transient network drop never causes duplicate-append corruption.
- **Zero-bloat standing overhead:** Only **37 lines**, keeping permanent context cost near zero so it never dilutes task instructions.

---

## Repository Structure

```text
antigravity-stability-protocol/
├── ANTIGRAVITY_STABILITY_RULES.md   # Drop-in 37-line standing stability protocol
├── INCIDENT_EVIDENCE.md             # Anonymized log forensics, byte math & public corroboration
├── README.md                        # Overview, failure-mode matrix & quick start
└── LICENSE                          # MIT License
```
