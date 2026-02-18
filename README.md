# Engineering Mental Models

> *"If you don't understand the data, you don't understand the problem."*

A comprehensive developer guide for building reliable, maintainable software systems. Language-agnostic principles with practical examples across Go, Python, TypeScript, Rust, and more.

**This is not a reference manual — it's a thinking framework.** Each mental model teaches you *how to reason* about software problems so you make better decisions instinctively.

---

## How to Use This Guide

### For New Developers (Onboarding)
Read the chapters in order over 2-3 weeks. Do every exercise. Discuss with your team.

### For Teams (Study Groups)
One chapter per week. Each person reads beforehand, then discuss the anti-patterns — everyone has war stories. Use the exercises as pair programming prompts.

### For Code Review
Reference specific mental models when giving feedback: *"This violates the Correctness First principle — we're optimizing before we know it's correct."*

### For Tech Leads
Use as an alignment tool. When the team shares mental models, code reviews become faster and design discussions become more productive.

---

## Table of Contents

### Foundation (Start Here)
| # | Mental Model | Core Question |
|---|---|---|
| [01](guide/01-correctness-first.md) | **Correctness First** | What's the right priority order for code quality? |
| [02](guide/02-data-oriented-design.md) | **Data-Oriented Design** | How does understanding data transform your architecture? |
| [03](guide/03-error-handling.md) | **Error Handling** | Why do 92% of critical failures come from bad error handling? |

### Architecture
| # | Mental Model | Core Question |
|---|---|---|
| [04](guide/04-package-oriented-design.md) | **Package-Oriented Design** | How do three firewalls prevent architectural decay? |
| [05](guide/05-cognitive-load.md) | **Cognitive Load** | Why can't you hold more than five things in your head? |
| [06](guide/06-api-design.md) | **API Design** | What's the difference between easy and simple? |

### Systems
| # | Mental Model | Core Question |
|---|---|---|
| [07](guide/07-concurrency-patterns.md) | **Concurrency Patterns** | When should you use concurrency, and when is it a trap? |
| [08](guide/08-observability.md) | **Observability** | How do you debug what you can't see? |
| [09](guide/09-kubernetes-fundamentals.md) | **Kubernetes Fundamentals** | What mental models make K8s manageable? |
| [10](guide/10-site-reliability.md) | **Site Reliability** | How do you balance reliability with velocity? |

### Quick Reference
- [Mental Model Cheat Sheet](guide/cheat-sheet.md) — One-page summary of all models
- [Code Review Checklist](guide/code-review-checklist.md) — Apply mental models during review
- [Further Reading](guide/further-reading.md) — Curated resources with annotations

---

## Core Philosophy

These mental models share five principles:

1. **Complexity is the enemy.** Every line of code is a liability. Every abstraction has a cost. Simplicity is a feature you actively maintain.

2. **Understanding beats memorization.** If you can't explain *why* a pattern exists, you can't know *when* to break it.

3. **Data drives design.** Start with what flows through your system, not what objects you want to model.

4. **Errors are first-class citizens.** The error path is the main path. Treat it that way.

5. **Cognitive load is finite.** Design for the human reading the code at 2am during an incident.

---

## Language Agnostic

While many examples use Go, **every mental model applies across languages:**

| Mental Model | Go | Python | TypeScript | Rust | Java |
|---|---|---|---|---|---|
| Correctness First | ✅ | ✅ | ✅ | ✅ | ✅ |
| Data-Oriented Design | ✅ | ✅ | ✅ | ✅ | ✅ |
| Error Handling | ✅ | ✅ | ✅ | ✅ | ✅ |
| Package Design | ✅ | ✅ (modules) | ✅ (modules) | ✅ (crates) | ✅ (packages) |
| Cognitive Load | ✅ | ✅ | ✅ | ✅ | ✅ |
| API Design | ✅ | ✅ | ✅ | ✅ | ✅ |

The language changes. The thinking doesn't.

---

## Acknowledgments & Sources

This guide synthesizes wisdom from:
- **Bill Kennedy** — [Ardanlabs Service Wiki](https://github.com/ardanlabs/service/wiki) and Go training
- **Rob Pike** — Concurrency principles, Go design philosophy
- **Google SRE Team** — [Site Reliability Engineering](https://sre.google/sre-book/table-of-contents/) book
- **Ding Yuan et al.** — ["Simple Testing Can Prevent Most Critical Failures"](https://www.usenix.org/system/files/conference/osdi14/osdi14-paper-yuan.pdf) (OSDI '14)
- **George Miller** — ["The Magical Number Seven"](https://en.wikipedia.org/wiki/The_Magical_Number_Seven,_Plus_or_Minus_Two) (1956)
- **Rich Hickey** — ["Simple Made Easy"](https://www.infoq.com/presentations/Simple-Made-Easy/) (Strange Loop 2011)
- **Janna Dogan** — ["Health, Availability, Debuggability"](https://medium.com/observability/health-availability-debuggability-5b0ab300b35c)
- **Mike Acton** — ["Data-Oriented Design and C++"](https://www.youtube.com/watch?v=rX0ItVEVjHc) (CppCon 2014)
- **Tammy Bryant Butow** — [SRE for Kubernetes](https://tammybutow.medium.com/site-reliability-engineering-for-kubernetes-b52877c70fb7)

---

## Contributing

Found an error? Have a better example? Open an issue or PR. Mental models improve through challenge.

## License

MIT — use it, teach it, share it.
