# 02 — Data-Oriented Design

> "If you don't understand the data, you don't understand the problem."

## The Mental Model

Every software system exists to transform data. Not to model objects. Not to implement patterns. To take data in one shape and produce data in another shape.

**Data-Oriented Design** starts with the question: *What data flows through this system, and how does it change?*

This is fundamentally different from Object-Oriented Design, which starts with: *What entities exist in this domain?*

The difference matters because:
- Data transformations are testable, composable, and understandable
- Object hierarchies are fragile, coupled, and often model the programmer's assumptions rather than reality

## Why It Matters

When you design around data:
- Your types represent real transformations, not hypothetical taxonomies
- Your functions have clear inputs and outputs
- Your tests verify actual behavior, not mock interactions
- Your architecture follows how information actually moves

When you design around objects first:
- You build inheritance trees that don't match reality
- You create abstractions before you understand what varies
- You end up with "Manager", "Handler", "Service" classes that do everything
- Refactoring means untangling a web of dependencies

## Patterns

### Pattern 1: Define the Data First

Before writing any code, answer these questions:
1. What data comes in?
2. What data goes out?
3. What transformations happen in between?

```go
// Start with the data, not the behavior
type OrderRequest struct {
    CustomerID string
    Items      []LineItem
    CouponCode string
}

type LineItem struct {
    ProductID string
    Quantity  int
    UnitPrice int // cents, not float
}

type OrderResult struct {
    OrderID    string
    Total      int
    Discount   int
    Tax        int
    FinalTotal int
}

// Now the transformation is clear:
// OrderRequest → validate → calculate → persist → OrderResult
```

### Pattern 2: Types Are Your Documentation

Good type definitions tell the reader what the system does without reading a single function.

```go
// These types tell a complete story:
type RawEvent struct {
    Source    string
    Payload  []byte
    Received time.Time
}

type ParsedEvent struct {
    Source    string
    Type     string
    Data     map[string]any
    Received time.Time
    Parsed   time.Time
}

type EnrichedEvent struct {
    ParsedEvent
    UserID    string
    SessionID string
    GeoIP     Location
    Enriched  time.Time
}

// The pipeline is obvious: Raw → Parsed → Enriched
// Each type represents a stage of transformation
```

### Pattern 3: Semantic Types Over Primitives

Don't pass raw strings and ints around. Give your data meaning.

```go
// Bad: What does this mean?
func ProcessPayment(s string, i int, s2 string) error

// Good: The types explain intent
type CustomerID string
type Amount int  // cents
type Currency string

func ProcessPayment(customer CustomerID, amount Amount, currency Currency) error
```

### Pattern 4: Separate Data from Behavior

Data structures should be inert. Functions transform them. Don't hide data transformations inside methods.

```go
// Data: just fields
type Temperature struct {
    Celsius float64
    Station string
    Time    time.Time
}

// Transformation: explicit function
func ToFahrenheit(t Temperature) float64 {
    return t.Celsius*9/5 + 32
}

// Aggregation: explicit function
func DailyAverage(readings []Temperature) float64 {
    if len(readings) == 0 {
        return 0
    }
    var sum float64
    for _, r := range readings {
        sum += r.Celsius
    }
    return sum / float64(len(readings))
}
```

## Anti-Patterns

### ❌ Designing Types Around Behavior

```go
// The OOP trap: modeling what things "do" instead of what they "are"
type Animal interface {
    Speak() string
    Move() string
}

// Six months later: "Does a fish Speak()? Does a tree Move()?"
// The hierarchy breaks because it modeled assumptions, not data.
```

### ❌ God Structs

```go
// A type that tries to represent everything
type User struct {
    ID, Name, Email, Phone, Address string
    Orders []Order
    Payments []Payment
    Preferences map[string]string
    Sessions []Session
    AuditLog []AuditEntry
    // ... 40 more fields
}
// This isn't a data type — it's a database dump.
// Split by transformation boundary.
```

### ❌ Ignoring Data Flow

```go
// When you don't think about data flow, you get circular dependencies:
// package orders imports package users
// package users imports package notifications  
// package notifications imports package orders  ← cycle!

// Data-oriented fix: each package owns its input/output types
// Transformations flow in one direction
```

## Exercises

### Exercise 1: Data Flow Diagram
Pick a feature you've built recently. Draw the data flow: what comes in, what transformations happen, what goes out. Can you represent each stage as a distinct type?

### Exercise 2: Type Audit
Look at your largest struct. How many of those fields are used together? Can you split it into smaller types that each represent a specific transformation stage?

### Exercise 3: Primitive Hunt
Search your codebase for functions that take more than two `string` or `int` parameters. Replace them with semantic types. Does the code become self-documenting?

---

**Key takeaway:** Start every design with the data. Let the data tell you what the architecture should be. If your types are right, the functions almost write themselves.
