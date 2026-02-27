# Example Prompt: List Users

User request example:

"User list API를 cursor pagination으로 만들어줘. take 기본 20/max 100, 정렬 createdAt desc + id desc, deletedAt null 조건, include/select 최소화, N+1 방지까지 반영해줘."

Expected assistant behavior:
- Enforce pagination defaults and stable ordering.
- Use minimal field selection.
- Explain index and performance considerations.
- Return paginated response DTO and checklist output.
