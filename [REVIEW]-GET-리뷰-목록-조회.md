### Request Header
파라미터 | 타입 | 필수여부 | 설명 | 권한
-- | -- | -- | -- | --
Authorization | String |   | JWT 토큰 | ALL


### 요청 예시

```
GET /api/reviews/lodge/{lodgeId}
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

| 상황                     | HTTP Status     | Exception 메시지                         |
|--------------------------|------------------|-------------------------------------------|
| 존재하지 않는 숙소 ID일 경우 | 404 Not Found     | "해당 숙소의 리뷰를 찾을 수 없습니다."     |

