---
name: testing
description: Use when writing or reviewing code and tests involving retry backoff, polling, or timeouts.
---

# Testing

Parameterize long waits so tests can supply short durations while production keeps
its intended defaults. If the code already accepts a clock or sleeper, advance
fake time and assert the requested delays. Exercise the same retry logic in tests,
including recovery and exhaustion.
