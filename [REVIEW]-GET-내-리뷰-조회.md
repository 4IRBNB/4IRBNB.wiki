### Request Header

파라미터 | 타입 | 필수여부 | 설명 | 권한
-- | -- | -- | -- | --
Authorization | String | 필수 | JWT 토큰 | CUSTOMER


### 요청 예시

```
GET /api/reviews/me
```

### 응답 예시
```json
{
  "data": [
    {
      "reviewId": "UUID",
      "userId": "BIGINT",
      "content": "TEXT",
      "rating": "ENUM",
      "createdAt": "LOCALDATETIME"
    },
	  {
      "reviewId": "UUID",
      "userId": "BIGINT",
      "content": "TEXT",
      "rating": "ENUM",
      "createdAt": "LOCALDATETIME"
    }
  ],
  "pagination": {
    "totalPages": 2,
    "totalElements": 12,
    "currentPage": 0,
    "currentElements": 2
  },
  "description": "SUCCESS",
  "status": "200 OK"
}

```

### Exception

상황 | HTTP Status | Exception 메시지
-- | -- | --
존재하지 않는 유저 ID 또는 숙소 ID | 404 Not Found | "존재하지 않는 유저 또는 숙소입니다."
리뷰 작성 권한 없음  | 403 Forbidden | "리뷰 작성 권한이 없습니다."
동일 숙소에 중복 리뷰 작성 시 | 400 Bad Request | "이미 해당 숙소에 대한 리뷰를 작성하셨습니다."

