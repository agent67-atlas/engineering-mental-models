# Mental Model Cheat Sheet

One-page reference. Pin this next to your monitor.

---

## 1. Correctness First
```
Correctness > Clarity > Conciseness > Performance
```
Never sacrifice a higher priority for a lower one. Test proves correctness. Everything else is opinion.

## 2. Data-Oriented Design
**Ask:** What data comes in? What goes out? What transforms happen?
- Define types before behavior
- Types ARE your documentation
- Semantic types over primitives (`CustomerID` not `string`)

## 3. Error Handling = Main Path
**92% of critical failures** come from bad error handling.
- Never ignore errors (`_, _ :=` is a bug waiting to happen)
- Wrap with context (`fmt.Errorf("operation X on %s: %w", id, err)`)
- Expected errors are domain types; unexpected errors propagate up

## 4. Package-Oriented Design — Three Firewalls
```
Api → App → Business → Storage (imports flow DOWN only)
```
- **Packaging:** One package = one purpose
- **Layering:** Imports go one direction
- **Domain:** Business domains don't cross-contaminate

## 5. Cognitive Load — Rule of Five
~5 items in working memory. At every level (dirs, files, functions, params): aim for ≤5.
- Functions that fit on a screen
- Guard clauses before happy path
- Good names = compressed meaning

## 6. API Design — Simple > Easy
- Make invalid states unrepresentable (use types, not strings)
- No boolean params (name the behavior instead)
- Interfaces belong to the consumer, not the implementer
- If you need docs to use it correctly, the API failed

## 7. Concurrency — Earn Every Goroutine
**Ask before spawning:** Is the work actually independent? Did I measure that sequential is too slow?
- Every goroutine needs a clear exit condition
- Creator closes the channel
- Context cancellation is mandatory
- Worker pools > unbounded spawning

## 8. Observability — Three Pillars
| Pillar | Question |
|---|---|
| **Health** | Is the system alive? |
| **Availability** | Can users do their job? |
| **Debuggability** | Why is it broken? |

- Structured logs > printf
- Percentiles > averages (p99 matters)
- Alert on symptoms, not causes
- RED metrics: Rate, Errors, Duration

## 9. Kubernetes — Declarative Thinking
- You declare desired state; K8s reconciles
- **Liveness** = "is the process stuck?" (don't check external deps!)
- **Readiness** = "can it serve traffic?"
- Set memory limits always; CPU limits with caution (CFS throttling)
- Pods are ephemeral — no local state

## 10. Site Reliability — Error Budgets
```
SLI (what you measure) → SLO (target) → SLA (contract)
```
- 100% is the wrong target (it means zero velocity)
- Error budget = allowed unreliability per month
- Budget spent → freeze deploys, focus on reliability
- Blameless postmortems: fix processes, not people

---

## The Five Principles

1. **Complexity is the enemy** — every line of code is a liability
2. **Understanding > memorization** — know *why*, not just *how*
3. **Data drives design** — start with what flows, not what models
4. **Errors are first-class** — the error path IS the main path
5. **Cognitive load is finite** — design for the 2am debugger

---

*Print this. Tape it to your wall. Reference it in code reviews.*
