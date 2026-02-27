# API Contract Checklist

- Input DTO fields all include Bean Validation annotations.
- Optional/nullable fields are explicitly modeled.
- Date/time parsing format is explicit.
- OpenAPI schema annotations are present where required by policy.
- Create and update DTOs are separated.
- Response DTOs are explicit and do not leak JPA entities.
- JSON response envelope follows JSend consistently.
- Success uses `status: success` and `data`.
- Fail uses `status: fail` and includes `data.errorCode`.
- Error uses `status: error` with `message` and numeric `code`.
- List responses use `data.items` and `data.meta`.
