# Performance Checklist

- `select`/`include` only request required fields.
- N+1 risk is checked where relations are read.
- Pagination order is stable and index-friendly.
- `where` and `orderBy` fields are backed by indexes where needed.
- Offset pagination is justified if used on large tables.
- Cursor pagination defaults are applied (`take` default 20, max 100, cursor + skip: 1).
