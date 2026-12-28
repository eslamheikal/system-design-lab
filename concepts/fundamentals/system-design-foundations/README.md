# System Design Foundations

## Problem and motivation

System design translates a business problem into a system with explicit behavior, measurable targets and defensible decisions. Begin with the user journey and constraints before choosing infrastructure. This article uses a hypothetical hotel booking service. All numbers are assumptions for teaching, not production measurements.

## Requirements and discovery

Functional requirements describe actions such as searching availability, booking and cancelling. Non-functional requirements describe qualities and constraints such as latency, availability and security. A business invariant can be stronger than a performance target. A room must never have two active bookings for the same night.

Ask who uses the system, what constitutes success, which failures are unacceptable, and what existing integrations or deadlines constrain delivery. Clarify whether inventory is a specific room or a room type with pooled capacity. The design below assumes specific rooms.

Turn vague goals into measurable objectives. For example, propose that 95% of successful search requests complete within 300 ms over a defined measurement window. Agree on the measurement point, treatment of failures and expected load with the customer. Track errors separately to avoid hiding failed requests.

## Capacity estimation

Assume 100,000 searches per day. Dividing by 86,400 seconds gives approximately 1.16 searches per second on average. A hypothetical 10x peak is about 12 searches per second. User count alone cannot establish request rate. Measure peak arrival rate, request mix, payload sizes and database work per request before sizing resources.

![Bar chart comparing an average of 1.16 searches per second with an assumed peak of 11.6](assets/search-traffic.svg)

## Architecture and data flow

![Client requests pass through search and booking modules to PostgreSQL](assets/architecture.svg)

Start with a modular monolith and PostgreSQL. Separate search and booking logic within the application. A search reads availability and returns candidate rooms. A booking validates dates and authorization, then inserts the reservation and its nightly allocations in one database transaction. Availability from search is advisory until the booking commits.

For a stay from June 10 to June 12, allocate June 10 and June 11, with checkout exclusive. Enforce a unique key on non-null room and date columns in the active allocation table. Concurrent transactions attempting the same allocation cannot both commit it. Roll back the entire booking if any night conflicts and return a conflict response for that condition. Cancellation removes the allocations and updates reservation state atomically. Keep reservation history separately from active allocations.

## Alternatives and trade-offs

| Option | Benefit | Cost or condition |
| --- | --- | --- |
| Modular monolith | Simple deployment and local transactions | Shared deployment and scaling |
| Microservices | Independent deployment and scaling | Network failures and cross-service coordination |
| Search cache | Can reduce repeated read work | Stale availability and invalidation |
| Database constraints | Enforce uniqueness at the write boundary | Contention on popular inventory |

A cache may help search after profiling demonstrates a bottleneck. Always validate inventory at the authoritative write boundary.

## Failure and security review

A client may retry after a timeout even though the booking committed. Use an idempotency key scoped to the caller and operation, persist the outcome atomically with the booking, and reject reuse with a different payload. Define retention and concurrent handling before implementation. Enforce authorization on booking reads and cancellations. Avoid logging payment details or unnecessary personal data.

Monitor search latency percentiles, error rates, booking conflicts and database saturation. Distinguish expected inventory conflicts from service failures. Test concurrent bookings, partial allocation rollback, cancellation and retry after a lost response. These are proposed tests and have not been executed here.

## Decision and review triggers

Choose the monolith and relational database for the assumed initial scope. Revisit the decision if measured load, team ownership or independent deployment needs justify additional complexity. Validate the peak workload and latency target with a representative load test before production.

## Practice

1. A customer says the service has one million users and must be fast. What would you clarify first and why?
2. How would the inventory invariant change if customers book a room type instead of a specific room?
3. What happens if a booking commits but its response never reaches the client?

## References

- [Google SRE, Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [PostgreSQL, Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL, Index Uniqueness Checks](https://www.postgresql.org/docs/17/index-unique-checks.html)
