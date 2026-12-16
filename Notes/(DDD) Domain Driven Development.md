---

---
**Tags:** #development #development-approach
**Date:** 12-11-2026

Domain-Driven Design (DDD) is a software design approach that focuses on modeling software to match a domain, guided by input from that domain's experts. DDD rejects the idea of a single unified model; instead it divides a large system into **bounded contexts**, each with its own model. The focus is on collaborating with domain experts to create software that accurately reflects real-world business processes.

- **Domain** — the specific problem area the software is built to solve, such as banking, e-commerce, or healthcare.
- **Driven** — the design is guided by business requirements and domain knowledge, not only technical considerations.
- **Design** — planning the structure, components, and interactions of the system to meet both business and technical needs.

DDD's central claim: **the code's structure should mirror how domain experts (not programmers) talk about the business.** Instead of organizing code around technical layers only (controllers, services, DB tables), you organize around _domain concepts_ — Merchant, Booking, Resource — and the language used in code should match the language a merchant-support person would use in a meeting.

That's it. Everything else (entities, value objects, aggregates) is just vocabulary for talking precisely about those domain concepts.