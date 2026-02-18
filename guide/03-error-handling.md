# 03 — Error Handling is the Main Path

> "92% of catastrophic system failures are the result of incorrect handling of non-fatal errors."  
> — *Simple Testing Can Prevent Most Critical Failures*, Yuan et al.

## The Mental Model

Error handling is not the exception path. **Error handling IS the main code path.**

In production systems, most code execution time is spent dealing with things that went wrong or might go wrong: network timeouts, invalid input, missing data, rate limits, disk full, permission denied, connection reset.

The "happy path" — where everything works perfectly — is the unusual case. Design accordingly.

## Why It Matters

That 92% statistic comes from studying real catastrophic failures across distributed systems. The researchers found:

- **35%** of failures were caused by trivially fixable bugs in error handling
- **25%** were caused by simply ignoring an error return
- **The majority** could have been detected by simple code review

This isn't about exotic failure modes. It's about the basics: checking return values, handling known error cases, and not swallowing errors silently.

## Patterns

### Pattern 1: Always Handle Errors at the Point of Origin

```go
// Bad: Error ignored
data, _ := fetchFromAPI(ctx, url)

// Bad: Error logged but not propagated
data, err := fetchFromAPI(ctx, url)
if err != nil {
    log.Println("fetch failed:", err)
    // Code continues with zero-value data... silently wrong
}

// Good: Error handled with context
data, err := fetchFromAPI(ctx, url)
if err != nil {
    return fmt.Errorf("fetching user profile from %s: %w", url, err)
}
```

### Pattern 2: Wrap Errors with Context

Every error should carry enough context to diagnose the problem without looking at logs from other services.

```go
func GetUserOrders(ctx context.Context, userID string) ([]Order, error) {
    user, err := db.FindUser(ctx, userID)
    if err != nil {
        return nil, fmt.Errorf("get user orders: finding user %s: %w", userID, err)
    }

    orders, err := db.FindOrders(ctx, user.ID)
    if err != nil {
        return nil, fmt.Errorf("get user orders: finding orders for user %s: %w", userID, err)
    }

    return orders, nil
}

// Error reads: "get user orders: finding user abc123: connection refused"
// You know: what operation, what input, what failed. No log diving.
```

### Pattern 3: Define Expected vs Unexpected Errors

```go
var (
    // Expected: these are part of normal operation
    ErrNotFound     = errors.New("not found")
    ErrUnauthorized = errors.New("unauthorized")
    ErrConflict     = errors.New("conflict")
)

func GetUser(ctx context.Context, id string) (User, error) {
    user, err := db.Find(ctx, id)
    if err != nil {
        if errors.Is(err, sql.ErrNoRows) {
            // Expected: translate to domain error
            return User{}, ErrNotFound
        }
        // Unexpected: wrap and propagate
        return User{}, fmt.Errorf("get user %s: %w", id, err)
    }
    return user, nil
}
```

### Pattern 4: Errors Guide Control Flow

```go
func ProcessWebhook(ctx context.Context, payload []byte) error {
    event, err := parseEvent(payload)
    if err != nil {
        // Bad input: don't retry, report to caller
        return &ValidationError{Cause: err}
    }

    err = storeEvent(ctx, event)
    if err != nil {
        if isTransient(err) {
            // Transient: retry makes sense
            return &RetryableError{Cause: err, After: 5 * time.Second}
        }
        // Permanent: escalate
        return fmt.Errorf("storing event %s: %w", event.ID, err)
    }

    return nil
}
```

### Pattern 5: Exhaustive Error Checking in Critical Paths

```go
func TransferFunds(ctx context.Context, from, to AccountID, amount Amount) error {
    // Every step must succeed. Every failure must be handled.
    
    tx, err := db.Begin(ctx)
    if err != nil {
        return fmt.Errorf("begin transaction: %w", err)
    }
    defer tx.Rollback() // Safe: no-op after commit

    balance, err := tx.GetBalance(ctx, from)
    if err != nil {
        return fmt.Errorf("get balance for %s: %w", from, err)
    }

    if balance < amount {
        return &InsufficientFundsError{Account: from, Balance: balance, Requested: amount}
    }

    if err := tx.Debit(ctx, from, amount); err != nil {
        return fmt.Errorf("debit %s: %w", from, err)
    }

    if err := tx.Credit(ctx, to, amount); err != nil {
        return fmt.Errorf("credit %s: %w", to, err)
    }

    if err := tx.Commit(); err != nil {
        return fmt.Errorf("commit transfer: %w", err)
    }

    return nil
}
```

