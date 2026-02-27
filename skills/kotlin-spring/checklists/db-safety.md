# DB Safety Checklist

- Transaction boundary is defined at service layer (`@Transactional`).
- Read-only use cases use `@Transactional(readOnly = true)`.
- Multi-write business operations are atomic.
- Read-modify-write flows include race-condition mitigation (`@Version`, constraints, or retry policy).
- Unique constraints are aligned with domain rules.
- Soft delete policy is implemented or explicitly overridden.
- Exception mapping covers unique violation and not-found.
