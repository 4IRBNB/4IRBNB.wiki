### Request Header

파라미터 | 타입 | 필수여부 | 설명 | 권한
-- | -- | -- | -- | --
Authorization | String | 필수 | JWT 토큰 | CUSTOMER
Content-Type | String | 필수 | application/json



### 요청 예시

```
GET /api/notifications/me
```

### 응답 예시
```json
{
  "data": [
    {
      "notificationId": "UUID",
      "title": "VARCHAR(100)",
      "message": "TEXT",
      "type": "ENUM",
      "createdAt": "LOCALDATETIME"
    },
    {
      "notificationId": "UUID",
      "title": "VARCHAR(100)",
      "message": "TEXT",
      "type": "ENUM",
      "createdAt": "LOCALDATETIME"
    }
  ],
  "pagination": {
    "totalPages": 3,
    "totalElements": 24,
    "currentPage": 0,
    "currentElements": 1
  },
  "description": "SUCCESS",
  "status": "200 OK"
}
```

### Exception

| 상황                   | HTTP Status       | Exception 메시지                  |
|------------------------|--------------------|-----------------------------------|
| 로그인하지 않은 사용자 | 401 Unauthorized   | "로그인이 필요한 요청입니다."     |
| 존재하지 않는 사용자   | 404 Not Found      | "존재하지 않는 사용자입니다."     |


