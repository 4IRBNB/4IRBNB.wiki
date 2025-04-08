### Rquest Header

파라미터 | 타입 | 필수여부 | 설명 | 특이사하아
-- | -- | -- | -- | --
Authorization | String | O | JWT 토큰 | ALL
Content-Type | String | O | application/json |  

### 요청 예시
```
GET /api/reservations/{reservationId}
```

### 응답 예시
```
{
"data":{
  "userId" : UUID,
  "lodgeId" : UUID,
  "price" : Long,
  "checkInDate" : LocalDateTime,
  "checkOutDate" : LocalDateTime
 },
"pagination" : null,
"description" : "SUCCESS",
"status": "200 OK"
}
```

### Exception
상황 | 맞는 Id가 없을 때 | 권한이 없을때
-- | -- | --
HTTP Status | O | O
Exception | NullPointEception | AccessDeniedException
