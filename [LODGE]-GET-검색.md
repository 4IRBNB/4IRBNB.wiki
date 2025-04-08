# Request Header


| 파라미터 | 타입 | 필수여부 | 설명 | 권한 |
| -- | -- | -- | -- | -- |
| Authorization | String |  | JWT 토큰 | ALL |
| Content-Type | String | 필수 | application/json |  

<br>

# 요청 예시
```
POST /api/lodges/search

```

<br>

# 응답 예시
```
{
"data": {
”lodge_id”: UUID 
”host_id”: Long
”lodge_name”: String
”room_type”: Enum
”capacity”: int
”address”: String
”price_per_night”: Long
”description”: String
”amenities”: Enum
”lodge_status”: Enum
},
{
”lodge_id”: UUID 
”host_id”: Long
”lodge_name”: String
”room_type”: Enum
”capacity”: int
”address”: String
”price_per_night”: Long
”description”: String
”amenities”: Enum
”lodge_status”: Enum
},
},
"pagination": {
"totalPages": 2,
"totalElements": 12,
"currentPage": 0,
"currentElements": 2
}
"description": "SUCCESS",
"status": "200 OK"
}
```

<br>

# Execption
| 상황 | 맞는 ID가 없을 때 | 권한이 없을 때 |
| -- | -- | -- |
| HTTP Status | O | O | 
| Exception | NullPointEception | AccessDeniedException |