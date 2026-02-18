# Further Reading

Curated resources organized by topic. Each includes why it matters.

---

## Software Design & Architecture

| Resource | Type | Why Read It |
|---|---|---|
| [Ardanlabs Service Wiki](https://github.com/ardanlabs/service/wiki) | Wiki | The foundation for this entire guide. Practical, opinionated, battle-tested. |
| [Simple Made Easy](https://www.infoq.com/presentations/Simple-Made-Easy/) — Rich Hickey | Talk (36 min) | The best explanation of why "easy" and "simple" are different things. Changes how you think about abstraction. |
| [A Philosophy of Software Design](https://web.stanford.edu/~ouster/cgi-bin/book.php) — John Ousterhout | Book | Complexity as the root cause of software problems. Tactical vs strategic programming. |
| [Data-Oriented Design and C++](https://www.youtube.com/watch?v=rX0ItVEVjHc) — Mike Acton, CppCon 2014 | Talk (60 min) | The foundational talk on thinking data-first. Applicable far beyond C++. |
| [Data-Oriented Design](https://www.dataorienteddesign.com/dodbook/) — Richard Fabian | Book (free) | Deep dive into designing around data transformations. |

## Error Handling & Reliability

| Resource | Type | Why Read It |
|---|---|---|
| [Simple Testing Can Prevent Most Critical Failures](https://www.usenix.org/system/files/conference/osdi14/osdi14-paper-yuan.pdf) — Yuan et al. | Paper (OSDI '14) | The study behind the 92% statistic. Short, accessible, and convincing. Every developer should read it. |
| [How to Design a Good API](https://www.youtube.com/watch?v=aAb7hSCtvGw) — Josh Bloch | Talk (60 min) | Timeless principles from the designer of Java's Collections framework. |

## Go Specifically

| Resource | Type | Why Read It |
|---|---|---|
| [The Go Programming Language](https://www.gopl.io/) — Donovan & Kernighan | Book | The definitive Go book. Chapters 8-9 on concurrency are essential. |
| [Concurrency is not Parallelism](https://go.dev/blog/waza-talk) — Rob Pike | Talk (30 min) | Clears up the #1 misconception about goroutines. |
| [Go Proverbs](https://go-proverbs.github.io/) — Rob Pike | Reference | Pithy design principles. "A little copying is better than a little dependency." |

## Site Reliability & Operations

| Resource | Type | Why Read It |
|---|---|---|
| [Site Reliability Engineering](https://sre.google/sre-book/table-of-contents/) — Google | Book (free) | The SRE bible. Start with chapters 1-4 (SLOs, error budgets, risk). |
| [SLIs, SLOs, SLAs, oh my!](https://www.youtube.com/watch?v=tEylFyxbDLE) — Fong-Jones & Vargo | Talk (45 min) | Practical guide to setting up SLOs. Better than reading about it. |
| [SRE for Kubernetes](https://tammybutow.medium.com/site-reliability-engineering-for-kubernetes-b52877c70fb7) — Tammy Bryant Butow | Article | Bridges SRE theory with K8s practice. |

## Kubernetes & Infrastructure

| Resource | Type | Why Read It |
|---|---|---|
| [Kubernetes For Everyone](https://docs.google.com/document/d/1p4ZYQYM2VrMCR8K3T68JOMzWHlV-C8Jogrl9Ces77OA/edit) — Pavan Belagatti | Guide | Accessible intro that builds the right mental models. |
| [Liveness Probes are Dangerous](https://srcco.de/posts/kubernetes-liveness-probes-are-dangerous.html) | Article | Critical reading before configuring any probe. Prevents a common outage pattern. |
| [CFS Bandwidth Control](https://www.kernel.org/doc/html/v5.6/scheduler/sched-bwc.html) — kernel.org | Docs | How CPU limits actually work. Explains why your app is slow despite "low CPU usage." |
| [Using Prometheus to Avoid Disasters with K8s CPU Limits](https://aws.amazon.com/blogs/containers/using-prometheus-to-avoid-disasters-with-kubernetes-cpu-limits/) — Shane Corbett | Article | Practical guide to detecting CPU throttling. |
| [73,000 Pods a Day](https://www.youtube.com/watch?v=NqtfDy_KAqg) — Corbett & Reed | Talk | Real-world lessons from running K8s at scale. |
| [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/) | Reference | Bookmark this. You'll use it daily. |
| [Introduction to Terraform](https://www.youtube.com/watch?v=H0EQR3LGRz0) — Matthew Sanabria | Talk | Practical intro to infrastructure as code. |

## Observability

| Resource | Type | Why Read It |
|---|---|---|
| [Health, Availability, Debuggability](https://medium.com/observability/health-availability-debuggability-5b0ab300b35c) — Janna Dogan | Article | Reframes observability from "monitoring" to three distinct concerns. |
| [Distributed Systems Observability](https://www.oreilly.com/library/view/distributed-systems-observability/9781492033431/) — Cindy Sridharan | Book (free) | Comprehensive guide to the three pillars. |
| [OpenTelemetry Docs](https://opentelemetry.io/docs/) | Docs | The standard for instrumentation across languages. |

## Cognitive Science

| Resource | Type | Why Read It |
|---|---|---|
| [The Magical Number Seven](https://en.wikipedia.org/wiki/The_Magical_Number_Seven,_Plus_or_Minus_Two) — George Miller, 1956 | Paper | The original research on working memory limits. |

---

## Reading Order Recommendation

If you're pressed for time, read these in order:

1. **Simple Testing Can Prevent Most Critical Failures** (paper, 15 min) — Changes how you think about errors
2. **Simple Made Easy** (talk, 36 min) — Changes how you think about design
3. **Ardanlabs Service Wiki** (wiki, 2 hours) — The practical application
4. **SRE Book, Chapters 1-4** (book, 2 hours) — The operational mindset

Everything else deepens these foundations.
