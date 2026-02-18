# 04 — Package-Oriented Design

> "A package in Go is not a library, it's a unique unit of compilation, a unique unit of change, and a unique unit of deployment."

## The Mental Model

Architecture decay happens when boundaries erode. Package-oriented design uses **three firewalls** to prevent this:

1. **The Packaging Firewall** — Each package has a clear, singular purpose
2. **The Layering Firewall** — Dependencies flow in one direction only
3. **The Domain Firewall** — Business domains don't cross-contaminate

These aren't guidelines — they're walls. Code that crosses them should set off alarms.

## Why It Matters

Without strict package boundaries:
- A change in one package cascades unpredictably through the system
- Testing requires mocking half the codebase
- New team members can't understand where things belong
- "Just put it here for now" becomes permanent architecture

With strict boundaries:
- Each package can be understood, tested, and deployed independently
- Import graphs tell you the architecture at a glance
- New code has an obvious home
- Refactoring is contained

## The Four Layers

Every project should organize into four layers. **Imports only go down, never up.**

```
┌─────────────────────────┐
│         Api Layer        │  ← Entry points (HTTP handlers, CLI, gRPC)
├─────────────────────────┤
│         App Layer        │  ← Orchestration (use cases, workflows)
├─────────────────────────┤
│       Business Layer     │  ← Core logic (domain rules, validation)
├─────────────────────────┤
│       Storage Layer      │  ← Persistence (database, cache, files)
└─────────────────────────┘

    Imports flow DOWN only ↓
    
    Api → App → Business → Storage
    
    NEVER: Storage → Business ✗
    NEVER: Business → App ✗  
    NEVER: App → Api ✗
```

### What Lives Where

**Api Layer:** HTTP handlers, middleware, request/response encoding, input validation, authentication checks. This layer knows about HTTP, gRPC, CLI args. The rest of the system doesn't.

**App Layer:** Use cases and workflows. "Create an order" is an app-layer concept. It orchestrates business rules and storage calls. It doesn't know about HTTP.

**Business Layer:** Pure domain logic. Calculations, validation rules, state transitions. No I/O. No framework imports. If you can't test it with just Go's standard library, it doesn't belong here.

**Storage Layer:** Database queries, cache operations, file I/O, external API calls. This layer adapts the outside world to your domain types.

## Patterns

### Pattern 1: One Package, One Purpose

```
// Good: each package has a clear, singular purpose
user/           → User domain types and business rules
user/stores/    → User persistence (DB queries)
order/          → Order domain types and business rules  
order/stores/   → Order persistence

// Bad: packages defined by technical layer, not domain
models/         → All models for everything (god package)
services/       → All business logic for everything
repositories/   → All persistence for everything
```

### Pattern 2: The Foundation Package

Every project needs a foundation layer — your project's "standard library." These packages:
- Have **no** project-specific business logic
- Can be imported by **any** package
- Could theoretically be extracted into a standalone module
- Do **not** import from higher layers

```
foundation/
├── web/        → HTTP utilities, middleware primitives
├── logger/     → Structured logging  
├── validate/   → Input validation helpers
├── docker/     → Container utilities (testing)
└── keystore/   → Key/token management
```

### Pattern 3: Enforcing Import Direction

```go
// In your CI pipeline or pre-commit hooks, verify import rules:
//
// ✅ Allowed:
//   api/handlers → app/commands
//   app/commands → business/user
//   business/user → foundation/validate
//
// ❌ Blocked:
//   business/user → app/commands     (importing up)
//   business/user → api/handlers     (importing up two levels)
//   business/user → business/order   (cross-domain without app layer)
```

### Pattern 4: Interfaces Belong to the Consumer

```go
// The app layer defines what it needs from storage
// (NOT the other way around)

// In app/orderworkflow/
type OrderStore interface {
    Create(ctx context.Context, order Order) error
    FindByID(ctx context.Context, id string) (Order, error)
}

// In storage/orderdb/
// This package implements the interface but doesn't import it
type Store struct { db *sql.DB }

func (s *Store) Create(ctx context.Context, order Order) error { ... }
func (s *Store) FindByID(ctx context.Context, id string) (Order, error) { ... }

// The app layer depends on its own interface, not on storage
// Storage satisfies the interface implicitly (Go duck typing)
```

