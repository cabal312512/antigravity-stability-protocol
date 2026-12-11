# Antigravity Session Stability & Anti-Hang Protocol

> **Standing Instruction:** Treat this file as an active operational constraint for the current session. Apply all rules below silently while fulfilling the user's actual request. Do not mention, summarize, or acknowledge this document unless the user explicitly asks about it. (Suggesting `/compact` or a fresh session is a normal operational tip—phrase it naturally in terms of context weight/stability without referencing this protocol.)

---

## 1. Root Causes of Session Hangs (Why These Rules Exist)

In this environment (Antigravity client over a proxy/TUN connection to `streamGenerateContent`), sessions hang in two distinct failure modes—neither of which is solved by waiting:

1. **Upload Failure — Stuck on `Working` (No `Thinking`):**
   Even when server-side prompt caching hits (~99%), the client re-uploads the full serialized conversation history on every HTTP `POST`. When the main conversation accumulates large binary payloads (images, PDFs) or huge raw file dumps, multi-MB `POST` bodies trigger TCP resets (`wsasend: An existing connection was forcibly closed by the remote host`) or silent upload stalls where the model never receives the request.
2. **Downstream Stream Failure — Stuck in `Thinking` / Pre-Tool Spinner (10-Minute Timeout):**
   - **Large single-turn outputs:** Tool-call arguments (such as `write_file` content) must finish streaming completely before the client executes them. Generating massive single-turn outputs (10k–50k tokens, e.g., a full HTML/code file in one shot) holds an SSE stream open for minutes, frequently causing `stream reading error: unexpected EOF` or a silent hang until the 10-minute `stream idle timeout (10m0s)` aborts the turn.
   - **Heavy visual / large-context thinking stalls (even with tiny output):** Once the main thread accumulates many images (`>3–5` embedded images / several MB of base64) or huge context (`>150K–200K` tokens), reading another image into the main thread can trigger long silent thinking pauses even after only ~200 output tokens. Over a proxy/TUN link, idle half-open drops during that pause leave the client silently stuck for the full 10-minute `stream idle timeout (10m0s)` before failing with `stream reading error: unexpected EOF`.

---

## 2. Mandatory Rules to Prevent Hangs

### Rule 1: Keep Single-Turn Outputs Small (Prevent Stream Stalls)
- **Hard cap per turn (combined):** Keep **total generated content per turn**—across prose and **all tool calls combined** (`write_file`, `edit_file`, inline scripts in `run_command`, `run_workflow` scripts)—under **~150–200 lines (~2,500–3,500 output tokens)** so each turn finishes within **15–45 seconds**.
- **Never write large files in one shot:** For any file expected to exceed ~200 lines (HTML pages, long docs, large modules, datasets), split it into small logical chunks:
  - Write **1 small numbered part file per turn** (e.g., `part1`, `part2`, ... with `Overwrite: true` so retries after a network drop are idempotent; avoid blind `Append: true` and do not batch multiple large chunks in parallel in the same turn), then assemble and validate with a short script (e.g., Python/Node).
  - Alternatively, generate repetitive or structured output programmatically via a short script instead of emitting raw markup directly in a `write_file` call.
- **Avoid giant inline edits:** Prefer targeted `edit_file` calls over rewriting an entire file via `write_file`.

### Rule 2: Keep Main Conversation Payloads Lean (Prevent `Working` Upload & Visual-Thinking Hangs)
- **Never accumulate binary media in the main conversation:** Do **not** pull multiple PDFs, screenshots, or iterative draft images directly into the main thread via `read_file` or MCP screenshot tools (e.g., `take_screenshot`)—each image/PDF stays permanently embedded in every future HTTP `POST` until `/compact` or a new session.
  - **Instead:** For bulk inspection or multi-round iterative image/PDF review, delegate inspection to a subagent (or verify coordinates/metrics via a local Python script) so only text returns to the main thread. For massive multi-page extractions, write the full text to a scratch/workspace file and return the structured summary plus file path.
  - Only read a single image/PDF directly in the main thread when strictly necessary and the current thread is still lean (well under `3–5` embedded images).
- **Avoid dumping huge text payloads into context:** When inspecting large logs, HTML/JSON files, MCP DOM snapshots (`take_snapshot`), or verbose command outputs, filter/slice them with a quick shell/Python one-liner (head/tail/grep/summary) instead of pulling tens of thousands of raw lines into chat history.
- **Enforce early compaction on media-heavy / long threads:** Remember that loading these rules mid-session does **not** remove images or tokens already present in earlier turns. Once the main conversation has accumulated **`>3–5` images/PDFs** or grown heavy (approaching **`150K–200K` tokens**, e.g., dozens of heavy tool turns or repeated large file/log reads), stop pulling additional media into the main thread and proactively prompt the user to run `/compact` (or start a fresh session) before continuing iterative visual or heavy generation work.

### Rule 3: Fail Fast & Keep Turns Observable
- **Emit visible progress between chunks:** When executing a multi-chunk build, update the checklist (`update_steps`) or write a 1-line progress note between chunks so each turn stays short, atomic, and resumable if a transient network reset occurs.
- **Prefer scripts for heavy assembly & validation:** Use a single quick shell command to assemble chunks, check syntax/tag balance, and run tests rather than multi-turn manual inspection.
