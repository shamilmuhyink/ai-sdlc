---
applyTo: "**/*.{java,gradle,kts}"
---

# Java 25 instructions

- Verify the selected Java 25 patch/JDK vendor and Spring Boot 4.x support before adoption.
- Prefer clear, strongly typed code and immutable value objects where they improve correctness.
- Use modern JDK APIs only when they are supported by the selected runtime and improve clarity/performance.
- Design blocking I/O, virtual-thread, and structured-concurrency choices explicitly; measure before optimizing.
- Do not assume virtual threads replace bounded pools, backpressure, or downstream limits.
- Use try-with-resources and correct lifecycle/cancellation handling.
- Keep public APIs and contracts explicit; avoid leaking framework or persistence types.
- Write focused unit/integration tests and avoid timing-dependent tests.

## Java production conventions

- Use checked I/O/resource boundaries and try-with-resources; propagate cancellation and interruption correctly.
- Prefer records/value objects for stable immutable transport/domain values where framework compatibility permits.
- Validate external inputs and make null/optional/concurrency behavior explicit.
- Use typed exceptions/problem mapping rather than leaking SQL/framework/security internals.
- Configure executors/thread pools/backpressure explicitly; do not rely on unbounded `commonPool` work or unbounded queues for critical I/O.
- Use structured concurrency only with supported runtimes/libraries and explicit timeout/cancellation/resource ownership.
- Use SLF4J/MDC or the repository-supported structured logging layer; include correlation/trace context and redact sensitive fields.
- Log stable operation/error codes and outcome; do not log secrets or full payloads.
- Enforce format/static analysis/nullness conventions selected by the repository.
- Measure allocation, GC, startup, request latency, and pool saturation for critical paths.
