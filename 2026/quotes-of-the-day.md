# Quotes of the day 2026

## 2026-12-14

> “All models are wrong, but some are useful.”

— **George E. P. Box**, statistician. The formulation is widely associated with his work on statistical model building, including *Empirical Model-Building and Response Surfaces* (1987).

**Explanation**

A model is an abstraction of reality, not reality itself.

This applies to software architecture, database design, statistical models, and system simulations.

For example:
- A database schema cannot represent every real-world business scenario.
- A microservices architecture cannot eliminate distributed-system complexity.
- A performance benchmark cannot perfectly reproduce production traffic.

The objective is not to build a perfect model. It is to build a model that captures the important properties of the problem and supports good decisions.

**Practical takeaway:** Know the assumptions and limitations of your models. Improve them when those limitations affect your decisions.

## 2026-12-15

> “The purpose of computing is insight, not numbers.”

— **Richard W. Hamming**, from the preface to *Numerical Methods for Scientists and Engineers* (1962). The quotation is also documented by the IEEE Computer Society's Computer Pioneers archive.

**Reflection**

Metrics, benchmark scores, query counts, and dashboards are instruments. They are not the outcome.

A system can process more requests per second while becoming less reliable. A team can close more tickets while delivering less user value. A database can have excellent query latency while answering the wrong business question.

Use measurements to understand a system and make decisions. Do not optimize a metric after it has stopped representing the goal.

**Practical takeaway:** For every metric, state the decision or insight it is meant to support.
## 2026-12-20

> “Simplicity is prerequisite for reliability.”

— **Edsger W. Dijkstra**, computer scientist.

**Explanation**

Complexity creates more states, interactions, and failure modes to reason about. A design with fewer moving parts is often easier to test, operate, debug, and change.

This does not mean choosing the shortest code or removing necessary safeguards. It means avoiding accidental complexity: duplicated sources of truth, unnecessary abstractions, hidden coupling, and configuration that nobody can explain.

**Practical takeaway:** Prefer the simplest design that satisfies the actual requirements. Add complexity only when a concrete need justifies its ongoing cost.
