### Request Header

파라미터 | 타입 | 필수여부 | 설명 | 권한
-- | -- | -- | -- | --
Authorization | String | 필수 | JWT 토큰 | CUSTOMER
Content-Type | String | 필수 | application/json



### 요청 예시

```
PUT /api/reviews/{reviewId}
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
    "userId": "BIGINT",
    "lodgeId" : "UUID",
    "content" : "TEXT",
    "rating" : "BIGINT",
    "createAt": "LOCALDATETIME",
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
존재하지 않는 리뷰 ID | 404 Not Found | "존재하지 않는 리뷰입니다."
리뷰 수정 권한 없음 | 403 Forbidden | "리뷰 수정 권한이 없습니다."
로그인하지 않은 경우 | 401 Unauthorized | "로그인이 필요한 요청입니다."
요청 데이터 유효성 오류 (null/빈 값 등) | 400 Bad Request | "입력값이 올바르지 않습니다."




