# System Design Foundations

System design turns business requirements into system behavior, measurable targets and architectural decisions. The hotel booking example below uses hypothetical numbers.

## Requirements Discovery

**Functional requirements** describe what the system does, such as searching availability, booking and cancelling.

**Non-functional requirements** describe quality targets and constraints, such as latency, availability and security.

**Business invariant** — A room must never have two active bookings for the same night.

### Business goals

A business goal describes the outcome the customer wants. A request for a booking system is a proposed solution. Low bookings are the observed problem.

Ask when bookings are low and what might cause the drop. Difficulty reaching the hotel and long waits are hypotheses to validate with customers and booking data.

**Success metric** — The number of direct bookings per month.

**Baseline and target** — Agree on the current count and desired count. For example, moving from 200 to 260 direct bookings represents a 30% increase.

**Data source** — Use booking records or a dashboard backed by those records. Logs can help investigate failures.

Compare similar periods and account for promotions and seasonality before attributing an increase to the system.

### Discovery

- Identify users and successful outcomes.
- Clarify unacceptable failures, existing integrations and deadlines.
- Confirm whether bookings reserve specific rooms or pooled room types.

This design assumes specific rooms.

### Measurable targets

Example search target — 95% of successful requests complete within 300 ms over an agreed measurement window.

Agree on the measurement point and expected load. Track failed requests separately.

### Discovery example

| Customer statement or question | What it clarifies |
| --- | --- |
| We want more direct bookings. | Business goal |
| Guests can search, book and cancel. | Functional requirements |
| Search should return within 300 ms at p95. | Proposed performance target |
| A room cannot be booked twice for the same night. | Business rule |
| Payments are handled by an existing provider. | Integration constraint |
| Is payment processing included in the first release? | Open scope question |

Agree on a baseline and target for the direct booking rate before using it as a success criterion. The statements above are hypothetical customer answers.

## Capacity estimation

**Average rate** — 100,000 searches per day / 86,400 seconds ≈ 1.16 searches/sec.

**Peak rate** — Assuming a 10× peak, 1.16 × 10 ≈ 11.6 searches/sec.

![Bar chart comparing an average of 1.16 searches per second with an assumed peak of 11.6](assets/search-traffic.svg)

User count alone cannot establish request rate. Measure peak traffic, request mix, payload size and database work per request before sizing resources.

## Architecture and data flow

![Client requests pass through search and booking modules to PostgreSQL](assets/architecture.svg)

**Initial design** — A modular monolith with PostgreSQL. Search and booking have separate modules within the application.

### Search

Read availability and return candidate rooms. Availability remains provisional until the booking commits.

### Booking

1. Validate dates and authorization.
2. Insert the reservation and nightly allocations in one transaction.
3. Enforce a unique key on non-null room and date columns in the active allocation table.
4. Roll back the transaction and return a conflict if any night is already allocated.

A June 10–12 stay allocates June 10 and 11. Checkout is exclusive.

### Cancellation

Remove active allocations and update reservation state in one transaction. Retain reservation history separately.

## Alternatives and trade-offs

| Option | Benefit | Cost or condition |
| --- | --- | --- |
| Modular monolith | Simple deployment and local transactions | Shared deployment and scaling |
| Microservices | Independent deployment and scaling | Network failures and cross-service coordination |
| Search cache | Can reduce repeated read work | Stale availability and invalidation |
| Database constraints | Enforce uniqueness at the write boundary | Contention on popular inventory |

Add a search cache if profiling identifies a read bottleneck. Validate inventory in the booking transaction regardless of cache freshness.

## Failure and security review

### Retry after timeout

A booking may commit before the client receives its response. Scope an idempotency key to the caller and operation, and persist the outcome atomically with the booking. Reject reuse with a different payload. Define key retention and concurrent retry behavior.

### Authorization and privacy

Authorize booking reads and cancellations. Avoid logging payment details or unnecessary personal data.

### Observability

Monitor search latency percentiles, error rates, booking conflicts and database saturation. Classify inventory conflicts separately from service failures.

### Validation

Test concurrent bookings, partial allocation rollback, cancellation and retries after a lost response. These tests have not been executed here.

## Decision and review triggers

**Decision** — Start with a modular monolith and PostgreSQL for the assumed initial scope.

**Review triggers** — Revisit the decision when measured load, team ownership or independent deployment needs justify additional complexity.

Validate peak workload and latency targets with a representative load test before production.

## Practice

1. A customer says the service has one million users and must be fast. What would you clarify first and why?
2. How would the inventory invariant change if customers booked a room type instead of a specific room?
3. What happens if a booking commits but its response never reaches the client?

## References

- [Google SRE, Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [PostgreSQL, Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL, Index Uniqueness Checks](https://www.postgresql.org/docs/17/index-unique-checks.html)
