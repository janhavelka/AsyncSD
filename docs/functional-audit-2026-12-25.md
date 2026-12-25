# AsyncSD functional bug audit

2026-12-25 · [`main` at `1b0aa94fb167`](https://github.com/janhavelka/AsyncSD/commit/1b0aa94fb167a68d650f33a9bda788ccb1a09dff)

**8 confirmed functional bugs.**

## Scope and evidence

SdCardManager lifecycle, request and result queues, worker state, SPI transport and presence policy, read/write accounting, filesystem operation and public API contracts. Reviewed host stubs and rename, queue and robustness tests.

Compiled the snapshot's real AsyncSD.cpp and its Arduino/SdFat test backends with g++ -std=c++17 in an independent work directory. A focused public API probe reproduced short successful writes and reads, destructive alias rename, result FIFO inversion, healthy-card removal after SPI contention, permanent Busy after partial timeout, and lost partial write accounting on CD removal. FAT32 size arithmetic and worker startup/shutdown lifetime were checked statically. Hardware, FreeRTOS scheduling, hosted CI and PlatformIO suites were not exercised.

[`src/AsyncSD.cpp:359-397`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L359-L397) · [`src/AsyncSD.cpp:579-665`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L579-L665) · [`src/AsyncSD.cpp:925-1051`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L925-L1051) · [`src/AsyncSD.cpp:1197-1307`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L1197-L1307) · [`src/AsyncSD.cpp:1532-1688`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L1532-L1688) · [`src/AsyncSD.cpp:1848-2187`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L1848-L2187) · [`src/AsyncSD.cpp:2329-2760`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L2329-L2760) · [`include/AsyncSD/AsyncSD.h:175-179`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/include/AsyncSD/AsyncSD.h#L175-L179) · [`include/AsyncSD/AsyncSD.h:252-289`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/include/AsyncSD/AsyncSD.h#L252-L289) · [`include/AsyncSD/AsyncSD.h:325-373`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/include/AsyncSD/AsyncSD.h#L325-L373) · [`include/AsyncSD/Config.h:91-118`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/include/AsyncSD/Config.h#L91-L118) · [`test/test_rename.cpp:130-181`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/test/test_rename.cpp#L130-L181) · [`test/test_queue_safety.cpp:86-196`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/test/test_queue_safety.cpp#L86-L196) · [`test/stubs/sdfat_stubs.cpp:36-53`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/test/stubs/sdfat_stubs.cpp#L36-L53)

## 1. Worker budget exhaustion silently truncates successful reads and writes

[`src/AsyncSD.cpp:2408-2430`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L2408-L2430) · [`src/AsyncSD.cpp:2476-2499`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L2476-L2499) · [`src/AsyncSD.cpp:2727-2759`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L2727-L2759) · [`include/AsyncSD/AsyncSD.h:253-289`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/include/AsyncSD/AsyncSD.h#L253-L289)

**Reproduction** Configure ioChunkBytes=2 and workerStep(2000). Use a valid SPI guard that obtains the lock after 3 ms, then request four bytes before the I/O deadline. The probe returned Ok with two of four bytes processed for both read and write, and stat confirmed a two-byte file after writing four bytes.

**Observed behavior** An incomplete operation falls through to successful completion whenever the step budget is exhausted. Writes corrupt application output through silent truncation, including copied writes, and reads report a short success away from EOF.

**Recommended fix** Keep the request at the head of the queue after every successful nonterminal chunk, irrespective of the step budget. Resume on the next step within the request's deadline and complete reads early only at EOF.

**Regression test** Advance the fake clock beyond the step budget during a successful first chunk. Assert that no result appears until all four bytes have been written or read, with matching file and buffer contents.

## 2. Replacing a rename destination can delete the source itself

[`src/AsyncSD.cpp:359-397`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L359-L397) · [`src/AsyncSD.cpp:2589-2628`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L2589-L2628) · [`include/AsyncSD/Config.h:31-33`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/include/AsyncSD/Config.h#L31-L33) · [`test/stubs/sdfat_stubs.cpp:36-53`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/test/stubs/sdfat_stubs.cpp#L36-L53)

**Reproduction** With the default /sd mount prefix, create and close /a.txt and call requestRename("/a.txt", "/sd/a.txt", RenameMode::ReplaceIfExists). The probe returned NotFound and confirmed /a.txt no longer existed.

**Observed behavior** The first path stays /a.txt while the second becomes a.txt. They name the same file at the volume root, but the string equality check misses the alias and deletes the destination, which is the source. Real FAT/exFAT case-insensitive aliases expose the same failure.

**Recommended fix** Resolve both paths to the same filesystem identity before destination removal. Treat equivalent source and destination as a safe no-op or implement a non-destructive case-only rename.

**Regression test** Rename a file containing known bytes to its mount-prefixed equivalent in replace mode. Assert that the operation preserves the file and payload. Include a case-insensitive filesystem alias test.

## 3. SPI lock contention falsely declares a healthy card removed

[`src/AsyncSD.cpp:610-624`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L610-L624) · [`src/AsyncSD.cpp:2024-2048`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L2024-L2048) · [`src/AsyncSD.cpp:2083-2100`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L2083-L2100) · [`src/AsyncSD.cpp:1893-1921`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L1893-L1921) · [`include/AsyncSD/Config.h:87-104`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/include/AsyncSD/Config.h#L87-L104)

**Reproduction** Mount without CD, open a file, and have a shared SPI guard deny the lock during three successive scheduled probes with the default probeFailThreshold=3. Release contention and requestSync on the original handle. The probe observed NoCard and NotReady for sync while the fake card was still present.

**Observed behavior** Probe returns the same false value for unavailable bus and failed card I/O. The hysteresis therefore tears down a valid mount, invalidates file handles, and fails pending work due solely to another legitimate bus owner.

**Recommended fix** Distinguish a skipped probe due to contention from an observed card failure. Reschedule skipped probes without changing presence hysteresis, mount state or cached card identity.

**Regression test** Deny the guard for more than probeFailThreshold scheduled probes on a healthy card, restore the guard, and verify the original handle remains usable. Separately inject actual card failures and verify removal.

## 4. Partial request timeout leaves the manager Busy indefinitely

[`src/AsyncSD.cpp:2161-2187`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L2161-L2187) · [`src/AsyncSD.cpp:2197-2200`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L2197-L2200) · [`src/AsyncSD.cpp:2493-2497`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L2493-L2497) · [`src/AsyncSD.cpp:2705-2717`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L2705-L2717) · [`src/AsyncSD.cpp:1197-1202`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L1197-L1202)

**Reproduction** Write four bytes with ioChunkBytes=2 and a fast guard. Execute the first chunk, advance millis beyond ioTimeoutMs, then execute another step. The probe got Timeout with two bytes processed but status stayed Busy and isReady returned false through subsequent idle steps.

**Observed behavior** The early expiry path retires the request without updating the status set during its first chunk. Even though the card remains mounted and no request is pending, callers that gate work on readiness can stop indefinitely.

**Recommended fix** Route expiry through common terminal request handling or explicitly restore a consistent mounted/error status and ensure the readiness contract remains usable after a timeout.

**Regression test** Expire a partially complete multi-chunk write and read, check the partial byte count and status immediately and after an idle step, then verify subsequent filesystem work is admissible.

## 5. Removal abort reports zero bytes after a successful partial write

[`src/AsyncSD.cpp:1931-1966`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L1931-L1966) · [`src/AsyncSD.cpp:1995-2006`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L1995-L2006) · [`src/AsyncSD.cpp:2083-2100`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L2083-L2100) · [`src/AsyncSD.cpp:2476-2497`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L2476-L2497)

**Reproduction** With CD enabled and ioChunkBytes=2, write four bytes and execute one chunk. Simulate card removal before the next worker step. The probe returned NotReady with bytesProcessed=0. After reinsertion and remount, stat confirmed the two-byte file.

**Observed behavior** failAllPending discards the active request's processed count. Applications cannot reconcile data already written before interruption and may duplicate bytes when retrying append operations. Partial read progress is also lost.

**Recommended fix** Pass req.processed to the result builder when failing pending and active requests. Preserve the observed progress in every terminal result.

**Regression test** Interrupt chunked read and append-write with CD removal and worker fault. Verify the NotReady or Fault result includes the known completed prefix and that queued requests which never started report zero.

## 6. Result queue returns newer completions before older ones

[`include/AsyncSD/AsyncSD.h:361-373`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/include/AsyncSD/AsyncSD.h#L361-L373) · [`src/AsyncSD.cpp:1543-1558`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L1543-L1558) · [`src/AsyncSD.cpp:1583-1598`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L1583-L1598) · [`src/AsyncSD.cpp:1660-1686`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L1660-L1686)

**Reproduction** With resultQueueDepth=3, complete three requests A, B and C without draining results. Consume B using getResult and complete D, then call popResult three times. The probe observed A, D, C instead of A, C, D.

**Observed behavior** Slot reuse after an out-of-order getResult makes physical ring order diverge from completion order. popResult violates its documented oldest-result contract.

**Recommended fix** Maintain completion order independently from reusable storage slots, for example by compacting the bounded result queue on indexed removal or maintaining a bounded ordered index queue.

**Regression test** Fill the result queue, remove its middle result by ID, insert a later completion, and verify popResult returns the remaining completions in original order across repeated wraparound.

## 7. FAT32 size check rejects legal in-place overwrites near 4 GiB

[`src/AsyncSD.cpp:2462-2473`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L2462-L2473) · [`include/AsyncSD/AsyncSD.h:266-278`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/include/AsyncSD/AsyncSD.h#L266-L278)

**Reproduction** Open a FAT32 file already sized 0xFFFFFFFF bytes and request a one-byte overwrite at offset zero, with OpenMode::Write and no Append flag.

**Observed behavior** The calculation uses max(fileSize, offset) + length, which yields 0x100000000 and returns FileTooLarge. The actual resulting size is max(fileSize, offset + length), still legal at 0xFFFFFFFF bytes.

**Recommended fix** Validate the end position of the requested write against the FAT32 limit using overflow-safe arithmetic and account for append mode's effective position.

**Regression test** Use a sparse/mock FAT32 file near the limit. Assert successful prefix overwrite, successful write ending exactly at the limit, and rejection of an append crossing the limit.

## 8. Shutdown can free the worker's context before its first instruction

[`src/AsyncSD.cpp:633-650`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L633-L650) · [`src/AsyncSD.cpp:655-665`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L655-L665) · [`src/AsyncSD.cpp:925-955`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L925-L955) · [`src/AsyncSD.cpp:975-1002`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L975-L1002) · [`src/AsyncSD.cpp:1012-1051`](https://github.com/janhavelka/AsyncSD/blob/1b0aa94fb167a68d650f33a9bda788ccb1a09dff/src/AsyncSD.cpp#L1012-L1051)

**Reproduction** Start the default library-owned worker from a higher-priority caller and call end() or destroy the manager before the scheduler first runs the created lower-priority worker.

**Observed behavior** begin sets workerRunning=false and only the task entry sets it true. end sees the false flag, skips the wait, clears the task handle and releases its resources. The task remains scheduled with its original Internal pointer and later touches a released context after destruction or interferes with a restarted manager.

**Recommended fix** Represent a task's lifetime as active before successful creation can expose it to scheduling, and wait for an explicit exit acknowledgement even when its entry has not executed yet. Handle creation failure by resetting that state.

**Regression test** Use a scheduler test double that defers task entry until after end is invoked. Verify shutdown waits for the task exit acknowledgement or retains the context on timeout and that the delayed task never touches released state.