## Anti-Patterns

### ❌ Circular Dependencies

```
package A imports package B
package B imports package A
// Compile error in Go, but the design error happened long before the compiler caught it
// Fix: extract shared types into a lower-level package
```

### ❌ The `utils` Package

```
utils/
├── helpers.go      → What kind of helpers?
├── common.go       → Common to what?
└── misc.go         → The junk drawer of code
// If you can't name it precisely, you don't understand its purpose
```

### ❌ Business Logic in Handlers

```go
func HandleCreateOrder(w http.ResponseWriter, r *http.Request) {
    // Parsing request — correct, this belongs here
    var req OrderRequest
    json.NewDecoder(r.Body).Decode(&req)
    
    // Business logic — WRONG, this belongs in business layer
    if req.Total > 10000 {
        applyBulkDiscount(&req)
    }
    if req.Customer.IsVIP {
        waiveShippingFee(&req)
    }
    
    // Now testing this handler requires HTTP, but the real logic is pure calculation
}
```

## Exercises

### Exercise 1: Import Graph
Run `go mod graph` or use a tool to visualize your project's import graph. Do imports flow in one direction? Are there cycles? Which packages import the most other packages (these are your risk points)?

### Exercise 2: Package Purpose Statement
For every package in your project, write a one-sentence purpose statement. If you can't do it without using "and" — the package has more than one purpose. Split it.

### Exercise 3: Layer Violation Hunt
Grep your codebase for database imports (`database/sql`, your ORM) outside of storage packages. Grep for HTTP imports (`net/http`) outside of API packages. Each hit is a layer violation.

---

**Key takeaway:** Good architecture isn't about choosing the right framework. It's about maintaining the three firewalls ruthlessly. Every import is a dependency. Every dependency is a coupling. Every coupling is a future constraint.

## Cross-Language Examples

### Python
```python
# Python: modules and packages serve the same role
# project/
# ├── api/              ← Flask/FastAPI routes
# │   └── handlers.py
# ├── app/              ← Use cases / orchestration  
# │   └── order_workflow.py
# ├── domain/           ← Pure business logic (no I/O)
# │   ├── order.py
# │   └── pricing.py
# └── storage/          ← Database adapters
#     └── order_repo.py

# domain/pricing.py — ZERO imports from api, app, or storage
def calculate_total(items: list[LineItem]) -> int:
    return sum(item.unit_price * item.quantity for item in items)

# storage/order_repo.py — implements interface, doesn't import app
class OrderRepository:
    def save(self, order: Order) -> None: ...
    def find_by_id(self, order_id: str) -> Order | None: ...
```

### TypeScript
```typescript
// TypeScript: barrel exports enforce package boundaries
// src/
// ├── api/
// │   └── index.ts        ← Only exports handlers
// ├── app/
// │   └── index.ts        ← Only exports use cases
// ├── domain/
// │   └── index.ts        ← Only exports types + business logic
// └── storage/
//     └── index.ts        ← Only exports repository implementations

// domain/order.ts — no imports from api/ or storage/
export interface Order {
  id: string;
  items: LineItem[];
  total: number;
}

export function validateOrder(order: Order): ValidationResult {
  // Pure logic, no I/O
}
```

## References

1. Kennedy, B. "Package-Oriented Design." [Ardanlabs Wiki](https://github.com/ardanlabs/service/wiki/package-oriented-design).
2. Kennedy, B. "Modules." [Ardanlabs Wiki](https://github.com/ardanlabs/service/wiki/modules).
3. Martin, R. (2017). *Clean Architecture*. Prentice Hall. — The Dependency Rule: source code dependencies must point inward.

---

← [Prev: Error Handling](03-error-handling.md) | [Table of Contents](../README.md) | [Next: Cognitive Load →](05-cognitive-load.md)
