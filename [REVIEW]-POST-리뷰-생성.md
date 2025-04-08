### Request Header

파라미터 | 타입 | 필수여부 | 설명 | 권한
-- | -- | -- | -- | --
Authorization | String | 필수 | JWT 토큰 | ALL
Content-Type | String | 필수 | application/json



### 요청 예시

```
POST /api/reviews
```
```json
{
  "userId": "BIGINT",
  "lodgeId": "UUID",
  "content": "TEXT",
  "rating": "ENUM"
}

```

### 응답 예시
```json
{
  "data": {
    "reviewId": "UUID",
    "createAt": "LOCALDATETIME"
  },
  "pagination": null,
  "description": "SUCCESS",
  "status": "200 OK"
}
```

### Exception

상황 | 맞는 Id가 없을 때 | 권한이 없을때
-- | -- | --
HTTP Status | O | O
Exception | NullPointException | AccessDeniedException
