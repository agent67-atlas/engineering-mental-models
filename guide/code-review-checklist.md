# Code Review Checklist

Apply mental models systematically during code review. Score each item: ✅ Pass, ⚠️ Needs Discussion, ❌ Must Fix.

---

## Correctness (Chapter 01)

- [ ] **Are all edge cases handled?** (nil, empty, zero, negative, overflow)
- [ ] **Do tests cover the important paths?** (happy path + error paths + edge cases)
- [ ] **Is anything optimized before being proven correct?**
- [ ] **Are guard clauses at the top of functions?**

## Data Design (Chapter 02)

- [ ] **Do types represent real data transformations?** (not hypothetical hierarchies)
- [ ] **Are semantic types used instead of primitives?** (`UserID` vs `string`)
- [ ] **Is the data flow obvious from the type definitions?**
- [ ] **Are there god structs that should be split?**

## Error Handling (Chapter 03)

- [ ] **Is every error checked?** (no `_, _` or `_ =`)
- [ ] **Are errors wrapped with context?** (`fmt.Errorf("doing X: %w", err)`)
- [ ] **Are expected vs unexpected errors distinguished?**
- [ ] **No log-and-continue patterns?** (either handle it or propagate it)
- [ ] **No panics for runtime errors?** (panics = programmer bugs only)

## Package Design (Chapter 04)

- [ ] **Do imports flow downward only?** (Api → App → Business → Storage)
- [ ] **Does each package have a single, nameable purpose?**
- [ ] **Is business logic free from I/O and framework imports?**
- [ ] **Are interfaces defined by the consumer, not the provider?**

## Cognitive Load (Chapter 05)

- [ ] **Can you understand each function without scrolling?** (≤30 lines ideal)
- [ ] **Are function parameters ≤5?** (group into structs if more)
- [ ] **Is nesting depth ≤3?** (use early returns to flatten)
- [ ] **Do names compress meaning?** (no single-letter vars outside tiny loops)

## API Design (Chapter 06)

- [ ] **Can the API be used correctly by reading only the signature?**
- [ ] **Are invalid states unrepresentable?** (type system prevents misuse)
- [ ] **No boolean parameters?** (use named functions or types)
- [ ] **Are defaults safe and documented?**

## Concurrency (Chapter 07)

- [ ] **Does every goroutine have a clear exit condition?**
- [ ] **Is context cancellation respected?**
- [ ] **Is there a good reason for concurrency?** (measured, not assumed)
- [ ] **Are channels closed by their creator only?**
- [ ] **Is goroutine count bounded?** (worker pool, not unbounded spawn)

## Observability (Chapter 08)

- [ ] **Are logs structured with request context?** (trace ID, user ID, operation)
- [ ] **Do errors carry enough context to diagnose without log diving?**
- [ ] **Are health checks meaningful?** (not just returning 200)
- [ ] **Are metrics using percentiles, not averages?**

---

## How to Use

1. **Self-review first:** Run through this checklist before requesting review
2. **Reviewer:** Pick 2-3 sections most relevant to the PR
3. **Reference the model:** "This should use the guard clause pattern from Ch. 01" — not "I don't like this"
4. **Focus on must-fix items:** Don't block PRs on style preferences

---

*Save this as a PR template or bookmark it for reference.*
