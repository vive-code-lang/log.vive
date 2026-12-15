<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/cover.svg">
  <img src="assets/cover.gif" alt="log.vive — Structured diagnostics" width="1100">
</picture>

# log.vive

**Choose which fields leave a process before formatting them.**

Design structured logging for command-line tools, desktop applications and services that may share diagnostic output with others. An application registers stable event names, severity, component and a field schema. Treat arbitrary messages, paths, user-supplied labels, exception text and nested values as private by default. Public output requires an explicit field declaration. A more verbose level should reveal additional events, never automatically reveal private data.

[Read the implementation plan](PLAN.md) · [Ecosystem map](https://github.com/vive-code-lang/bay.vive/blob/main/LIBRARIES.md) · [Vive language](https://github.com/vive-code-lang/vive)

## Where it fits

Explain a launch refusal without storing prompts, paths or credentials. That’s the [Bay in Vive](https://github.com/vive-code-lang/bay.vive) use case. Other applications should be able to use this package without Bay, its registry or a running agent.

| Planning dependency | Scope |
| --- | --- |
| Integration order | Wave 2 · Foundations |
| Integrates with | [io.vive](https://github.com/vive-code-lang/io.vive) |
| Planned consumers | [observe.vive](https://github.com/vive-code-lang/observe.vive) |

**Status: design.** No installable release yet. Start with the [worked cases and acceptance criteria](PLAN.md). The examples describe expected behavior, not measured results.
