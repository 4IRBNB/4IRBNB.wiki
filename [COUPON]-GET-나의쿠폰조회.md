# Request Header


| 파라미터 | 타입 | 필수여부 | 설명 | 권한 |
| -- | -- | -- | -- | -- |
| Authorization | String | 필수 | JWT 토큰 | CUSTOMER|


<br>

# 요청 예시
```
POST /api/coupons/me
```

<br>

# 응답 예시
```
{
"data": {
{”coupon_id”: UUID
”user_id”: Long
”coupon_type”: ENUM
”discount_type”: ENUM
”coupon_status”: ENUM
”discount_value”: Int
”is_used”: Boolean
}
{
””coupon_id”: UUID
”user_id”: Long
”coupon_type”: ENUM
”discount_type”: ENUM
”coupon_status”: ENUM
”discount_value”: Int
”is_used”: Boolean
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