## Anti-Patterns

### ❌ The Silent Swallow

```go
result, _ := riskyOperation()
// You just told the compiler: "I don't care if this fails"
// Production will teach you otherwise
```

### ❌ Log and Continue

```go
if err != nil {
    log.Error("something went wrong", err)
}
// Execution continues with corrupted state
// This is worse than crashing — it's silently wrong
```

### ❌ Panic as Error Handling

```go
if err != nil {
    panic(err) // Crashes the entire process
}
// Panics are for programmer errors (unreachable code, violated invariants)
// Not for runtime errors (network failures, bad input)
```

### ❌ Generic Error Messages

```go
return errors.New("operation failed")
// Which operation? With what input? Why did it fail?
// This error message helps nobody at 3am
```

## Exercises

### Exercise 1: Error Audit
Run this on your Go codebase: `grep -rn '_, _' --include='*.go'` and `grep -rn 'if err != nil' --include='*.go' -A 2 | grep 'log\.'`. How many silently ignored errors? How many log-and-continue?

### Exercise 2: Stack Trace Reconstruction
Take an error from your production logs. Without looking at the code, can you identify: what operation failed, what input caused it, and where in the call stack it originated? If not, your error wrapping needs work.

### Exercise 3: Error Type Design
Design an error type system for an HTTP API. You need to distinguish: validation errors (400), auth errors (401/403), not found (404), conflicts (409), and internal errors (500). Each should carry enough context for both the API consumer and your operations team.

---

**Key takeaway:** Treat every `if err != nil` block as the most important code in your function. Because statistically, it is.

## Cross-Language Examples

### Python
```python
# Python: explicit error handling with custom exceptions
class NotFoundError(Exception):
    pass

class ValidationError(Exception):
    pass

def get_user(user_id: str) -> User:
    """Raise NotFoundError if user doesn't exist."""
    user = db.find_user(user_id)
    if user is None:
        raise NotFoundError(f"user {user_id} not found")
    return user

# Context managers for resource cleanup
def process_file(path: str) -> list:
    try:
        with open(path) as f:  # Guaranteed cleanup
            return parse(f.read())
    except FileNotFoundError:
        raise ValidationError(f"input file not found: {path}")
    except json.JSONDecodeError as e:
        raise ValidationError(f"invalid JSON in {path}: {e}")
```

### TypeScript
```typescript
// TypeScript: Result type pattern (no silent failures)
type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E };

function parseConfig(raw: string): Result<Config> {
  try {
    const data = JSON.parse(raw);
    if (!data.version) {
      return { ok: false, error: new Error("missing version field") };
    }
    return { ok: true, value: data as Config };
  } catch (e) {
    return { ok: false, error: new Error(`invalid JSON: ${e}`) };
  }
}

// Caller MUST handle both cases — can't accidentally ignore errors
const result = parseConfig(input);
if (!result.ok) {
  console.error(result.error);
  return;
}
// result.value is now safely typed as Config
```

### Rust
```rust
// Rust: the compiler FORCES you to handle errors
fn get_user(id: &str) -> Result<User, AppError> {
    let user = db::find_user(id)
        .map_err(|e| AppError::Database(format!("finding user {id}: {e}")))?;
    
    user.ok_or(AppError::NotFound(format!("user {id}")))
}

// The ? operator propagates errors with context
// You literally cannot ignore a Result without the compiler warning you
```

## References

1. Yuan, D. et al. (2014). "Simple Testing Can Prevent Most Critical Failures." [OSDI '14](https://www.usenix.org/system/files/conference/osdi14/osdi14-paper-yuan.pdf). — The source of the 92% statistic.
2. Snoeren, A. (2014). [Analysis of the Yuan et al. study](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/yuan). USENIX.
3. Edwards, A. "How to correctly use Basic Authentication in Go." [Blog](https://www.alexedwards.net/blog/basic-authentication-in-go). — Error handling in auth context.

---

← [Prev: Data-Oriented Design](02-data-oriented-design.md) | [Table of Contents](../README.md) | [Next: Package-Oriented Design →](04-package-oriented-design.md)
