# Example Prompt: List Users

User request example:

"User list API를 keyset pagination으로 만들어줘. size 기본 20/max 100, 정렬 createdAt desc + id desc, deletedAt null 조건, N+1 방지(fetch join/entity graph), JSend data.items/data.meta로 반환해줘."

Expected assistant behavior:
- Enforce pagination defaults and stable ordering.
- Explain fetch strategy and N+1 mitigation.
- Return JSend list envelope with `items` and `meta`.
- Include index and performance notes.
