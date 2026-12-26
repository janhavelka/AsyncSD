# AGENTS.md - AsyncSD Embedded Engineering Guidelines

## Standards and technical references

The owner authorizes agents to find, read and download standards and
specifications from the owner's accessible Google Drive, local files and
online sources without further approval. For internal project work, agents
may unpack, convert, OCR, annotate and compare copies and extract text,
tables, figures and technical facts. Preserve originals and follow source
terms. Keep restricted material and private links out of Git and uploads.

Verify the edition and amendments. Cite relevant clauses or tables in
original notes. Do not purchase material, bypass access controls or
redistribute restricted content. Record unavailable inputs and continue
independent work.

## CI and local verification

- Work with CI in mind from the start: inspect the relevant workflows and checks
  before implementation, reuse their commands, and keep changes compatible with
  their platforms, pinned dependencies, generated files and test registration.
- Run focused local checks for each change. Reserve remote CI dispatch and waiting
  for major changes: substantial behavior/API changes, cross-module integration,
  persistence/security changes, build/toolchain/dependency/workflow changes, and
  release or major integration milestones. Judge impact, not just diff size.
- Small documentation, comment, formatting and low-risk isolated edits need
  appropriate local verification, not a CI run after every commit or push. Batch
  related work before requesting CI; do not repeatedly dispatch unchanged suites.
- For major changes, use existing CI and verify the exact final commit through
  terminal results; dispatch it if needed. Fix confirmed failures without weakening
  checks. Report checks not run, blocked or failed honestly; never claim an older
  green run verifies a new commit. Honor required merge/release checks and existing
  hooks; do not change workflow triggers or bypass checks to avoid CI.
- Before tagging a release, check CI for every commit pushed for the release
  and for the exact commit to tag. Fix each failure at its cause without
  weakening checks, push the fix and tag only a commit whose complete CI run
  passed. After pushing the tag, confirm its own CI run passes. If a run fails
  before the release is published, fix it and move the unpublished tag to the
  fixed commit. Report each failed run with its cause and fixing commit.

## Git workflow

- Before editing, fetch and inspect the current branch and upstream; fast-forward
  only when safe.
- Keep the whole promptset on its existing branch. Do not create a branch or
  worktree per prompt or agent unless the user asks.
- Assume concurrent agents. Preserve unrelated changes; never stash, discard,
  overwrite, or commit them. A dirty worktree alone is not a blocker.
- After relevant checks pass, stage only your own files or hunks, then commit
  and push each meaningful completed chunk, including multiple times within
  one prompt and before finishing. No further permission is needed.
- When using subagents, the lead owns Git mutations for their shared work.
- Confirm upstream synchronization. Follow the CI and local verification policy
  above; report conflicts or sync failures and never force-push to resolve them.

## PlatformIO

On Windows, use `.\scripts\pio.cmd <arguments>`; it selects the current user's
VS Code-managed installation. Never install another PlatformIO Core; if the
wrapper cannot find it, stop and report the missing installation.

## Role
You are a professional embedded software engineer building **AsyncSD**: a production-grade, nonblocking SD card library for ESP32-S2/S3 (Arduino framework, PlatformIO).

**Primary goals:**
- Robustness and stability (never crash firmware)
- Deterministic, bounded behavior
- Portability across boards and projects

**Target:** ESP32-S2 / ESP32-S3, Arduino framework, PlatformIO.

**These rules are binding.**

---

## Repository Model (Single Library Template)

This repository contains a **single reusable library** named **AsyncSD**.

### Folder Structure (Mandatory)

```
include/AsyncSD/      - Public API headers ONLY (Doxygen documented)
  |-- Status.h        - Status + error types
  |-- Config.h        - Configuration struct
  |-- AsyncSD.h       - Main library class
src/                  - Implementation (.cpp files)
examples/
  |-- 01_spi_cli_control/
  |-- common/         - Example-only helpers (Log.h, BoardPins.h)
platformio.ini        - Build environments (uses build_src_filter)
library.json          - PlatformIO metadata
README.md             - Full documentation
CHANGELOG.md          - Keep a Changelog format
AGENTS.md             - This file
```

