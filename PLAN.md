# log.vive · Structured diagnostics

[Project overview](README.md) · [Integration wave 2](https://github.com/vive-code-lang/bay.vive/blob/main/LIBRARIES.md#integration-order)

## Useful events without default disclosure

Design structured logging for command-line tools, desktop applications and services that may share diagnostic output with others. An application registers stable event names, severity, component and a field schema. Treat arbitrary messages, paths, user-supplied labels, exception text and nested values as private by default. Public output requires an explicit field declaration. A more verbose level should reveal additional events, never automatically reveal private data.

## Before an event reaches a sink

Reuse Vive clocks, typed values, output streams and serialization facilities. Implement classification, contextual fields, filtering, bounded dispatch and sink policy in Vive. Check component and severity before evaluating expensive fields. Use wall time for display and a monotonic clock for durations. Accept an explicit correlation context rather than relying on a shared mutable current request.

Apply classification before interpolation, buffering or handing events to extensions. Allow only registered public field names and types. Omit undeclared keys, replace declared private values with a fixed marker and discard secret-classified fields entirely. A child context cannot weaken a parent's classification. Reject attempts to overwrite reserved metadata. Keep diagnostic failures on a nonrecursive path that reports codes and counts, not the original event.

## Example: a document import

Register `import.finished` with public integer `rows` and private text `source`. Submit `rows=12`, `source=sample.csv` and an undeclared `note=first run`. The compact JSON projection of the event name and fields must be:

```json
{"event":"import.finished","fields":{"rows":12,"source":"[private]"}}
```

A terminal formatter receives the same sanitized fields. It escapes control characters and prints one logical line. Neither the private filename nor the note may appear in output, queued records or sink errors.

## Shipping and testing the output path

Release synchronous text and newline-delimited JSON first. Then add a bounded queue with a single consumer per sink, preserving admission order. On overflow reject the newest record, increment a visible loss counter and never block the caller by default. A flush barrier reports delivery failures or timeout for previously accepted records; flushing is not a disk durability guarantee.

Before stabilizing, compare exact records with fixed clocks and identifiers. Check nested private fields, malformed values, a full queue, partial writes and a failing sink alongside a healthy one. Verify that rejected events never invoke field builders. Measure disabled-call allocations, enabled throughput, producer tail latency and memory under stalled output; confirm queue capacity bounds both record count and retained bytes.

## Integration and release evidence

**Consumer exercise.** Explain a launch refusal without storing prompts, paths or credentials. Demonstrate that behavior with a standalone consumer and synthetic data before testing the application adapter. The consumer must not depend on a particular checkout layout. Capture test inputs and expected results in this repository; keep real workspace state out of fixtures.

**Integration order.** [io.vive](https://github.com/vive-code-lang/io.vive). This is a planning boundary, not a list of published dependencies. Check [Vive’s current facilities](https://github.com/vive-code-lang/vive) first. Reuse existing primitives behind a documented contract; record the compiler revision, dependency versions, external licenses and tested platforms. Keep application policy and names outside the reusable API.

**Release gate.** Publish the smallest working client, exact reproduction commands, refusal cases and measurements. Show compatibility for each supported data or interface version and identify unsupported combinations explicitly. A downstream failure must have a reproducible fixture before changing this package’s contract.
