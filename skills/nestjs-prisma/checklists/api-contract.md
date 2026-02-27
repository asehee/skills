# API Contract Checklist

- Input DTO fields all include class-validator decorators.
- Optional fields are explicitly marked optional.
- class-transformer conversion is declared where required.
- Date input rule is explicit (ISO string handling documented).
- Swagger decorators (`@ApiProperty` / `@ApiPropertyOptional`) include type/example/requiredness.
- Create and update DTOs are separated.
- Update DTO extends `PartialType(CreateXDto)` and keeps explicit constraints.
- Response DTOs are explicit and include pagination meta for list endpoints.
- JSON response envelope follows JSend consistently.
- Success responses use `status: success` and `data`.
- Fail responses use `status: fail` and include `data.errorCode`.
- Error responses use `status: error` with `message` and numeric `code`.
- List responses use `data.items` and `data.meta`.
