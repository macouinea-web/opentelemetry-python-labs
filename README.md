# Where did the missing span go?

An incomplete trace can mean two different things. The exporter may have received fewer spans than the application finished. Or the worker may have started a separate trace. Choose the experiment that matches what you can observe.

| Symptom | First check | Reproduce it |
| --- | --- | --- |
| Seven spans finish, five arrive, and the flush succeeds | Count the names arriving while the exporter stalls | [Queue pressure](queue.md) |
| The worker operation appears under another trace ID | Compare both the trace ID and the immediate parent | [Thread context](thread.md) |

## What should change?

**Queue.** With one span in flight and four waiting slots, the exporter misses `job-0` and `job-1`. With six waiting slots, all seven arrive. Both flush calls return `True`.

**Thread.** Copy the context when submitting the task. The worker now shares the trace and points to the expected parent. Submit one more task outside the request to check that it starts clean.

Each lab includes a standalone script, assertions and expected results. Use a clean Python 3.12 environment with OpenTelemetry SDK 1.46.2 and automatic instrumentation disabled. The examples use synthetic data and an in-memory exporter. No account or collector is needed.

## For editors

These AI-assisted samples were tested locally on Windows. For a paid tutorial inquiry, [request a written estimate](https://docs.google.com/forms/d/e/1FAIpQLSeHPK9e9x90w0DXPV5r4Rs6PxlWtelJrTZ-rwm3_yTf-tQsVA/viewform?usp=header) and select the technical tutorial option. The indicative US$250 fee covers 1,200 words, a runnable example and one revision. Scope and publication rights require separate agreement. Please leave out production traces, credentials and customer data.
