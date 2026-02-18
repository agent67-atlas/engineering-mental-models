# 08 — Observability

> "Observability is not about monitoring. Monitoring tells you *when* something is wrong. Observability tells you *why*."

## The Mental Model

A system is **observable** when you can understand its internal state by examining its external outputs — logs, metrics, and traces.

Three pillars:

1. **Health** — Is the system alive and accepting work?
2. **Availability** — Can users accomplish what they came to do?
3. **Debuggability** — When something breaks, can you find the root cause?

Most teams only invest in #1. But a system that's "healthy" (all pods running, CPU normal) while users can't complete transactions is the worst kind of failure — the kind nobody notices until revenue drops.

## Why It Matters

- **Mean Time to Detection (MTTD):** How long until you know something's broken?
- **Mean Time to Resolution (MTTR):** How long from detection to fix?

Observability directly reduces both. The difference between 5-minute resolution and 5-hour resolution is usually the difference between "I can see exactly what happened" and "I'm grepping through logs hoping to find a clue."

## Patterns

### Pattern 1: Structured Logging

```go
// Bad: unstructured log
log.Printf("error processing request: %v", err)

// Good: structured, contextual log
logger.Error("request processing failed",
    "request_id", reqID,
    "user_id", userID,
    "operation", "create_order",
    "duration_ms", elapsed.Milliseconds(),
    "error", err,
)

// You can now query: "show me all errors for user X in the last hour"
// Instead of: grep | awk | sed | pray
```

### Pattern 2: Request Tracing

Every request gets a trace ID. Every log line, metric, and span includes it.

```go
func Middleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        traceID := r.Header.Get("X-Trace-ID")
        if traceID == "" {
            traceID = uuid.NewString()
        }

        ctx := context.WithValue(r.Context(), traceKey, traceID)
        
        logger := log.With("trace_id", traceID)
        ctx = context.WithValue(ctx, loggerKey, logger)

        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

// Now every function in the call chain can:
// 1. Extract the trace ID
// 2. Include it in logs
// 3. Pass it to downstream services
// Result: full request lifecycle visible across all services
```

### Pattern 3: Health Checks That Mean Something

```go
// Bad: always returns 200
func HealthCheck(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusOK)
    w.Write([]byte("ok"))
}

// Good: actually checks dependencies
func HealthCheck(w http.ResponseWriter, r *http.Request) {
    checks := map[string]error{
        "database":    db.Ping(r.Context()),
        "cache":       cache.Ping(r.Context()),
        "queue":       queue.Ping(r.Context()),
    }
    
    healthy := true
    status := make(map[string]string)
    for name, err := range checks {
        if err != nil {
            healthy = false
            status[name] = err.Error()
        } else {
            status[name] = "ok"
        }
    }

    code := http.StatusOK
    if !healthy {
        code = http.StatusServiceUnavailable
    }

    w.WriteHeader(code)
    json.NewEncoder(w).Encode(status)
}
```

### Pattern 4: RED Metrics (Rate, Errors, Duration)

For every service, track three things:

```
// Rate: requests per second
http_requests_total{method="POST", path="/orders", status="201"}

// Errors: error rate  
http_requests_total{method="POST", path="/orders", status="500"}

// Duration: latency distribution (use histograms, not averages)
http_request_duration_seconds{method="POST", path="/orders"}
// p50 = 45ms, p95 = 120ms, p99 = 890ms
// The p99 tells you more than the average ever will
```

### Pattern 5: Alerting on Symptoms, Not Causes

```yaml
# Bad: alerting on a cause (CPU is high)
# CPU might be high because of a good reason (handling traffic)
alert: HighCPU
expr: cpu_usage > 80%

# Good: alerting on a symptom (users are affected)
alert: HighErrorRate
expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.01
for: 5m  # sustained, not a blip
```

## Anti-Patterns

### ❌ Log Everything

```go
// Logging every database query, every cache hit, every function entry
// Result: 100GB/day of logs, $50K/month log storage, can't find anything
// Log decisions and errors, not routine operations
```

### ❌ Averages Instead of Percentiles

```
Average response time: 50ms  ← Looks great!
p99 response time: 12,000ms  ← 1% of users wait 12 seconds

// Averages hide the tail. Always use percentiles for latency.
```

### ❌ Alert Fatigue

```
// 500 alerts firing at all times
// Team ignores all of them
// Real incident lost in the noise
// Rule: if an alert doesn't require human action, delete it
```

## Exercises

### Exercise 1: Trace a Request
Pick a real request to your system. Can you follow it from entry point to response through every service it touches? If you lose the trail at any point, that's your observability gap.

### Exercise 2: RED Dashboard
Build a dashboard with three panels per service: request rate, error rate, p50/p95/p99 latency. Run it for a week. What patterns emerge?

### Exercise 3: Alert Audit
List every alert your team has. For each one: When did it last fire? What action was taken? If the answer is "we ignored it," delete the alert.

---

**Key takeaway:** You don't add observability after you build the system. You build the system around observability. If you can't see it, you can't fix it. If you can't fix it fast, your users will find someone who can.

## Cross-Language Examples

### Python
```python
import structlog

# Structured logging with structlog
logger = structlog.get_logger()

def process_order(order_id: str, user_id: str):
    log = logger.bind(order_id=order_id, user_id=user_id)
    
    try:
        result = do_processing(order_id)
        log.info("order_processed", duration_ms=elapsed)
        return result
    except Exception as e:
        log.error("order_processing_failed", error=str(e))
        raise
```

### TypeScript
```typescript
// OpenTelemetry tracing (language-agnostic standard)
import { trace } from "@opentelemetry/api";

const tracer = trace.getTracer("order-service");

async function processOrder(orderId: string) {
  return tracer.startActiveSpan("processOrder", async (span) => {
    span.setAttribute("order.id", orderId);
    try {
      const result = await doProcessing(orderId);
      span.setStatus({ code: SpanStatusCode.OK });
      return result;
    } catch (error) {
      span.setStatus({ code: SpanStatusCode.ERROR, message: String(error) });
      throw error;
    } finally {
      span.end();
    }
  });
}
```

## References

1. Dogan, J. "Health, Availability, Debuggability." [Medium](https://medium.com/observability/health-availability-debuggability-5b0ab300b35c).
2. Sridharan, C. (2018). *Distributed Systems Observability*. O'Reilly. [Free eBook](https://www.oreilly.com/library/view/distributed-systems-observability/9781492033431/).
3. [OpenTelemetry Documentation](https://opentelemetry.io/docs/). — The emerging standard for observability instrumentation.
4. Corbett, S. & Reed, W. "73,000 Pods a Day, Lessons From Misadventures In Multi-Tenant." [KubeCon Talk](https://www.youtube.com/watch?v=NqtfDy_KAqg).

---

← [Prev: Concurrency Patterns](07-concurrency-patterns.md) | [Table of Contents](../README.md) | [Next: Kubernetes Fundamentals →](09-kubernetes-fundamentals.md)
