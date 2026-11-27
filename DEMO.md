# A two-minute oc-netlab walkthrough

## Run the portable demo

Use a fresh checkout and Lua 5.2 or 5.3:

```sh
lua tests/run.lua
lua examples/replay.lua examples/captures/sample.jsonl 2
```

The replay prints two stored records, preserving their original timestamps and
directions. It does not send modem traffic. The sample is a fixture, not a
throughput measurement.

## Explain the engineering

1. **0:00–0:30:** Describe the problem: debugging modem traffic on an OpenOS
   computer while keeping a bounded view and saving a replayable trace.
2. **0:30–1:00:** Run the checks and replay. Point to the JSONL header and the
   two records in `examples/captures/sample.jsonl`.
3. **1:00–1:30:** Show `openos/lib/netlab/capture.lua`: event collection,
   buffered writes, and reversible outbound modem wrappers.
4. **1:30–2:00:** Explain the limits: host-side mocks, local delivered events,
   estimated payload length, and replay loading the whole file.

## In-game acceptance checklist

This checklist requires Minecraft with OpenComputers/OpenOS and two configured
computers. It has not been executed by the host-side CI job.

- Install using the README instructions; verify the launcher finds its modules.
- Open a receiving port and select the intended modem.
- Send a known message from the other computer; check address, port, and payload.
- Start recording, send a second message, stop recording, and inspect both files.
- Pause the display, send traffic, and confirm collection continues.
- Quit while a recording is active; verify the final record was flushed.
- Replay the capture in dry-run mode and confirm it sends no real modem traffic.
- Verify that quitting restores the original modem methods.

Record the Minecraft, OpenComputers, and OpenOS versions with any in-game
demonstration. A screenshot or recording should be made only after these checks
have actually run.

## Work-sample description

“A Lua network debugger for OpenComputers/OpenOS with live filtering, bounded
event history, buffered JSONL capture, and offline replay. Automated checks cover
Lua 5.2 and 5.3, including argument preservation and final-record flushing.”

Use this description only alongside an accurate account of your own contribution
and the project's commit history. Host-side checks do not establish in-game UI
correctness or performance.
