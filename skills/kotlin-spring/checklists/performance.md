# Performance Checklist

- N+1 risk is reviewed for relation reads.
- Fetch strategy is explicit (fetch join/entity graph/projection).
- Dynamic or complex list queries use QueryDSL (or equivalent) instead of ad-hoc string queries.
- Selected fields are minimal for API contract.
- Pagination strategy is justified (keyset preferred).
- Sort and filter fields are index-backed.
- Page size defaults and max limits are enforced (20/100).
