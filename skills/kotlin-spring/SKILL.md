---
name: kotlin-spring-production
description: Production-grade standards for Kotlin + Spring Boot API design, implementation, and review. Use for Controller/Service/Repository/DTO changes, JPA entity and query updates, API contract design (validation/OpenAPI/error/pagination), transaction and concurrency design, soft-delete policy, and performance tuning (N+1/fetch strategy/pagination/index).
---

# Kotlin + Spring Production Skill

## Objectives
Enforce these five goals on every relevant task:
- Keep API contract consistency across request/response DTO, Bean Validation, Jackson, and OpenAPI.
- Prevent DB safety mistakes around transaction, concurrency, and delete policy.
- Apply performance basics by default (N+1 prevention, fetch strategy discipline, pagination standard).
- Standardize error handling by mapping persistence and validation errors to Http responses.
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

### 1) DTO, Validation, Serialization, OpenAPI
- Use request/response DTOs. Do not expose JPA entities directly from controller responses.
- Add Bean Validation annotations to all input DTO fields (`@field:NotBlank`, `@field:Email`, `@field:Size`, etc.).
- Use explicit JSON field naming strategy when needed (`@JsonProperty`, `@JsonFormat`).
- Do not rely on implicit date conversion rules. Document date format and parse policy explicitly.
- Keep create and update DTOs separate.
- Document API with springdoc annotations (`@Schema`, `@Operation`, `@ApiResponse`) where project policy requires explicit docs.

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
- Never expose stack traces, SQL, or unsanitized DB internals in `data`.
- Fix list response shape to:
  - `status: "success"`
  - `data.items: array`
  - `data.meta: pagination metadata`

### 3) Query Safety and Data Access
- Require pagination for list endpoints by default (cursor/keyset preferred, Page offset only when justified).
- Query selection rule:
  - simple CRUD query: Spring Data JPA method or simple `@Query`
  - dynamic filter / complex join / keyset pagination: QueryDSL
- Select only required columns/relations (projection DTO or fetch-join strategy).
- Evaluate N+1 risk and solve with fetch join, entity graph, batch size, or dedicated query.
- Prefer soft delete by default if delete policy is not defined.

### 4) Transactions and Concurrency
- Use `@Transactional` for write use cases and define boundary at service layer.
- For read-only flows, use `@Transactional(readOnly = true)`.
- For read-modify-write flows, assess race conditions and propose one of:
  - unique constraint plus retry/upsert pattern,
  - optimistic locking with `@Version`,
  - DB-level constraints guaranteeing correctness.

### 5) Error Handling
- Centralize exception mapping with `@RestControllerAdvice`.
- Map at least these cases with JSend body:
  - `DataIntegrityViolationException` -> `409` + `fail` + `errorCode: "UNIQUE_VIOLATION"`
  - `EntityNotFoundException` or domain not-found -> `404` + `fail` + `errorCode: "NOT_FOUND"`
  - `MethodArgumentNotValidException` -> `400` + `fail` + field errors
- Return `error` envelope only for unexpected server errors.

### 6) Naming and Structure
- Keep responsibilities strict:
  - Controller: HTTP contract and transport concerns.
  - Service: business rules and transaction boundary.
  - Repository: persistence query logic.
- Use DTO naming convention:
  - `CreateXRequest`, `UpdateXRequest`, `XQueryRequest`, `XResponse`.
- Define explicit response types, especially for list/paginated responses.

## NestJS + Prisma 대비 반드시 다르게 적용할 지점
- Transaction: NestJS/Prisma는 `$transaction` 단위 호출 중심, Spring은 서비스 메서드 경계의 `@Transactional`이 기본.
- Error mapping: NestJS는 예외를 직접 throw하는 패턴이 흔하고, Spring은 `@RestControllerAdvice`로 전역 매핑이 기본.
- N+1 대응: Prisma는 include/select 재구성 중심, Spring/JPA는 lazy loading 전제라 fetch join/entity graph 설계가 핵심.
- Concurrency: Prisma는 upsert와 DB 제약 활용이 중심, Spring은 `@Version` 기반 optimistic lock이 표준 옵션.
- DTO/transform: NestJS는 class-transformer 기반, Spring은 Jackson + Bean Validation으로 동일 정책을 명시.
- Query builder: Prisma는 타입 안전 query API가 기본 내장, Spring은 동적 조회 표준으로 QueryDSL 계층(RepositoryCustom)을 별도로 둔다.

## Default Architecture
- Controller
- Service
- Repository
- Entity
- DTO split: create/update/query/response
- Common utilities:
  - Global exception handler
  - JSend response wrapper
  - Pagination helper

## Required Pagination Standard
Apply this default unless project policy overrides it:
- `size` default: 20
- `size` max: 100
- Keyset/cursor pagination preferred with stable order (`createdAt desc`, `id desc`)
- If offset pagination is used, justify with dataset scale and index strategy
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
- DB safety checklist: `checklists/db-safety.md`
- Performance checklist: `checklists/performance.md`

## Templates
When generating code, prefer adapting these templates:
- `templates/controller.kt.mustache`
- `templates/service.kt.mustache`
- `templates/repository.kt.mustache`
- `templates/repository-custom.kt.mustache`
- `templates/repository-custom-impl.kt.mustache`
- `templates/dto.create.kt.mustache`
- `templates/dto.update.kt.mustache`
- `templates/exception-handler.kt.mustache`
- `templates/pagination.kt.mustache`
- `templates/jsend-response.kt.mustache`

## Example Prompt References
Use these as task patterns:
- `examples/create-user.prompt.md`
- `examples/list-users.prompt.md`
