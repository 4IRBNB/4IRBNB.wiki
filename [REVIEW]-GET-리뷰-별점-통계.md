### Request Header
파라미터 | 타입 | 필수여부 | 설명 | 권한
-- | -- | -- | -- | --
Authorization | String |   | JWT 토큰 | ALL

### 요청 예시

```
GET /api/reviews/statistics/lodge/{lodgeId}
```

### 응답 예시
```json
{
  "data": {
    "lodgeId": "UUID",
    "averageRating": 4.3,
    "totalReviews": 124,
    "ratingDistribution": {
      "1": 3,
      "2": 7,
      "3": 10,
      "4": 40,
      "5": 64
    }
  },
	"pagination": null,
  "description": "SUCCESS",
  "status": "200 OK"
}
```

### Exception

상황 | HTTP Status | Exception 메시지
-- | -- | --
존재하지 않는 숙소 ID | 404 Not Found | "존재하지 않는 숙소입니다."



