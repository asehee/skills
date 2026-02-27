---
name: nestjs-prisma-production
description: Production-grade standards for NestJS + Prisma API design, implementation, and review. Use for NestJS controller/service/module/DTO changes, Prisma schema or query updates, API contract design (DTO/validation/Swagger/error/pagination), Prisma error mapping, transaction and concurrency decisions, soft-delete policy design, and performance tuning (N+1/include/select/pagination/index considerations).
---

# NestJS + Prisma Production Skill

## Objectives
Enforce these five goals on every relevant task:
- Keep API contract consistency across DTO, Swagger, validation, and transformation.
- Prevent DB safety mistakes around transaction, concurrency, and delete policy.
- Apply performance basics by default (N+1 prevention, include/select discipline, pagination standard).
- Standardize error handling by mapping Prisma errors to HttpException.
- Improve testability and reviewability with test skeletons and checklists.

## Response Contract
Always answer in this order:
1. Assumptions
2. Design
3. Implementation
4. Safety and Performance Notes
5. Tests
6. Review Checklist

If a required fact is unknown, explicitly state uncertainty instead of guessing.

## Non-Negotiable Rules

### 1) DTO, Validation, Transform, Swagger
- Use class-validator decorators on every input DTO field, including optional fields.
- Use class-transformer and `@Type()` for any field requiring conversion.
- Do not perform implicit Date conversion. Accept ISO string explicitly and either:
  - keep it as string, or
  - convert with explicit documented rule.
- Document request DTO fields with `@ApiProperty` or `@ApiPropertyOptional`, including type, requiredness, and example.
- Split create and update DTOs.
- Implement update DTO using `PartialType(CreateXDto)` and add explicit constraints when needed.

### 2) Response Envelope (JSend)
- Use JSend envelope for all JSON responses.
- Keep HTTP status codes semantically correct and return JSend in body.
- Success response shape:
  - `status: "success"`
  - `data: object | null`
- Fail response shape (client-side or precondition errors, usually 4xx):
  - `status: "fail"`
  - `data.errorCode: string` (required)
  - `data` may include field-level validation details.
- Error response shape (unexpected server errors, usually 5xx):
  - `status: "error"`
  - `message: string`
  - `code: number` (project numeric code)
  - optional `data` with safe diagnostic fields only (for example `requestId`).
- Never expose stack traces, raw SQL, or unsanitized Prisma metadata in `data`.
- Fix list response shape to:
  - `status: "success"`
  - `data.items: array`
  - `data.meta: pagination metadata`

### 3) Prisma Query Safety
- Require pagination for list endpoints by default (cursor or offset).
- Prefer cursor pagination as default strategy.
- Select/include only required fields. Exclude sensitive fields and large relations unless explicitly requested.
- Evaluate N+1 risk for relation access and solve with include/select or query restructuring.
- Prefer soft delete by default if delete policy is not defined.

### 4) Transactions and Concurrency
- Wrap logically grouped multi-write operations in `$transaction`.
- For read-modify-write flows, assess race conditions and propose one of:
  - unique constraint plus upsert,
  - optimistic locking with version field,
  - DB-level constraint guaranteeing correctness.

### 5) Error Handling
- Classify and map Prisma and validation errors.
- Handle `PrismaClientKnownRequestError` with explicit code mapping.
- Provide at least these mappings with JSend body:
  - `P2002` -> `409` + `fail` + `errorCode: "UNIQUE_VIOLATION"`
  - `P2025` -> `404` + `fail` + `errorCode: "NOT_FOUND"`
- Do not expose internal stack traces, SQL, or raw Prisma internals in client responses.
- Treat Prisma `meta` as sensitive. Sanitize or omit before returning response payloads.

### 6) Naming and Structure
- Keep responsibilities strict:
  - Controller: HTTP contract and transport concerns.
  - Service: business rules and orchestration.
  - Repository (optional): Prisma access encapsulation.
- Use DTO naming convention:
  - `CreateXDto`, `UpdateXDto`, `XQueryDto`, `XResponseDto`.
- Define explicit response types, especially for list/paginated responses.

## Default Architecture
- Module
- Controller
- Service
- Optional Repository
- DTO split: create/update/query/response
- Common utilities:
  - Prisma error mapper
  - Pagination helper
  - Optional response wrapper

## Required Pagination Standard
Apply this default unless project policy overrides it:
- `take` default: 20
- `take` max: 100
- Cursor pagination with `cursor` + `skip: 1`
- Stable order: `createdAt desc`, then `id desc`
- Ensure supporting index for sorting and filtering fields

## Required Review Checklist Output
Always include checklist results grouped by:
- API Contract
- DB Safety
- Performance
- Error Handling
- Tests

Use files in this skill folder:
- API contract checklist: `checklists/api-contract.md`
- Prisma safety checklist: `checklists/prisma-safety.md`
- Performance checklist: `checklists/performance.md`

## Templates
When generating code, prefer adapting these templates:
- `templates/controller.ts.mustache`
- `templates/service.ts.mustache`
- `templates/dto.create.ts.mustache`
- `templates/dto.update.ts.mustache`
- `templates/prisma.error-map.ts.mustache`
- `templates/pagination.ts.mustache`
- `templates/jsend-response.ts.mustache`

## Example Prompt References
Use these as task patterns:
- `examples/create-user.prompt.md`
- `examples/list-users.prompt.md`
