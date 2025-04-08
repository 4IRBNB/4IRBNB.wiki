### Request Header

파라미터 | 타입 | 필수여부 | 설명 | 권한
-- | -- | -- | -- | --
Authorization | String | 필수 | JWT 토큰 | MASTER, MANAGER, CUSTOMER


### 요청 예시

```
GET /api/notifications/{notificationId}
```

### 응답 예시
```json
{
  "data": {
    "notificationId": "UUID",
		"title": "VARCHAR(100)",
		"message": "TEXT",
		"type": "ENUM",
		"createdAt": "LOCALDATETIME"
  },
  "pagination": null,
  "description": "SUCCESS",
  "status": "200 OK"
}

```

### Exception
| 상황                             | HTTP Status       | Exception 메시지                           |
|----------------------------------|--------------------|--------------------------------------------|
| 로그인하지 않은 사용자           | 401 Unauthorized   | "로그인이 필요한 요청입니다."               |
| 존재하지 않는 알림 ID            | 404 Not Found      | "존재하지 않는 알림입니다."                 |
| 다른 사용자의 알림에 접근 시     | 403 Forbidden      | "해당 알림에 대한 접근 권한이 없습니다."    |



