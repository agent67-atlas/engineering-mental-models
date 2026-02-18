# 06 — API Design Philosophy

> "Don't make things easy to do, make things easy to understand."

## The Mental Model

There's a crucial difference between **easy** and **simple**:

- **Easy** means low effort to use right now
- **Simple** means low complexity to understand forever

APIs designed for ease hide complexity. APIs designed for simplicity expose it honestly. Hidden complexity always resurfaces — usually during an incident.

Your API (whether HTTP, function signature, or package interface) is a **contract**. It tells the user: "Give me this, and I promise to give you that." The quality of that contract determines whether people can use your system correctly without reading the source code.

## Why It Matters

- A confusing API gets used incorrectly — and incorrect usage becomes "how it works"
- A good API makes the right thing obvious and the wrong thing difficult
- Every API decision you make today becomes a constraint you live with for years
- The best documentation is an API that doesn't need documentation

## Patterns

### Pattern 1: Precision Over Convenience

```go
// Convenient but ambiguous: what unit? Inclusive or exclusive?
func SetTimeout(value int)
func GetItems(start, end int)

// Precise and self-documenting
func SetTimeout(d time.Duration)
func GetItemsByDateRange(from, to time.Time) // inclusive start, exclusive end
```

### Pattern 2: Make Invalid States Unrepresentable

```go
// Bad: caller can create invalid combinations
type Config struct {
    Mode     string  // "sync" or "async"
    Workers  int     // only valid if async
    Callback func()  // only valid if async
}
// What happens with Mode="sync" and Workers=5?

// Good: the type system prevents invalid states
type SyncConfig struct{}

type AsyncConfig struct {
    Workers  int
    Callback func()
}

func RunSync(cfg SyncConfig) error { ... }
func RunAsync(cfg AsyncConfig) error { ... }
```

### Pattern 3: Configuration with Defaults

```go
// Functional options: explicit configuration with safe defaults
type Server struct {
    addr         string
    readTimeout  time.Duration
    writeTimeout time.Duration
    maxBodySize  int64
}

type Option func(*Server)

func WithReadTimeout(d time.Duration) Option {
    return func(s *Server) { s.readTimeout = d }
}

func WithMaxBodySize(size int64) Option {
    return func(s *Server) { s.maxBodySize = size }
}

func NewServer(addr string, opts ...Option) *Server {
    s := &Server{
        addr:         addr,
        readTimeout:  5 * time.Second,  // safe default
        writeTimeout: 10 * time.Second, // safe default
        maxBodySize:  1 << 20,          // 1MB default
    }
    for _, opt := range opts {
        opt(s)
    }
    return s
}

// Usage is clear and discoverable:
srv := NewServer(":8080",
    WithReadTimeout(30 * time.Second),
    WithMaxBodySize(10 << 20),
)
```

### Pattern 4: Return Types That Guide the Caller

```go
// Bad: returns generic interface, caller must guess
func Fetch(url string) (interface{}, error)

// Good: returns concrete type, caller knows exactly what they get
func FetchUser(ctx context.Context, id UserID) (User, error)

// For operations that might not find something:
func FindUser(ctx context.Context, id UserID) (User, bool, error)
// bool signals "found/not found" without error-type checking
```

### Pattern 5: Consistent Naming Conventions

```go
// Establish and follow naming patterns:
//
// Create___  → makes a new resource, returns error if exists
// Find___    → retrieves a resource, returns bool for existence  
// Update___  → modifies existing resource, error if not found
// Delete___  → removes a resource, idempotent
// List___    → returns a slice, never nil (empty slice if none)

// When your entire codebase follows this, developers can predict
// function behavior from the name alone.
```

## Anti-Patterns

### ❌ Boolean Parameters

```go
// What does `true` mean here? Nobody remembers.
process(order, true, false)

// Use named types or separate functions
processWithRetry(order)
processImmediate(order)
```

### ❌ Nil Means Three Things

```go
// Does nil mean "not found", "error", or "not yet loaded"?
func GetUser(id string) *User
// Caller can't distinguish between these cases without reading implementation
```

### ❌ Stringly-Typed APIs

```go
// String parameters that only accept specific values
func SetMode(mode string) // "read", "write", "readwrite"
// Typo in the string? Runtime error. Maybe.

// Use constants or types
type Mode int
const (
    ModeRead Mode = iota
    ModeWrite
    ModeReadWrite
)
func SetMode(mode Mode)
```

## Exercises

### Exercise 1: API Review
Pick a package you've written. Read only the exported function signatures (not the implementations). Can a new developer understand what each function does, what it needs, and what it returns?

### Exercise 2: Error Scenario Mapping
For one of your APIs, list every way a caller could misuse it. For each misuse: does the compiler catch it, does a runtime error explain it, or does it silently produce wrong results? Fix the silent failures.

### Exercise 3: The Rename Test
Look at a function with boolean or string parameters. Rename it so the parameters are unnecessary. If the function name fully describes the behavior, the API is simpler.

---

**Key takeaway:** A well-designed API is one where the caller can use it correctly by reading only the signature. If they need to read the implementation, the API has failed.

## Cross-Language Examples

### Python
```python
# Make invalid states unrepresentable with Union types
from typing import Union

@dataclass
class SyncConfig:
    pass

@dataclass
class AsyncConfig:
    workers: int
    callback: Callable

Config = Union[SyncConfig, AsyncConfig]

def run(config: Config) -> None:
    match config:
        case SyncConfig():
            run_sync()
        case AsyncConfig(workers=w, callback=cb):
            run_async(w, cb)
```

### TypeScript
```typescript
// Discriminated unions prevent invalid states
type Config =
  | { mode: "sync" }
  | { mode: "async"; workers: number; callback: () => void };

function run(config: Config) {
  switch (config.mode) {
    case "sync":
      runSync();
      break;
    case "async":
      runAsync(config.workers, config.callback);
      break;
  }
  // TypeScript ensures exhaustive handling
}
```

### Rust
```rust
// Rust enums are the gold standard for making invalid states impossible
enum Config {
    Sync,
    Async { workers: usize, callback: Box<dyn Fn()> },
}

fn run(config: Config) {
    match config {
        Config::Sync => run_sync(),
        Config::Async { workers, callback } => run_async(workers, callback),
    }
    // Compiler error if you forget a variant
}
```

## References

1. Hickey, R. (2011). "Simple Made Easy." [Strange Loop Talk](https://www.infoq.com/presentations/Simple-Made-Easy/). — The foundational talk on easy vs. simple.
2. Bloch, J. (2006). "How to Design a Good API and Why it Matters." [Google Talk](https://www.youtube.com/watch?v=aAb7hSCtvGw).
3. Brandolini, A. "Make illegal states unrepresentable." — Originally from Yaron Minsky's OCaml work.

---

← [Prev: Cognitive Load](05-cognitive-load.md) | [Table of Contents](../README.md) | [Next: Concurrency Patterns →](07-concurrency-patterns.md)
