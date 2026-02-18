# 05 — Cognitive Load Management

> "The average person can hold roughly 5±2 items in working memory at once."  
> — George Miller, *The Magical Number Seven*

## The Mental Model

Your brain has a **working memory limit**. You can hold about five things in active focus at once. Every variable name, function call, abstraction layer, and control flow branch in front of you competes for those five slots.

**The Rule of Five:** At any level of your project — directories in a folder, files in a package, functions in a file, parameters in a function — aim for roughly five items. When you exceed this, the reader's ability to comprehend drops sharply.

Code that exceeds cognitive load doesn't get understood. It gets *guessed at*.

## Why It Matters

- **Code review quality drops** when functions are too long or too nested
- **Bug rates increase** when developers can't hold the full context in their head
- **Onboarding time multiplies** when project structure isn't navigable
- **Incident response slows** when the person debugging at 2am can't find the relevant code

Cognitive load isn't about intelligence. The smartest developer in the world still has ~5 slots of working memory. Design for the constraint.

## Patterns

### Pattern 1: The Rule of Five in Project Structure

```
project/
├── cmd/            → Entry points (1-3 files each)
├── business/       → Domain packages (each ≤5 files)
│   ├── user/
│   ├── order/
│   ├── product/
│   ├── payment/
│   └── notification/
├── foundation/     → Shared utilities (each ≤5 files)
├── storage/        → Persistence adapters
└── api/            → Transport layer
```

At every level, a developer can scan and understand the structure in seconds.

### Pattern 2: Functions That Fit in Your Head

```go
// Bad: 80-line function with 6 levels of nesting
func ProcessOrder(ctx context.Context, req OrderRequest) (*OrderResult, error) {
    // ... 80 lines of interleaved validation, business logic,
    // database calls, error handling, and side effects
}

// Good: orchestration function with named steps
func ProcessOrder(ctx context.Context, req OrderRequest) (*OrderResult, error) {
    order, err := validateAndBuild(req)
    if err != nil {
        return nil, fmt.Errorf("validation: %w", err)
    }

    order, err = applyPricing(order)
    if err != nil {
        return nil, fmt.Errorf("pricing: %w", err)
    }

    result, err := persistOrder(ctx, order)
    if err != nil {
        return nil, fmt.Errorf("persist: %w", err)
    }

    return result, nil
}
// Each step is ~10-15 lines. The orchestration reads like a recipe.
```

### Pattern 3: Limit Function Parameters

```go
// Bad: 7 parameters — exceeds working memory
func CreateUser(name, email, phone, address, city, country, zip string) error

// Good: group related data
type Address struct {
    Street  string
    City    string
    Country string
    Zip     string
}

type NewUser struct {
    Name    string
    Email   string
    Phone   string
    Address Address
}

func CreateUser(u NewUser) error
```

### Pattern 4: Reduce Nesting Depth

```go
// Bad: deep nesting burns cognitive slots tracking "where am I?"
func process(items []Item) error {
    for _, item := range items {
        if item.Active {
            if item.Price > 0 {
                if item.Stock > 0 {
                    if err := sell(item); err != nil {
                        return err
                    }
                }
            }
        }
    }
    return nil
}

// Good: early returns flatten the logic
func process(items []Item) error {
    for _, item := range items {
        if !item.Active {
            continue
        }
        if item.Price <= 0 {
            continue
        }
        if item.Stock <= 0 {
            continue
        }
        if err := sell(item); err != nil {
            return err
        }
    }
    return nil
}
```

### Pattern 5: Naming is Compression

Good names compress complex concepts into single working-memory slots.

```go
// Bad: reader must decompress the meaning
d := time.Since(s).Seconds()
if d > 30 {
    // What is d? What is s? What's significant about 30?
}

// Good: names carry meaning
elapsed := time.Since(requestStart).Seconds()
if elapsed > requestTimeoutSeconds {
    return ErrTimeout
}
```

## Anti-Patterns

### ❌ The 500-Line Function

If a function doesn't fit on your screen, it doesn't fit in your head. Break it up.

### ❌ Abstraction for Abstraction's Sake

```go
// Over-abstraction ADDS cognitive load
type UserServiceFactoryProvider interface {
    GetUserServiceFactory() UserServiceFactory
}
// The reader now has to trace through 4 layers of indirection
// to find where the actual work happens
```

### ❌ Clever Variable Names

```go
// Single-letter variables outside of tiny loops
for i, v := range collection {
    r := transform(v)
    if r.s > t {
        // What is r? s? t? Every variable costs a cognitive slot
    }
}
```

## Exercises

### Exercise 1: Five Count
Open your project's root directory. Count items. Open your largest package. Count files. Open your largest file. Count functions. Where do you exceed five?

### Exercise 2: Function Compression
Find your longest function. Can you split it into an orchestration function that calls 3-5 named helper functions? Does readability improve?

### Exercise 3: The New Developer Test
Show a file from your project to someone who hasn't seen it. Time how long it takes them to explain what it does. If it's more than 2 minutes for a single file, cognitive load is too high.

---

**Key takeaway:** You can't increase working memory capacity. You can only decrease what your code demands of it. Every design decision should ask: "Does this reduce or increase the number of things someone needs to hold in their head?"

## Cross-Language Examples

### Python
```python
# Bad: too many parameters
def create_user(name, email, phone, address, city, country, zip_code, 
                role, department, manager_id, start_date):
    ...

# Good: group into data classes
@dataclass
class UserInfo:
    name: str
    email: str
    phone: str

@dataclass  
class Address:
    street: str
    city: str
    country: str
    zip_code: str

@dataclass
class Employment:
    role: str
    department: str
    manager_id: str
    start_date: date

def create_user(info: UserInfo, address: Address, employment: Employment):
    ...  # 3 parameters instead of 11
```

### TypeScript
```typescript
// Reduce nesting with early returns
// Bad
function process(items: Item[]) {
  for (const item of items) {
    if (item.active) {
      if (item.price > 0) {
        if (item.stock > 0) {
          sell(item);
        }
      }
    }
  }
}

// Good: flat and scannable
function process(items: Item[]) {
  for (const item of items) {
    if (!item.active) continue;
    if (item.price <= 0) continue;
    if (item.stock <= 0) continue;
    sell(item);
  }
}
```

## References

1. Miller, G. (1956). "The Magical Number Seven, Plus or Minus Two." *Psychological Review*, 63(2), 81–97. [Wikipedia](https://en.wikipedia.org/wiki/The_Magical_Number_Seven,_Plus_or_Minus_Two).
2. Cowan, N. (2001). "The magical number 4 in short-term memory." *Behavioral and Brain Sciences*, 24(1), 87–114. — Updated research suggests the limit is closer to 4±1.
3. Kennedy, B. "Project Structure." [Ardanlabs Wiki](https://github.com/ardanlabs/service/wiki/project-structure).

---

← [Prev: Package-Oriented Design](04-package-oriented-design.md) | [Table of Contents](../README.md) | [Next: API Design →](06-api-design.md)
