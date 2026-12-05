# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]



### Changed

- Stop recompiling the Arduino framework on every PlatformIO build:
  `generate_version.py` also runs as a `post:` script and adds the build time
  and commit to project sources only. Without the `post:` entry it warns and
  keeps the old global defines.
- Unified author, copyright and contact metadata: THYMOS Solution s.r.o., Jan Havelka, info@thymos.cz.
- Added `CLAUDE.md` to load the shared project instructions from `AGENTS.md`.
- Clarified agent ownership, one branch per promptset, and automatic commit/push of verified work chunks.

## [1.4.0] - 2026-05-29

### Added
- Added public `PresenceInfo` snapshots via `presenceInfo()` and `RequestResult::presenceInfo` so applications can read debounced CD-pin state without bypassing AsyncSD presence logic
- Added `requestInfo(bool includeUsage, ...)` so applications can refresh card/capacity metadata without running the potentially slow FAT used/free scan on every status refresh
- Added worker-side request timing and queue metadata to `RequestResult` for downstream slow-operation attribution
- Doxygen configuration for generated API documentation.
- README instructions for local API documentation generation.
- `ErrorCode`/`SdStatus` helper aliases plus `RequestResult::ok()` and
  `ErrorInfo::ok()` convenience accessors.
- CLI `version` and `config` diagnostics for build metadata and runtime settings.

### Changed
- Improved `examples/01_spi_cli_control` with a nonblocking status LED that reflects mount progress and ready/error states
- Extended the CLI `status` and `info` output to report CD pin configuration, raw level, and debounced logical presence when CD is configured
- Repository/homepage metadata and changelog compare links now point at the
  maintained GitHub repository instead of placeholder URLs.

## [1.3.0] - 2026-03-01

### Changed
- Aligned `examples/01_spi_cli_control` and shared log output with the unified CLI/help/reporting scheme used across repositories.

### Fixed
- Improved console readability by refining color emphasis to key status information only.

## [1.2.1] - 2026-02-24

### Fixed
- Fixed `collectSdInfo()` usage scan WDT guard to re-enable core WDT only when `disableCore*WDT()` confirms the IDLE task was previously subscribed, preventing unintended re-subscribe and repeated TWDT triggers on ESP-IDF 5.x configurations with `idle_core_mask = 0`
- Fixed cross-version compatibility of the same WDT guard by handling both `bool` (Arduino-ESP32 v3.x / IDF5) and `void` (Arduino-ESP32 v2.x / IDF4) `disableCore*WDT()` return signatures without changing older-core behavior

## [1.2.0] - 2026-02-22

### Fixed
- **Critical:** Fixed result queue slot overwrite when `getResult()` creates holes — `enqueueResult()` now scans for an empty slot instead of blindly using `resTail`, preventing data loss
- **Important:** Fixed fragile request ID return pattern — `enqueueInternal()` now returns the assigned `RequestId` directly instead of callers reading `nextRequestId - 1` outside the critical section
- **Important:** Fixed unbounded `ListDir` loop — directory iteration now checks deadline and budget on each entry, preventing worker stall on large directories
- Fixed `failAllPending()` reading stale path pointers — copied `Request` path pointers are nulled before passing to `enqueueResult()` to avoid reference to reused slot memory
- Fixed `requestInfo()` `freeClusterCount()` scan ignoring deadline — now checks deadline before starting the expensive FAT table scan
- Fixed FAT32 4 GiB file-size check running on every write chunk — moved to first-chunk-only (seek phase) for correctness and efficiency

### Changed
- `performMount()` now uses `Initializing` → `Mounting` status progression: `Initializing` during SPI/card init, `Mounting` during filesystem verification
- Card removal detection (CD pin and no-CD probe) now sets `SdStatus::Removed` before auto-unmount, implementing the documented status enum value
- `enqueueInternal()` captures assigned ID inside the critical section via `const RequestId assignedId = req.id` for safe return

### Added
- New test file `test_queue_safety.cpp` with 4 regression tests: result queue overwrite, pop-after-get, request ID correctness, and ListDir budget bounds

## [1.1.2] - 2026-02-19

### Fixed
- Fixed Task Watchdog Timer crash during `requestInfo()` on large FAT32 cards: `freeClusterCount()` scans the entire FAT table in a tight loop, starving the IDLE task — now temporarily disables core WDT around the scan

### Earlier development work

Includes earlier development work that had no separate published release.

#### Added
- Added `requestListDir(path, entries, maxEntries, cb, user)` async directory listing API
- Added `DirEntry` struct (name, size, isDir) and `ListDir` to `RequestType`/`Operation` enums
- Added CLI commands: `ls [path]`, `touch <path>`, `cat <path> [maxlen]`
- Added `errorCodeToStr()` and `requestTypeToStr()` helpers to CLI example
- Added named error codes and detail field to CLI result output

#### Changed
- `performMount()` now forces unmount-then-remount when already mounted, enabling clean re-initialization after card re-insertion
- Info request error detail now uses packed `(sdErrorData << 8) | sdErrorCode` for richer diagnostics

