# 09 — Kubernetes Fundamentals

> "Kubernetes doesn't make things simple. It makes complex things possible."

## The Mental Model

Kubernetes is a **declarative state reconciliation engine**. You tell it what you want (desired state), and it continuously works to make reality match your declaration.

This is the single most important concept. You don't tell Kubernetes to "start 3 pods." You declare "there should be 3 pods," and Kubernetes figures out how to get there — whether that means starting 3, or killing 1 because there are 4.

```
You declare: "I want 3 healthy replicas of service X"
Kubernetes loop:
  1. Observe current state
  2. Compare to desired state  
  3. Take action to close the gap
  4. Repeat forever
```

## Why It Matters

If you think imperatively about Kubernetes ("do this, then this"), you'll fight it constantly. If you think declaratively ("this is what I want"), you'll work with the system instead of against it.

Understanding these fundamentals prevents:
- Pods that crash-loop because health checks are wrong
- Services that get killed because resource limits are too tight
- Deployments that cause outages because rollout strategy is default
- CPU throttling that makes your app 10x slower than bare metal

## Core Concepts

### Pods: The Atomic Unit

A pod is one or more containers that share network and storage. Think of it as a single "machine" from your app's perspective.

**Key insight:** Pods are **ephemeral**. They can be killed, moved, or restarted at any time. Your app must handle this gracefully — no local state that can't be rebuilt, no long-running connections that can't be re-established.

### Services: Stable Network Identity

Pods get random IPs. Services provide a stable DNS name and load balancing across pods. Your app connects to services, not pods.

### Deployments: Declarative Rollouts

```yaml
apiVersion: apps/v1
kind: Deployment
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # Create 1 extra pod during update
      maxUnavailable: 0   # Never have fewer than 3 healthy pods
```

## Patterns

### Pattern 1: Liveness vs Readiness Probes

These are different things. Confusing them causes outages.

**Liveness:** "Is this process alive?" If no → Kubernetes kills and restarts the pod.
**Readiness:** "Can this process handle traffic?" If no → Kubernetes removes it from the load balancer but doesn't kill it.

```yaml
# Liveness: check if the process is stuck (not just slow)
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 15   # Give app time to start
  periodSeconds: 10
  failureThreshold: 3       # 3 failures before kill

# Readiness: check if the app can serve requests
readinessProbe:
  httpGet:
    path: /readyz
    port: 8080
  periodSeconds: 5
  failureThreshold: 1       # Remove from LB immediately
```

**Critical warning from production experience:** Liveness probes are dangerous when misconfigured.

- If your liveness check depends on an external service (database, cache), and that service goes down, Kubernetes will kill ALL your pods in a cascade
- Liveness should check: "Is my process fundamentally broken?" NOT "Can I reach the database?"
- Readiness should check: "Can I serve traffic right now?"

### Pattern 2: Resource Requests and Limits

```yaml
resources:
  requests:          # What the scheduler guarantees
    cpu: 100m        # 0.1 CPU cores
    memory: 128Mi
  limits:            # What the container is capped at
    cpu: 500m        # 0.5 CPU cores — BE CAREFUL
    memory: 256Mi    # Hard kill if exceeded (OOMKilled)
```

**The CPU limit trap:** CPU limits use CFS bandwidth control. If your app needs a burst of CPU (garbage collection, request spike), the kernel throttles it to the limit. This causes latency spikes that look like application slowness but are actually OS-level throttling.

**Recommendation:** Set CPU requests (for scheduling), but consider not setting CPU limits. Let pods burst. Set memory limits always (memory leaks need hard stops).

### Pattern 3: Graceful Shutdown

When Kubernetes kills a pod:
1. Pod receives SIGTERM
2. Pod is removed from service endpoints (no new traffic)
3. Grace period starts (default 30s)
4. After grace period: SIGKILL

Your app must handle this:

```go
func main() {
    srv := &http.Server{Addr: ":8080"}
    
    // Start server
    go func() {
        if err := srv.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatal(err)
        }
    }()

    // Wait for shutdown signal
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGTERM, syscall.SIGINT)
    <-quit

    // Graceful shutdown: finish in-flight requests
    ctx, cancel := context.WithTimeout(context.Background(), 25*time.Second)
    defer cancel()
    
    if err := srv.Shutdown(ctx); err != nil {
        log.Printf("forced shutdown: %v", err)
    }
}
```

### Pattern 4: Pod Disruption Budgets

```yaml
# Ensure at least 2 pods are always available during voluntary disruptions
# (node drains, cluster upgrades, scaling down)
apiVersion: policy/v1
kind: PodDisruptionBudget
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: my-service
```

## Anti-Patterns

### ❌ No Resource Requests

```yaml
# Pod with no resource requests
# Kubernetes has no idea how much CPU/memory it needs
# It gets scheduled anywhere, potentially overcommitting the node
# Result: noisy neighbor problems, OOM kills, unpredictable performance
```

### ❌ Liveness Probes That Check Dependencies

```yaml
# If the database goes down, this kills all your pods
# Now you have TWO problems
livenessProbe:
  httpGet:
    path: /health  # handler checks DB connection
```

### ❌ Using Latest Tag

```yaml
# Which version is "latest" right now? 
# Was it the same version 5 minutes ago?
# Can you reproduce this deployment?
image: myapp:latest  # NO
image: myapp:v1.2.3  # YES — reproducible, auditable
```

## Exercises

### Exercise 1: Shutdown Test
Deploy your app to a test cluster. Initiate a rolling update. Monitor: Do in-flight requests complete? Do clients see errors? If yes, your graceful shutdown needs work.

### Exercise 2: Resource Right-Sizing
Run your app under load for 24 hours with resource monitoring. What's the actual CPU and memory usage at p95? Set requests to p95 and limits to 2x p95 for memory (no CPU limits). Compare latency before and after.

### Exercise 3: Probe Design
Design liveness and readiness probes for a service that depends on a database and a cache. What should each probe check? What failure modes does each handle?

---

**Key takeaway:** Kubernetes does exactly what you tell it. The gap between what you *think* you told it and what you *actually* told it is where outages live. Understand the primitives deeply.

## References

1. Belagatti, P. "Kubernetes For Everyone." [Google Doc](https://docs.google.com/document/d/1p4ZYQYM2VrMCR8K3T68JOMzWHlV-C8Jogrl9Ces77OA/edit).
2. srcco.de. "Liveness Probes are Dangerous." [Blog](https://srcco.de/posts/kubernetes-liveness-probes-are-dangerous.html). — Critical reading on probe misconfiguration.
3. Linux Kernel Docs. "CFS Bandwidth Control." [Docs](https://www.kernel.org/doc/html/v5.6/scheduler/sched-bwc.html). — How CPU limits actually work at the kernel level.
4. Corbett, S. "Using Prometheus to Avoid Disasters with Kubernetes CPU Limits." [AWS Blog](https://aws.amazon.com/blogs/containers/using-prometheus-to-avoid-disasters-with-kubernetes-cpu-limits/).
5. [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/). — Kubernetes.io.

---

← [Prev: Observability](08-observability.md) | [Table of Contents](../README.md) | [Next: Site Reliability →](10-site-reliability.md)
