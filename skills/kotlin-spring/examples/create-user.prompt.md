# Example Prompt: Create User

User request example:

"Kotlin + Spring Boot로 User CRUD를 만들어줘. email unique, soft delete, JSend 응답 포맷, 전역 예외 처리(@RestControllerAdvice), Create/Update DTO 분리, Bean Validation 포함해서 구현해줘."

Expected assistant behavior:
- Follow response contract section order.
- Generate controller/service/repository/dto layout.
- Use `@Transactional` at service layer.
- Return JSend-compliant success/fail/error responses.
- Add test skeleton and checklist output.
