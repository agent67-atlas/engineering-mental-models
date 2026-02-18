# 01 — Correctness First

> "Make it correct, make it clear, make it concise, make it fast. In that order."

## The Mental Model

There is a strict priority order for code quality:

```
Correctness > Clarity > Conciseness > Performance
```

This is not a suggestion — it's a hierarchy. You never sacrifice a higher-priority attribute for a lower one. You don't make code unclear to gain performance. You don't make code incorrect to gain clarity.

## Why It Matters

Most engineering mistakes happen when developers optimize for the wrong level:

- **Premature optimization** → Sacrificing correctness/clarity for performance nobody measured
- **Clever code** → Sacrificing clarity for conciseness (the "look how smart I am" trap)
- **Copy-paste shortcuts** → Sacrificing correctness for speed of delivery

When code is incorrect, nothing else matters. When correct code is unclear, nobody can maintain it. When clear code is verbose, it's harder to review. Only after all three are satisfied should you think about performance.

## Patterns

### Pattern 1: Write It Right, Then Write It Tight

```go
// Step 1: Correct (does the right thing)
func CalculateDiscount(price float64, discountPct float64) float64 {
    if price <= 0 {
        return 0
    }
    if discountPct < 0 || discountPct > 100 {
        return price
    }
    discount := price * (discountPct / 100)
    return price - discount
}

// Step 2: Clear (intent is obvious to the reader)
// — Already clear. The function name, parameter names, and guard clauses
//   all communicate intent. No comments needed.

// Step 3: Concise (no unnecessary code)
// — Already concise. Every line serves a purpose.

// Step 4: Fast (optimize only if profiling says so)
// — No optimization needed until proven otherwise.
```

### Pattern 2: Guard Clauses Before Happy Path

Put correctness checks at the top. The happy path should be the last thing in the function, not buried inside nested conditionals.

```go
func ProcessOrder(order Order) error {
    // Correctness: validate inputs first
    if order.ID == "" {
        return errors.New("order ID is required")
    }
    if len(order.Items) == 0 {
        return errors.New("order must have at least one item")
    }
    if order.Total < 0 {
        return errors.New("order total cannot be negative")
    }

    // Happy path: all invariants satisfied
    return saveOrder(order)
}
```

### Pattern 3: Tests Prove Correctness

If you can't write a test for it, you can't prove it's correct. Tests aren't bureaucracy — they're the only evidence that your code does what you claim.

```go
func TestCalculateDiscount(t *testing.T) {
    tests := []struct {
        name        string
        price       float64
        discountPct float64
        want        float64
    }{
        {"normal discount", 100.0, 10.0, 90.0},
        {"zero price", 0, 10.0, 0},
        {"negative price", -50.0, 10.0, 0},
        {"over 100 percent", 100.0, 150.0, 100.0},
        {"negative discount", 100.0, -10.0, 100.0},
        {"zero discount", 100.0, 0, 100.0},
        {"full discount", 100.0, 100.0, 0},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := CalculateDiscount(tt.price, tt.discountPct)
            if got != tt.want {
                t.Errorf("CalculateDiscount(%v, %v) = %v, want %v",
                    tt.price, tt.discountPct, got, tt.want)
            }
        })
    }
}
```

## Anti-Patterns

### ❌ Optimizing Before Measuring

```go
// Developer: "I'll use a sync.Pool here for performance"
// Reality: This function is called 3 times per request
// Result: Complex code that's harder to understand, no measurable gain
```

**Ask:** Do you have benchmark data showing this is a bottleneck? If no, don't touch it.

### ❌ The Clever One-Liner

```go
// "Concise" but incorrect for edge cases and unclear to readers
func discount(p, d float64) float64 { return p - p*d/100 }
// What happens with negative prices? Discount > 100%? Zero price?
```

### ❌ Comments Instead of Clarity

```go
// Bad: The code is unclear, so we add a comment
x := a + b*c/d - e  // Calculate the adjusted price with tax and discount

// Good: The code explains itself
adjustedPrice := basePrice + (basePrice * taxRate / 100) - discount
```

## Exercises

### Exercise 1: Priority Audit
Take a function from your current codebase. Score it 1-5 on each dimension (correctness, clarity, conciseness, performance). Is the priority order respected? If not, what would you change first?

### Exercise 2: Edge Case Hunt
Write a function that parses a date string into a timestamp. List every edge case. Now write tests for all of them before writing the implementation. How many did you miss on the first pass?

### Exercise 3: Refactor by Priority
Find a "clever" piece of code in your project (we all have them). Refactor it following the priority order strictly. Does readability improve? Does behavior change?

---

**Key takeaway:** When you're unsure what to prioritize, always move UP the hierarchy, never down. Correct and ugly beats elegant and wrong every single time.

## Cross-Language Examples

### Python
```python
# Guard clauses work in every language
def process_order(order: Order) -> OrderResult:
    if not order.id:
        raise ValueError("order ID is required")
    if not order.items:
        raise ValueError("order must have at least one item")
    if order.total < 0:
        raise ValueError("order total cannot be negative")
    
    return save_order(order)
```

### TypeScript
```typescript
// TypeScript's type system can enforce correctness at compile time
function calculateDiscount(price: number, discountPct: number): number {
  if (price <= 0) return 0;
  if (discountPct < 0 || discountPct > 100) return price;
  return price - price * (discountPct / 100);
}
```

### Rust
```rust
// Rust's type system makes entire classes of correctness bugs impossible
fn calculate_discount(price: f64, discount_pct: f64) -> f64 {
    if price <= 0.0 { return 0.0; }
    if !(0.0..=100.0).contains(&discount_pct) { return price; }
    price - price * (discount_pct / 100.0)
}
```

## References

1. Ousterhout, J. (2018). *A Philosophy of Software Design*. Yaknyam Press. — Chapters on complexity and tactical vs. strategic programming.
2. Martin, R. (2008). *Clean Code*. Prentice Hall. — Chapter 3: Functions, Chapter 7: Error Handling.
3. Kennedy, B. "Design Guidelines." [Ardanlabs Service Wiki](https://github.com/ardanlabs/service/wiki/design-guidelines).

---

← [Table of Contents](../README.md) | [Next: Data-Oriented Design →](02-data-oriented-design.md)
