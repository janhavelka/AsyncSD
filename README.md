# AsyncSD

AsyncSD is a **nonblocking, bounded SD card library** for **ESP32-S2/S3** using the Arduino framework and PlatformIO. It performs **blocking SdFat operations in a worker task** (or an external worker step), so public APIs return quickly and predictably.

The latest published release is
[v1.4.0](https://github.com/janhavelka/AsyncSD/releases/tag/v1.4.0). Current
development notes belong under [Unreleased](CHANGELOG.md#unreleased); use the
documentation at the release tag when consuming the published version.

**Key features**
- SdFat v2 (`SdFs` + `FsFile`) with **FAT32 + exFAT** support
- Optional **CD pin** with debounce and interrupt flagging
- **No-CD** probe logic with backoff + hysteresis
- **Bounded** async request queue and result handling
- SPI **bus sharing** via user-provided guard

---

## Quickstart (PlatformIO)

```bash
# Build CLI example for ESP32-S3
pio run -e spi_cli_esp32s3

# Upload + monitor
pio run -e spi_cli_esp32s3 -t upload
pio device monitor -e spi_cli_esp32s3
```

## Supported Targets

| Board               | Environment         | Notes               |
| ------------------- | ------------------- | ------------------- |
| ESP32-S3-DevKitC-1  | `spi_cli_esp32s3`   | SPI mode            |
| ESP32-S2-Saola-1    | `spi_cli_esp32s2`   | SPI mode            |

**Note:** SDMMC transport is a stub (returns `Unsupported`) and reserved for future ESP32-S3 support.

## Dependency

AsyncSD depends on **SdFat v2**. PlatformIO installs it automatically via `library.json` / `platformio.ini`.

`platformio.ini` sets:
- `-DSDFAT_FILE_TYPE=3` to enable `SdFs`/`FsFile` (FAT32 + exFAT)

---

## Versioning

`library.json` is the single source of truth. A pre-build script generates:

```
include/AsyncSD/Version.h
```

PlatformIO runs the script as both `pre:` and `post:` extra scripts; the
`post:` run adds the build time and Git commit to project sources only, so
repeat builds reuse the compiled framework.

**Usage:**
```cpp
#include "AsyncSD/Version.h"

Serial.println(AsyncSD::VERSION);
Serial.println(AsyncSD::VERSION_FULL);
```

---

## API Overview

```cpp
#include "AsyncSD/AsyncSD.h"

AsyncSD::SdCardManager sd;

void setup() {
  AsyncSD::SdCardConfig cfg;
  cfg.pinCs = 10;
  cfg.pinMosi = 11;
  cfg.pinMiso = 13;
  cfg.pinSck = 12;
  cfg.cdPin = -1;          // No CD pin
  cfg.autoMount = true;
  cfg.useWorkerTask = true; // default

  sd.begin(cfg);
}

void loop() {
  // Worker runs in background (no-op if worker task enabled)
  sd.poll();

  AsyncSD::RequestResult res;
  while (sd.popResult(&res)) {
    // Handle completed requests
  }
}
```

---

## Threading, Timing, Memory, Ownership

**Threading Model**
- Worker task by default (`useWorkerTask=true`)
- Optional external worker via `workerStep(budget_us)`
- Public APIs are nonblocking and enqueue requests only

**Timing**
- `workerStep()` is bounded by `workerBudgetUs`
- Reads/writes are chunked (`ioChunkBytes`)
- All requests have deadlines

**Resource Ownership**
- SPI pins are provided via `SdCardConfig`
- The library **does not own the SPI bus**
- Use `ISpiBusGuard` to integrate with your bus lock strategy

**Memory**
- Allocation in `begin()` only
- **Zero allocations** during steady-state operation

**Error Handling**
- `ErrorCode` + `ErrorInfo` returned via results and `lastErrorInfo()`
- `PresenceInfo` exposes live CD-pin state via `presenceInfo()` when CD is configured
- No silent failures

**Worker Health**
- `getWorkerHealth()` provides timestamps, queue depths, failure counters, and status snapshots
- Soft stall watchdog: if work is pending and `millis() - lastProgressMs > workerStallMs`,
  the worker enters `Fault`, rejects new requests (`ErrorCode::Fault`), fails pending requests,
  and attempts a safe unmount
- The stall watchdog is **soft**; if SdFat blocks inside an I/O call, the worker can't update
  progress. Managers should treat `lastProgressMs` as the authoritative "liveness" signal.

**Shutdown Behavior**
- `end()` requests the worker to stop and waits up to `shutdownTimeoutMs`
- If the worker does not stop in time, AsyncSD enters `Fault`, rejects new requests, and
  **does not free internal resources** (safe leak > crash)
- If a custom `ISpiBusGuard` is provided, `onWorkerStuckOrKilled()` is invoked on timeout

---

## Config Highlights

```cpp
AsyncSD::SdCardConfig cfg;
cfg.pinCs = 10;
cfg.pinMosi = 11;
cfg.pinMiso = 13;
cfg.pinSck = 12;
cfg.cdPin = -1;                 // disable CD
cfg.autoMount = true;
cfg.requestQueueDepth = 8;
cfg.maxOpenFiles = 4;
cfg.maxPathLength = 96;
cfg.ioChunkBytes = 512;
cfg.workerBudgetUs = 2000;
cfg.workerStallMs = 5000;
cfg.maxCopyWriteBytes = 512;
cfg.copyWriteSlots = 2;
cfg.enableWorkerCallbacks = false;
```

See `include/AsyncSD/Config.h` for full field list and Doxygen notes.

---

## Status + Error Model

**SdStatus** (examples):
- `NoCard`, `CardInserted`, `Mounting`, `Ready`, `Busy`, `Error`, `Fault`

**ErrorCode** (examples):
- `Timeout`, `BusNotAvailable`, `CardInitFailed`, `MountFailed`, `IoError`, `NoSpaceLeft`,
  `InvalidArgument`, `NoMem`, `InvalidContext`, `NotFound`, `AlreadyExists`

**ErrorInfo**
- operation (`Operation` enum)
- path (if available)
- bytes requested / processed
- timestamp (`millis`)

**PresenceInfo**
- CD configured / disabled
- raw CD GPIO level
- debounced logical card-present state

Helper APIs:
- `AsyncSD::ok(ErrorCode)` and `RequestResult::ok()` check success
- `AsyncSD::inProgress(SdStatus)` is true for `Initializing`, `Mounting`, and `Busy`
- `AsyncSD::Ok()` / `AsyncSD::Error(code)` are direct `ErrorCode` aliases for generic code

---

## Card + Filesystem Info

Use `requestInfo()` to refresh card, filesystem, and presence details asynchronously:

```cpp
auto id = sd.requestInfo();
AsyncSD::RequestResult res;
if (sd.getResult(id, &res)) {
  // res.fsInfo, res.cardInfo, and res.presenceInfo contain snapshots
}
```

Use `requestInfo(false)` when a caller only needs card, filesystem type, capacity, and
presence metadata. This skips the FAT used/free scan, which can be slow on large FAT
volumes. Schedule `requestInfo(true)` at a bounded cadence when used/free bytes are
needed.

`cardInfo()`, `fsInfo()`, and `presenceInfo()` return the latest snapshots, including:
- Card type, OCR, CID/CSD/SCR/SDS raw registers
- Filesystem capacity, used/free bytes, cluster geometry
- CD configuration, raw pin level, and debounced logical presence

---

## Presence Detection

**With CD pin**
- Debounced input
- Optional interrupt (ISR sets flag only)
- Set `cdPin = -1` to disable CD support
- `presenceInfo()` reports whether CD is configured, the raw GPIO level, and the debounced
  logical card-present state used by the worker

**Without CD pin**
- Probe-based detection with exponential backoff
- `probeFailThreshold` consecutive failures => removal
- Safe unmount on removal

---

## SPI Bus Sharing

AsyncSD never initializes the SPI bus unless `autoInitSpi=true`.  
Provide a guard to coordinate shared access:

```cpp
class MyGuard : public AsyncSD::ISpiBusGuard {
 public:
  bool lock(uint32_t timeoutMs) override { /* ... */ }
  void unlock() override { /* ... */ }
};
```

If no guard is provided, AsyncSD creates an internal mutex guard.

---

## Async Request/Result API

All operations are **queued** and completed by the worker.

```cpp
auto id = sd.requestOpen("/log.txt",
                         AsyncSD::OpenMode::Write | AsyncSD::OpenMode::Create);

AsyncSD::RequestResult res;
if (sd.getResult(id, &res)) {
  // res.handle contains file handle on success
}
```

**Buffer lifetime:** For `requestRead`/`requestWrite`, the caller must keep the buffer valid until the result is received.

**Safer writes:** `requestWriteCopy()` copies data into a bounded internal pool for transient buffers
(stack data, ISR-produced buffers, etc.). Copy size is limited by `maxCopyWriteBytes` and pool size
by `copyWriteSlots`.

**Renames:** `requestRename(from, to, mode)` performs nonblocking file/directory rename with explicit
destination behavior: `RenameMode::FailIfExists` or `RenameMode::ReplaceIfExists`.

**Append writes:** Use `AsyncSD::APPEND_OFFSET` as the offset to append to the end of a file.
`APPEND_OFFSET` is write-only; `requestRead()` requires a concrete byte offset.

**Result overflow telemetry:** If the result queue overflows, `getDroppedResults()` increments and
`lastErrorInfo()` reports `ResultEnqueue` with `ErrorCode::Busy`.

**Result timing telemetry:** Each `RequestResult` includes worker-side `durationUs`,
`queueWaitMs`, request/result queue depths, backend status, and whether the completion came from
an asynchronous worker path. Applications can use these fields to attribute long SD operations
without blocking their cooperative tick.

**Worker callbacks (disabled by default):** Set `SdCardConfig::enableWorkerCallbacks = true` to
allow worker-context callbacks (`req.callback` or `onResult`). Callbacks must be fast, nonblocking,
and must not call back into AsyncSD APIs or `end()` to avoid deadlocks/UAF.

---

## Examples

| Example                | Description                                |
| ---------------------- | ------------------------------------------ |
| `01_spi_cli_control`   | Interactive CLI with live status LED and CD reporting |

Useful CLI diagnostics: `help`, `version`, `status`, `config`, `health`, and `info`.
`info` enqueues the real card/filesystem information request.

---

## Testing

Host-only tests (debounce/backoff logic, rename flows, and robustness helpers):

```bash
pio test -e native_test
```

---

## Project Structure

```
include/AsyncSD/     # Public headers
  |-- Status.h
  |-- Config.h
  |-- AsyncSD.h
src/                # Implementation
examples/           # Example apps
```

---

## API Documentation

Doxygen configuration is provided in `Doxyfile`. Generate local API docs with:

```bash
doxygen Doxyfile
```

Generated HTML is written under `docs/doxygen/html`.

---

## License

MIT License. See `LICENSE`.
