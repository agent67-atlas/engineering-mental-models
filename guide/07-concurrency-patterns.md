# 07 — Concurrency Patterns

> "Concurrency is not parallelism. Concurrency is about dealing with lots of things at once. Parallelism is about doing lots of things at once."  
> — Rob Pike

## The Mental Model

Concurrency is a **design pattern**, not a performance optimization. You use it when your problem is naturally concurrent — when multiple independent things need to make progress. You don't use it to make sequential code faster.

Before reaching for goroutines, ask:
1. Is there actual independent work that can happen simultaneously?
2. Can I solve this sequentially first, then optimize if needed?
3. Am I adding complexity that the problem doesn't require?

If the answer to #1 is no, concurrency will make your code slower AND harder to understand.

## Why It Matters

Concurrency bugs are the hardest bugs:
- They're non-deterministic (works fine 999 times, fails on the 1000th)
- They're timing-dependent (disappear when you add logging)
- They're invisible to code review (the bug is in the *interaction*, not any single line)
- They're nearly impossible to reproduce reliably

Every goroutine you spawn is a commitment to managing its lifecycle, errors, and coordination.

## Patterns

### Pattern 1: The Fan-Out/Fan-In Pattern

Use when you have N independent tasks and need to collect all results.

```go
func FetchAllProfiles(ctx context.Context, userIDs []string) ([]Profile, error) {
    results := make(chan result, len(userIDs))
    
    // Fan out: spawn a goroutine per user
    for _, id := range userIDs {
        go func(uid string) {
            profile, err := fetchProfile(ctx, uid)
            results <- result{profile: profile, err: err}
        }(id)
    }
    
    // Fan in: collect all results
    var profiles []Profile
    var firstErr error
    for range userIDs {
        r := <-results
        if r.err != nil && firstErr == nil {
            firstErr = r.err
            continue
        }
        profiles = append(profiles, r.profile)
    }
    
    return profiles, firstErr
}

type result struct {
    profile Profile
    err     error
}
```

### Pattern 2: Worker Pool

Use when you have many tasks but want to limit concurrency.

```go
func ProcessBatch(ctx context.Context, items []Item, maxWorkers int) error {
    work := make(chan Item)
    errs := make(chan error, 1) // buffered: first error wins
    var wg sync.WaitGroup

    // Start fixed number of workers
    for range maxWorkers {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for item := range work {
                if err := process(ctx, item); err != nil {
                    select {
                    case errs <- err:
                    default: // already have an error
                    }
                    return
                }
            }
        }()
    }

    // Feed work
    for _, item := range items {
        select {
        case work <- item:
        case err := <-errs:
            close(work)
            wg.Wait()
            return err
        }
    }
    close(work)
    wg.Wait()

    select {
    case err := <-errs:
        return err
    default:
        return nil
    }
}
```

### Pattern 3: Context Cancellation

Every goroutine must respect context cancellation.

```go
func LongRunningTask(ctx context.Context) error {
    for {
        select {
        case <-ctx.Done():
            // Clean up and exit
            return ctx.Err()
        default:
            // Do one unit of work
            if done := doOneStep(); done {
                return nil
            }
        }
    }
}
```

### Pattern 4: The Channel Ownership Rule

The goroutine that **creates** a channel should **close** it. The receiver should never close the channel.

```go
func generate(ctx context.Context) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out) // creator closes
        for i := 0; ; i++ {
            select {
            case out <- i:
            case <-ctx.Done():
                return
            }
        }
    }()
    return out // return read-only channel
}

// Caller only reads, never closes
for val := range generate(ctx) {
    fmt.Println(val)
}
```

## Anti-Patterns

### ❌ Goroutine Leak

```go
func bad() {
    ch := make(chan int)
    go func() {
        val := <-ch // blocks forever if nobody sends
        fmt.Println(val)
    }()
    // Function returns, goroutine is leaked
    // It will exist for the lifetime of the program
}
```

**Rule:** Every goroutine must have a clear exit condition.

### ❌ Shared State Without Synchronization

