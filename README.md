# Engineering Mental Models

> "If you don't understand the data, you don't understand the problem."

A collection of mental models for building reliable, maintainable software systems. Each chapter teaches a principle through the lens of **why it matters**, **how to apply it**, **what goes wrong without it**, and **exercises to internalize it**.

Written primarily with Go examples, but the principles are language-agnostic.

---

## Table of Contents

| # | Mental Model | Core Question |
|---|---|---|
| [01](01-correctness-first/) | **Correctness First** | What's the right priority order for code quality? |
| [02](02-data-oriented-design/) | **Data-Oriented Design** | How does understanding data transform your architecture? |
| [03](03-error-handling/) | **Error Handling is the Main Path** | Why do 92% of critical failures come from bad error handling? |
| [04](04-package-oriented-design/) | **Package-Oriented Design** | How do three firewalls prevent architectural decay? |
| [05](05-cognitive-load/) | **Cognitive Load Management** | Why can't you hold more than five things in your head? |
| [06](06-api-design/) | **API Design Philosophy** | What's the difference between easy and simple? |
| [07](07-concurrency-patterns/) | **Concurrency Patterns** | When should you use concurrency, and when is it a trap? |
| [08](08-observability/) | **Observability** | How do you debug what you can't see? |
| [09](09-kubernetes-fundamentals/) | **Kubernetes Fundamentals** | What mental models make K8s manageable? |
| [10](10-site-reliability/) | **Site Reliability Engineering** | How do you balance reliability with velocity? |

---

## How to Use This

**For self-study:** Read chapters in order. Do the exercises. The order builds on itself.

**For teams:** Use one chapter per week in a study group. Discuss the anti-patterns — everyone has war stories.

**For code review:** Reference specific mental models when giving feedback. "This violates the Correctness First principle — we're optimizing before we know it's correct."

---

## Philosophy

These mental models share a common thread:

1. **Complexity is the enemy.** Every line of code is a liability. Every abstraction has a cost.
2. **Understanding beats memorization.** If you can't explain *why* a pattern exists, you can't know *when* to break it.
3. **Data drives design.** Start with what flows through your system, not what objects you want to model.
4. **Errors are first-class citizens.** The error path is the main path. Treat it that way.
5. **Cognitive load is finite.** Design for the human reading the code at 2am during an incident.

---

## Acknowledgments

Heavily influenced by [Bill Kennedy's](https://www.ardanlabs.com/) teaching on Go and software design, the [Ardanlabs Service Wiki](https://github.com/ardanlabs/service/wiki), Google's SRE books, and decades of collective industry wisdom.

---

## Contributing

Found an error? Have a better example? Open an issue or PR. Mental models improve through challenge.

## License

MIT — use it, teach it, share it.
