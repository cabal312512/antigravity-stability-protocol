# Empirical Incident Forensics & Root-Cause Evidence

This document records the anonymized client/language-server log evidence and protocol analysis behind [`ANTIGRAVITY_STABILITY_RULES.md`](./ANTIGRAVITY_STABILITY_RULES.md). All observations come from real production Antigravity sessions running over a Windows Fake-IP TUN proxy (`198.18.0.0/15`) to `/v1internal:streamGenerateContent?alt=sse`, cross-checked against Gemini API streaming specifications and public `google.dev` issue reports.

*(Personal paths, filenames, and conversation IDs have been anonymized; all timestamps, token counts, durations, and error strings are preserved verbatim.)*

---

## Executive Summary: Why Waiting Never Fixes These Hangs

A common misconception is that Antigravity hangs are caused by exceeding a server-side prompt-cache ceiling (e.g., `cache=0` past 328K tokens) or that simply waiting longer lets a large generation finish. **Local logs disproved both assumptions:**
- In all three documented crash patterns, server-side prompt caching remained active (**98%–99.5% cache hit**), and crashes still occurred even after `/compact` reduced context to 31K–95K tokens.
- Instead, hangs divide cleanly into **three empirically distinct failure modes** across the upstream HTTP `POST` path and the downstream SSE response stream.

---

## Incident 1 — Downstream Large Single-Turn Output Timeout (`unexpected EOF` / `10m0s`)

### Observed Timeline
- **Environment:** High-reasoning model tier (`gemini-4-neon-xhigh`), context ~196K–201K tokens (cache hit >98%).
- **Baseline Success (for contrast):** An earlier single-turn 128 KB HTML write (`output_tokens = 52,245`) took **6m 07s** end-to-end before `write_file` could flush to disk; a smaller chunk (`output_tokens = 13,811`) took **1m 20s**.
- **Repeated Failure Sequence:** When attempting a larger single-turn HTML rewrite via `write_file`:
  - `23:08:02 → 23:19:07` (**11m 05s**): `stream reading error: unexpected EOF` (only ~3,000–5,000 tokens emitted)
  - `23:19:11 → 23:28:40` (**9m 29s**, retry): `stream reading error: unexpected EOF`
  - `23:29:11 → 23:40:58` (**11m 47s**): `stream reading error: unexpected EOF`
  - `23:46`: emitted only `2,136` output tokens, went silent, and hung for the full **`stream idle timeout (10m0s)`**.
- **After `/compact` (down to 31K–95K tokens):** Splitting into a 34.7 KB chunk succeeded in **1m 38s**, while the subsequent chunk still stalled on an open `streamGenerateContent` request.

### Diagnosis
Because tool-call JSON arguments (`write_file` / `edit_file` / inline `run_command` scripts) must finish streaming completely before the client executes the tool, holding a single SSE stream open for multi-minute generations exposes the turn to mid-stream proxy/TUN drops. Keeping **combined single-turn output under ~150–200 lines (~2,500–3,500 tokens, 15–45s)** eliminates this failure mode.

---

## Incident 2 — Upstream Multi-MB `POST` Upload Reset (`Working` Forever, Zero `Thinking`)

### Observed Log Evidence
- **Session State:** Main thread had accumulated **11 high-resolution photos + 2 complete PDFs + 160 turns**.
- **Cache Telemetry:** `cache_read_tokens = 404K / 406K` (**99.5% server-side cache hit**).
- **Exact Error Logged (`01:11:23`, 20 seconds after sending prompt):**
  ```text
  API error (attempt 1): request failed: Post "https://daily-cloudcode-pa.googleapis.com/v1internal:streamGenerateContent?alt=sse": write tcp 198.18.0.1:59703->198.18.0.15:443: wsasend: An existing connection was forcibly closed by the remote host.
  ```
- **Retry Behavior:** Attempt 2 hung silently for **4 minutes** with **0 bytes received** (stuck on `Working`, never entering `Thinking`) until manually canceled (`context canceled by user`). Identical `198.18.0.1 -> 198.18.0.15:443: wsasend: forcibly closed` resets appeared twice earlier (`23:41:27` and `01:03:49`).

### Diagnosis & Byte Math
Gemini's `:streamGenerateContent?alt=sse` endpoint is stateless HTTP `POST`: **server-side implicit prompt caching saves backend prefill compute/billing, NOT client-to-proxy TCP upload bytes.** Every turn re-uploads all embedded base64 media in the conversation history.

| Payload Type in Main Thread | Approximate Wire Size per `POST` | Impact on TUN/Proxy Upload |
| :--- | :---: | :--- |
| 11 high-res photos + 2 PDFs (base64) | **~5–20 MB** | Repeatedly triggers `wsasend` TCP RST / upload stalls |
| Detailed 3,000-char text extraction from a subagent | **~8–12 KB** | **~1,000× smaller** — negligible upload impact |

**Design Implication:** Isolating raw images/PDFs in a subagent eliminates >99.9% of the upload bloat—meaning **there is no need to cripple subagent text replies with artificial line caps**; detailed structured text is cheap, whereas raw binary media in the main thread is lethal.

---

## Incident 3 — Heavy-Visual / Large-Context Silent Thinking Stall (Tiny Output → `10m0s` EOF)

### Observed Log Evidence
- **Session State:** Long iterative visual-editing thread (`cache_read_tokens = 231,998`, `input_tokens = 3,342` → **235K total context**, multiple prior images already embedded in history).
- **Exact Sequence:**
  - `18:35:01`: Main thread called `read_file` on a new draft PNG (`sample_asset_v3.png`).
  - `18:35:02`: Request uploaded successfully and model began reasoning, emitting **`output_tokens = 210`** (only a few lines of visual critique).
  - Downstream SSE stream went silent during deep visual reasoning; the proxy/TUN dropped the half-open connection silently.
  - Client waited **`10m 14s`** until hitting `stream idle timeout (10m0s)` → `stream reading error: unexpected EOF`.

### Diagnosis
Even when upload succeeds and the planned output is tiny, **combining heavy context (>150K–200K tokens) with repeated in-thread image inspection triggers prolonged silent thinking pauses**. Over TUN proxies (Clash/mihomo/Sing-box) that enforce aggressive idle timeouts (often 30–60s without TCP FIN/RST), a half-open drop leaves the client wedged until the full 10-minute idle timeout expires.

---

## Cross-Verification Against Public Ecosystem Reports
- **Public `google.dev` Antigravity Reports:** Independently corroborate `stream reading error: unexpected EOF` on `/v1internal:streamGenerateContent?alt=sse` during long `thought: true` blocks and large file writes, especially over TUN proxies and max-effort reasoning tiers, with `/compact`, smaller incremental writes, and stepping down reasoning effort cited as primary mitigations.
- **Observed Client Truncation Note:** Antigravity's runtime automatically truncates very long `run_command` outputs (saving full output to disk while keeping a ~10–15 KB preview in chat), and caps `read_file` at 800 lines / 46 KB. Filtering/slicing verbose logs and MCP DOM snapshots (`take_snapshot`) still matters because repeated 10–46 KB chunks accumulate quickly across multi-turn sessions.