#### Fixed
- Fixed `FsFile::open()` flag truncation on ESP32: `toSdFatFlags()` returned `uint8_t` but ESP32 fcntl flags (`O_CREAT=0x200`, `O_TRUNC=0x400`, `O_EXCL=0x800`) exceed 8 bits — changed to `int`
- Fixed `FsFile::open()` using static `FsVolume::m_cwv` pointer (2-arg form) which was not reliably set — changed all 5 call sites to explicit 3-arg `open(volume, path, flags)` form
- Fixed `requestListDir()` returning 0 entries: `bytesDone` was captured before the switch statement but `ListDir` case wrote count to `req.processed` without updating `bytesDone`
- Fixed stale `FsInfo`/`CardInfo` displayed after card ejection: Info handler was caching `buildFsInfo()` results even on I/O error; now clears caches on failure
- Fixed stale cached info persisting between probe failures: `FsInfo`/`CardInfo` now cleared immediately on first I/O or probe failure, not only after unmount
- Fixed `mkdir` failing on already-existing directories: now checks existence before attempting create

## [1.1.0] - 2026-02-11

### Added
- Added `requestRename(fromPath, toPath, mode)` async API with `RenameMode` destination policy
- Added `RequestType::Rename` and `Operation::Rename`
- Added `ErrorCode::NotFound` and `ErrorCode::AlreadyExists` for path-existence failures
- Added CLI example support for `rename` command in `01_spi_cli_control`
- Added native host test coverage for rename request flows, queue saturation, timeout behavior, result overflow telemetry, and reinit lifecycle

### Changed
- Hardened `begin()` validation/sanitization for path bounds, worker stack sizing, and backoff thresholds
- Worker task entry now runs from internal state/config only (no `SdCardManager*` dereference from task loop)
- Extended internal request path storage to hold bounded source/destination paths for two-path operations
- Rename worker flow now uses explicit source/destination existence checks and replace-if-exists behavior
- Clamped configuration time windows to a signed-safe range to prevent immediate timeout/stall behavior on extreme values
- Updated native test configuration to build library + stubs only (`src/**` and `test/stubs/**`)

### Fixed
- Fixed potential use-after-free when the manager object is destroyed while the worker task is still running
- Fixed stale runtime state across repeated `begin()`/`end()` cycles (queue indices, CD flags, pending automount/unmount, and task state)
- Fixed stale `lastErrorInfo.path` pointer lifetime across teardown by clearing path before buffer free
- Fixed unbounded path normalization scans by using bounded string handling
- Fixed request counter/result counter underflow guards to prevent queue corruption on unexpected state drift
- Fixed unsupported-filesystem mount cleanup to respect SPI bus locking during transport shutdown
- Fixed `requestWriteCopy()` pre-begin/callback-context validation paths to return deterministic errors
- Fixed `requestRead()` to reject `APPEND_OFFSET` as invalid input
- Fixed rename error mapping to surface deterministic `NotFound`/`AlreadyExists` outcomes
- Fixed rename same-path handling to complete as a no-op success
- Fixed rename filesystem `ENOENT` fallback mapping to `NotFound` for race-safe semantics
- Fixed mount-point path normalization so long prefixed inputs are accepted when stripped paths fit configured limits
- Fixed queue counter drift handling by self-healing request/result queue heads when counters and slots diverge
- Fixed missing filesystem error detail propagation for multiple I/O operations (`open/read/write/sync/mkdir/remove/stat`)

### Earlier development work

Includes earlier development work that had no separate published release.

#### Added
- AsyncSD nonblocking SD card manager with worker task or external worker step
- SdFat v2 (`SdFs` + `FsFile`) support for FAT32 + exFAT
- SPI transport with bus guard and SDMMC stub
- CD pin debounce + no-CD probe/backoff logic
- Bounded async request queue and result handling with deadlines and chunked I/O
- Worker health metrics and soft stall watchdog
- Card/filesystem info snapshots (capacity/usage and raw registers)
- Bounded write-copy pool (`requestWriteCopy`)
- CLI example (`01_spi_cli_control`)
- Host tests for debounce/backoff and robustness helpers

#### Changed
- Worker callbacks disabled by default (optional via `enableWorkerCallbacks`)
- Shutdown timeout faults and safe-leaks resources (no task kill)
- Result queue overflow increments dropped counter and records `ResultEnqueue`
- `begin()` uses nothrow allocations and fails gracefully on OOM

#### Removed
- Compile-only examples

[Unreleased]: https://github.com/janhavelka/AsyncSD/compare/v1.4.0...HEAD
[1.4.0]: https://github.com/janhavelka/AsyncSD/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/janhavelka/AsyncSD/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/janhavelka/AsyncSD/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/janhavelka/AsyncSD/compare/v1.1.2...v1.2.0
[1.1.2]: https://github.com/janhavelka/AsyncSD/compare/v1.1.0...v1.1.2
[1.1.0]: https://github.com/janhavelka/AsyncSD/releases/tag/v1.1.0