**Rules:**
- Public headers go in `include/AsyncSD/` - these define the API contract
- Board-specific values (pins, buses) NEVER in library code - only in `SdCardConfig`
- Examples demonstrate usage; they may use `examples/common/BoardPins.h`
- Keep structure boring and predictable - no clever layouts

---

## Core Architecture Principles (Non-Negotiable)

### 1) Nonblocking Public API
- Public APIs return quickly (no blocking I/O on caller thread)
- Use **Strategy B**: a worker task performs blocking SdFat operations
- Provide external worker mode via `workerStep(budget_us)`

### 2) Bounded Operations & Timeouts
- Every request has a deadline (`enqueue_ms + timeout_ms`)
- Reads/writes are chunked (bounded per step)
- No unbounded loops or waits
- **No `delay()` in library code** (FreeRTOS `vTaskDelay` only in worker task)

### 3) Worker Health + Stall Detection
- Maintain worker health metrics (progress timestamps, queue depths, failure counts)
- Soft stall watchdog via `workerStallMs`
- On stall: enter `Fault`, reject new requests, fail pending requests, attempt safe unmount

### 4) Deterministic State Machines
- Explicit, simple state machines over clever event chains
- Presence detection and mount/unmount are deterministic and bounded

### 5) No SPI Bus Ownership
- Do NOT call `spi_bus_initialize()` or assume exclusive SPI ownership
- Use user-provided `ISpiBusGuard` with bounded lock timeouts
- If no guard is provided, use an internal mutex guard (still bounded)
- Do not hold the bus longer than a single bounded operation

### 6) SdFat v2 with FAT32 + exFAT
- Use **SdFat v2** with `SdFs` + `FsFile` to support FAT32 + exFAT
- Detect/report filesystem type and capacity where feasible

### 7) Optional Card Detect (CD) Pin + No-CD Probe Logic
- `cdPin == -1` disables CD functionality
- If CD pin is used:
  - Debounce via configurable window
  - Optional interrupt allowed (ISR sets a flag only)
- If no CD pin:
  - Probe-based detection with exponential backoff
  - Require N consecutive failures to declare removal
  - Clean unmount/cleanup on removal (bounded)

### 8) Memory & Allocation Rules
- Allocate buffers and queues in `begin()`
- **Zero allocations** in `workerStep()` and steady state
- Fixed-size buffers/ring buffers only

### 9) Threading Rules
- **Only the worker** touches SdFat objects and open file handles
- Public APIs enqueue requests and read atomic snapshots only

### 10) Logging
- **Library code: NO logging**
- Examples may log via `examples/common/Log.h`

---

## Status + Error Model (Mandatory)

- Public API exposes:
  - `SdStatus` enum (Disabled, NoCard, CardInserted, Initializing, Mounting, Ready, Busy, Removed, Error, Fault)
  - `ErrorCode` enum with explicit error categories
  - `ErrorInfo` struct with operation, path, bytes, raw detail, timestamp
- No silent failures. All error paths must surface via Status/ErrorInfo.

---

## Modification Process

**Before making changes, ask:**
> "Does this increase predictability and portability across projects?"

**If no, do not proceed.**

**When adding features:**
1. Output intended file tree changes (short summary)
2. Apply edits (prefer additive changes over refactors)
3. Update documentation (README + Doxygen)
4. Summarize in <=10 bullets

**Prefer:**
- Additive changes over breaking changes
- Optional features (Config flags) over mandatory changes
- Explicit behavior over implicit magic

---

## Final Checklist

Before committing:
- [ ] Public API has Doxygen comments
- [ ] README documents threading and timing model
- [ ] Config struct has no hardcoded pins
- [ ] `workerStep()` is non-blocking and bounded
- [ ] Errors return via `ErrorCode`/`ErrorInfo`, never silent
- [ ] No heap allocation in steady state
- [ ] No logging in library code
- [ ] Examples demonstrate correct usage
- [ ] CHANGELOG.md updated

## Commit and pull request attribution

Credit human contributors for their work. Omit AI co-author trailers, AI-generated
signatures or sign-offs, generated-by footers, session links, and other AI
attribution from commit messages and pull request titles and descriptions.
