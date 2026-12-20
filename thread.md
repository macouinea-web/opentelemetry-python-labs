# Where did the child span go? Follow one request across a Python worker

A request waits for a worker, but its trace shows no child operation. Searching by operation name reveals a second trace starting at exactly the right time. Two explanations fit a blank waterfall. The span may be gone, or it may have been recorded as its own root.

Use a single worker and a local exporter to separate those cases. Run the same function twice inside one request, then once outside it. Compare both the trace ID and the immediate parent span ID.

## Keep the worker constant

The warm-up call starts the thread before the request exists. Waiting on each future makes failures visible and removes scheduling order from the comparison.

Run this in a clean Python 3.12 virtual environment without automatic instrumentation. Install the tested package with `python -m pip install opentelemetry-sdk==1.46.2`. Save the Python block as `lab.py` and run `python lab.py` with assertions enabled. All spans stay in memory. No collector or account is needed.

```python
from concurrent.futures import ThreadPoolExecutor
from contextvars import copy_context
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter

sink = InMemorySpanExporter()
provider = TracerProvider()
provider.add_span_processor(SimpleSpanProcessor(sink))
tracer = provider.get_tracer("thread-lab")


def work(label):
    with tracer.start_as_current_span(label):
        pass


try:
    with ThreadPoolExecutor(max_workers=1) as pool:
        pool.submit(lambda: None).result()  # Start the worker outside the request.
        with tracer.start_as_current_span("request"):
            pool.submit(work, "plain").result()
            pool.submit(copy_context().run, work, "copied").result()
        pool.submit(work, "next").result()

    spans = {s.name: s for s in sink.get_finished_spans()}
    root = spans["request"].context
    for label in ("plain", "copied", "next"):
        span = spans[label]
        same = span.context.trace_id == root.trace_id
        direct = span.parent is not None and span.parent.span_id == root.span_id
        print(label, same, direct)
        assert (same, direct) == ((True, True) if label == "copied" else (False, False))
    assert spans["plain"].parent is None and spans["next"].parent is None
finally:
    provider.shutdown()
```

Expected standard output on Python 3.12.16 with SDK 1.46.2

```text
plain False False
copied True True
next False False
```

## Interpret the three rows

| Submission | Same trace as request | Direct child of request |
| --- | --- | --- |
| plain | No | No |
| copied | Yes | Yes |
| next | No | No |

All three operations reached the exporter. The first worker span has no parent because the worker did not receive the calling thread's active request context. Waiting on a future synchronizes completion, but it does not establish trace parentage.

In the second submission, Python evaluates `copy_context()` on the submitting thread while the request is active. The worker runs the function inside that snapshot. The third submission reuses the very same worker after the request ends. It starts a fresh root, which checks that the copied context did not linger.

## Two easy ways to break the fix

* Moving the call to `copy_context()` inside the worker captures the worker's own context. Keep it at the submission site.
* Reusing one snapshot across overlapping tasks can raise a runtime error when two threads enter it at once. Capture a new context for each submission.

A context copy includes other context variables too. Keep its lifetime short. If your application uses threading instrumentation, run the plain case first. It may already propagate the parent. These results cover an uninstrumented thread pool, not a process pool or a remote queue.

---

Original AI-assisted technical note and code. The runnable example was tested locally on Windows with synthetic data. No customer telemetry was used.