```go
var counter int

// Two goroutines writing to the same variable = data race
go func() { counter++ }()
go func() { counter++ }()

// Fix: use atomic, mutex, or channels
var counter atomic.Int64
go func() { counter.Add(1) }()
go func() { counter.Add(1) }()
```

### ❌ Concurrency for Sequential Work

```go
// This is SLOWER than sequential because of goroutine overhead
result1 := make(chan int, 1)
go func() { result1 <- step1() }()  // step2 depends on step1's output
r1 := <-result1
result2 := step2(r1)  // Sequential anyway!
// You paid the cost of concurrency for zero benefit
```

### ❌ Unbounded Goroutine Spawning

```go
// For every request, spawn a goroutine
for _, req := range requests { // 1 million requests
    go process(req) // 1 million goroutines
}
// Memory usage explodes. GC thrashes. System dies.
// Use a worker pool instead.
```

## Exercises

### Exercise 1: Goroutine Lifecycle Audit
Find every `go func()` in your codebase. For each one, answer: How does it exit? What happens on error? Who waits for it to finish? If you can't answer all three, there's a potential leak.

### Exercise 2: Sequential First
Take a concurrent function in your code. Rewrite it sequentially. Benchmark both. Is the concurrent version actually faster? By how much? Is the complexity justified?

### Exercise 3: Race Detector
Run your tests with `go test -race ./...`. Fix every race condition found. The race detector only finds races that actually execute during the test — add more concurrent test scenarios.

---

**Key takeaway:** The safest goroutine is the one you didn't create. Start sequential. Add concurrency only when you have measured evidence that it's needed AND the problem is naturally concurrent.

## Cross-Language Examples

### Python
```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

# Worker pool pattern with asyncio
async def process_batch(items: list[Item], max_workers: int = 5):
    semaphore = asyncio.Semaphore(max_workers)
    
    async def worker(item: Item):
        async with semaphore:
            return await process(item)
    
    results = await asyncio.gather(
        *(worker(item) for item in items),
        return_exceptions=True,
    )
    
    errors = [r for r in results if isinstance(r, Exception)]
    if errors:
        raise errors[0]  # Surface first error
    return results
```

### TypeScript
```typescript
// Promise.allSettled for fan-out/fan-in
async function fetchAllProfiles(userIds: string[]): Promise<Profile[]> {
  const results = await Promise.allSettled(
    userIds.map(id => fetchProfile(id))
  );
  
  const profiles: Profile[] = [];
  for (const result of results) {
    if (result.status === "fulfilled") {
      profiles.push(result.value);
    } else {
      console.error("fetch failed:", result.reason);
    }
  }
  return profiles;
}

// AbortController for cancellation (like Go's context)
async function longTask(signal: AbortSignal) {
  while (!signal.aborted) {
    await doOneStep();
  }
}
```

### Rust
```rust
// Tokio for async concurrency with bounded parallelism
use tokio::sync::Semaphore;

async fn process_batch(items: Vec<Item>, max_workers: usize) -> Result<Vec<Output>> {
    let sem = Arc::new(Semaphore::new(max_workers));
    let mut handles = vec![];
    
    for item in items {
        let permit = sem.clone().acquire_owned().await?;
        handles.push(tokio::spawn(async move {
            let result = process(item).await;
            drop(permit);
            result
        }));
    }
    
    let mut results = vec![];
    for handle in handles {
        results.push(handle.await??);
    }
    Ok(results)
}
```

## References

1. Pike, R. (2012). "Concurrency is not Parallelism." [Talk](https://go.dev/blog/waza-talk). — The definitive explanation of the distinction.
2. Donovan, A. & Kernighan, B. (2015). *The Go Programming Language*. Ch. 8-9: Goroutines and Channels.
3. Klabnik, S. & Nichols, C. (2019). *The Rust Programming Language*. Ch. 16: Fearless Concurrency.

---

← [Prev: API Design](06-api-design.md) | [Table of Contents](../README.md) | [Next: Observability →](08-observability.md)
