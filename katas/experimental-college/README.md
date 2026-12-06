# E(xperimental) College

## Description as proposed in Architectural Katas

Local college now offers unique non-credit courses in addition to the usual grad/undergrad courses, and they need a registration and payment system.

**Requirements:**

- Existing central student/class registry is NOT integratable — only HTTPS web form access allowed.
- Accept payments and track registrations.
- Non-credit registrations must be duplicated in the central registry, but not manually.
- Students enter the central registry if their payment succeeds.
- Updates and deletes from the central registry may be performed manually, but automation is preferred.
- Supported payment methods: credit card, bank account withdrawal, check or cash.
- Courses may have prerequisites.
- Students can request invoices, receipts and/or transcripts, which should be emailed.
- Multiple students can register for multiple classes within a single purchase.
- Administrators must have access to course lists and payments, but not to students' personal information.

## Primary architectural challenge

The primary architectural challenge is ensuring consistency between financial transactions and academic registrations while integrating with a constrained legacy system.

The proposed solution must accommodate asynchronous payment confirmation, independent registration outcomes, partial failures and compensating financial transactions without requiring structural modernization of the existing academic registry.

## Domain modeling

Three main domain entities have been identified, each with an independent lifecycle.

| Entity | Responsibility |
|---|---|
| Purchase | Represents the commercial transaction, grouping multiple registrations and tracking their overall outcome. |
| Payment | Manages the financial lifecycle, including payment processing, confirmation, failures and refunds. |
| Registration | Represents an individual student's enrollment in a specific class and its subsequent registration in the central academic system. |

### Domain relationships

- A purchase contains one or more registrations.
- A registration represents an individual student-class relationship.
- A purchase may involve multiple payment attempts.
- Each registration has an independent state machine.
- Successful payment is a prerequisite for academic registration.
- Payment confirmation does not imply registration confirmation.

## State machine modeling

The proposed design separates commercial, financial and academic lifecycles to avoid coupling their respective states and failure scenarios.

### Purchase

The purchase lifecycle encompasses:

- Purchase request.
- Synchronous prerequisite validation.
- Payment confirmation.
- Readiness for academic registration.
- Evaluation of individual registration outcomes.
- Refund processing when necessary.

The final purchase outcome depends on the results of its associated registrations.

### Payment

The payment lifecycle accommodates both electronic and non-electronic payment methods.

The state machine considers:

- Pending payments.
- Payment processing.
- In-person payments.
- Payments awaiting clearing.
- Payment confirmation.
- Payment declines.
- Technical processing failures.
- Refund processing and failure recovery.

Business declines and technical failures are treated differently. Technical failures may be eligible for automated retries, whereas definitive declines may require a new payment attempt initiated by the customer.

### Registration

Each registration within a purchase follows its own lifecycle.

The state machine considers:

- Central registration request.
- Registration confirmation.
- Registration rejection.
- Technical integration failure.
- Retry of recoverable failures.

Independent registration processing allows successful enrollments to be preserved even when other registrations within the same purchase fail.

## Business rules

### Course prerequisite validation

Course prerequisites are evaluated synchronously during checkout.

Prerequisite validation is treated as a business rule rather than a persistent lifecycle state.

The purchase can only proceed to payment when all selected course items satisfy their respective prerequisites.

**UX behavior:**

Display an inline validation error on ineligible course items and block checkout until the user removes them via the dismiss (×) action.

### Registration eligibility

Registrations must only be submitted to the central academic registry after successful payment confirmation.

Payment processing and academic registration are independent operations with distinct success criteria.

### Refund policy

The proposed design supports partial refunds at the registration level.

- A definitively failed registration triggers a refund for its corresponding amount.
- Successfully completed registrations are preserved by default.
- In the event of partial fulfillment, the customer may choose to cancel the remaining registrations and request a refund of the remaining eligible amount.

Refund processing must prevent duplicate reimbursements and preserve the history of the original financial transaction.

This policy is a proposed business assumption intended to improve the customer experience in partial fulfillment scenarios.

## Assumptions

### Legacy system extensibility

The development team has full autonomy to extend the existing legacy system through additive changes required to satisfy new business requirements, without refactoring its core architecture or disrupting existing functionalities.

The HTTPS web form access constraint remains in place unless explicitly waived by stakeholders.

### Prerequisite data availability

The information required to evaluate course prerequisites is assumed to be available through a synchronous lookup mechanism.

Temporary unavailability of this information must not be interpreted as academic ineligibility.

### Registration cancellation

Successfully completed registrations are assumed to be cancellable in the central academic registry, subject to the applicable business rules and legacy integration constraints.

### Partial fulfillment

A purchase is not required to behave as an atomic academic transaction.

Individual registrations may succeed or fail independently, with compensating financial operations applied when necessary.

## Design boundaries

- The existing central academic registry must be preserved.
- Legacy extensions must be additive rather than structural.
- Purchase, payment and registration lifecycles must remain logically independent.
- Administrative access must respect the student personal information restriction.
- Document generation and email delivery responsibilities remain to be explored.
- Detailed integration mechanisms, persistence technologies, messaging infrastructure and deployment topology have not yet been defined.
- Numerical performance requirements, expected workloads, retry policies and service-level objectives are not specified by the Kata.

All assumptions and business policies introduced beyond the original requirements remain subject to stakeholder validation.

## Current design status

- [x] Requirements analysis
- [x] Architectural constraints identification
- [x] Business rules and assumptions
- [x] Domain modeling
- [x] State machine modeling
- [ ] Domain event identification
- [ ] Synchronous and asynchronous interaction modeling
- [ ] High-level architecture
- [ ] Integration strategy
- [ ] Resilience and non-functional requirements
- [ ] Architecture Decision Records

## Next steps

Identify the domain events that connect the purchase, payment and registration lifecycles.

Evaluate event-driven communication and fan-out as potential mechanisms for decoupling academic registration, financial processing, document generation and notifications.

Architectural patterns and technology choices will be evaluated based on domain requirements rather than selected upfront.