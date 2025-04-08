### Request Header

파라미터 | 타입 | 필수여부 | 설명 | 권한
-- | -- | -- | -- | --
Authorization | String | 필수 | JWT 토큰 | ALL

### 요청 예시

```
GET /api/reviews/{reviewId}
```

### 응답 예시
```json
{
  "data": {
      "reviewId": "UUID",
      "userId": "BIGINT",
      "lodgeId": "UUID",
      "content": "TEXT",
      "rating": "ENUM",
      "createdAt": "LOCALDATETIME",
      "updatedAt": "LOCALDATETIME"
  },
  "pagination": null,
  "description": "SUCCESS",
  "status": "200 OK"
}
```

### Exception

상황 | HTTP Status | Exception 메시지
-- | -- | --
존재하지 않는 리뷰 ID| 404 Not Found | "존재하지 않는 리뷰입니다."


