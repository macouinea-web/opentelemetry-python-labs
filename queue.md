# Why a successful flush can still leave two spans missing

Seven spans end. The trace provider returns `True` from `force_flush()`. Only five names reach the exporter. Which two disappeared, and when?

A sleep makes this hard to debug. Depending on when the exporter wakes up, the same script can deliver different results. Instead, put a gate inside the exporter. Wait until it has taken one span, then finish six more while the worker is blocked. That gives you an exact count of the spans competing for queue space.

## Change just the queue capacity

The batch size is one. The first span triggers export immediately. A ten-second timeout protects the experiment if the main thread fails. It does not determine the order of events.

Run this in a clean Python 3.12 virtual environment without automatic instrumentation. Install the tested package with `python -m pip install opentelemetry-sdk==1.46.2`. Save the Python block as `lab.py` and run `python lab.py` with assertions enabled. All spans stay in memory. No collector or account is needed.

```python
from threading import Event
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter


class Gate(InMemorySpanExporter):
    def __init__(self):
        super().__init__()
        self.busy = Event()
        self.resume = Event()

    def export(self, spans):
        self.busy.set()
        if not self.resume.wait(timeout=10):
            raise TimeoutError("gate never opened")
        return super().export(spans)


def burst(capacity):
    sink = Gate()
    provider = TracerProvider()
    provider.add_span_processor(BatchSpanProcessor(
        sink, max_queue_size=capacity, max_export_batch_size=1,
        schedule_delay_millis=60000))
    tracer = provider.get_tracer("queue-lab")
    try:
        with tracer.start_as_current_span("in-flight"):
            pass
        if not sink.busy.wait(timeout=5):
            raise TimeoutError("export never started")
        for n in range(6):
            with tracer.start_as_current_span(f"job-{n}"):
                pass
        sink.resume.set()
        flushed = provider.force_flush()
        names = [s.name for s in sink.get_finished_spans()]
        print(capacity, flushed, names)
        expected = ["in-flight"] + [f"job-{i}" for i in range(max(0, 6-capacity), 6)]
        assert flushed and names == expected
    finally:
        sink.resume.set()
        provider.shutdown()


for capacity in (4, 6):
    burst(capacity)
```

Expected standard output on Python 3.12.16 with SDK 1.46.2

```text
4 True ['in-flight', 'job-2', 'job-3', 'job-4', 'job-5']
6 True ['in-flight', 'job-0', 'job-1', 'job-2', 'job-3', 'job-4', 'job-5']
```

## Read the names, not just the count

The first number is queue capacity. The boolean is the return value from the provider. The list is the actual export record. A queue-full warning can also appear on standard error.

| Capacity | Already in flight | Ended during pause | Exported in total | Missing |
| ---: | ---: | ---: | ---: | --- |
| 4 | 1 | 6 | 5 | job-0, job-1 |
| 6 | 1 | 6 | 7 | none |

The in-flight span has already left the queue. At capacity four, jobs 0 through 3 fill the available slots. Jobs 4 and 5 displace the oldest entries in this SDK version. By the time the gate opens, both missing spans are gone. Flushing drains the surviving work. It cannot reconstruct an evicted span.

## Apply this to a real burst

First compare counts at span completion and export on a small reproducible workload with sampling held constant. Then hold the incoming rate steady and slow the consumer. If the gap appears during the pause and the oldest waiting work vanishes, inspect queue pressure before changing collector settings.

For a completely stalled exporter with an empty queue, 200 completed sampled spans per second for three seconds need approximately 600 waiting slots. Account for existing backlog and memory per span before increasing capacity. A larger buffer buys time during a burst. Sustained overload still requires reducing input or increasing throughput.

This experiment isolates the Python SDK. It makes no claim about network delivery, backend ingestion or the eviction policy of another version.

---

Original AI-assisted technical note and code. The runnable example was tested locally on Windows with synthetic data. No customer telemetry was used.
