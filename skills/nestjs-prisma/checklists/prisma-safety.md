# Prisma Safety Checklist

- List APIs enforce pagination by default.
- Soft delete policy is implemented or explicitly overridden by project policy.
- Multi-write business operations use `$transaction`.
- Read-modify-write flows include race-condition mitigation.
- Unique constraints are aligned with domain rules.
- Prisma error mapping exists for at least `P2002` and `P2025`.
- Client response does not expose raw Prisma internals or stack traces.
