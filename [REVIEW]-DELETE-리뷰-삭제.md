### Request Header

파라미터 | 타입 | 필수여부 | 설명 | 권한
-- | -- | -- | -- | --
Authorization | String | 필수 | JWT 토큰 | MASTER, MANAGER, CUSTOMER
Content-Type | String | 필수 | application/json



### 요청 예시

```
DELETE /api/reviews/{reviewId}
```

### 응답 예시
```json
{
  "data": null,
  "pagination": null,
  "description": "SUCCESS",
  "status": "200 OK"
}
```

### Exception

| 상황                  | HTTP Status      | Exception 메시지                           |
|-----------------------|------------------|--------------------------------------------|
| 존재하지 않는 리뷰 ID | 404 Not Found    | "존재하지 않는 리뷰입니다."                |
| 리뷰 삭제 권한 없음   | 403 Forbidden    | "리뷰 삭제 권한이 없습니다."               |
| 로그인하지 않은 사용자 | 401 Unauthorized | "로그인이 필요한 요청입니다."              |




