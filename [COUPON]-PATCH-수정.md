# Request Header


| 파라미터 | 타입 | 필수여부 | 설명 | 권한 |
| -- | -- | -- | -- | -- |
| Authorization | String | 필수 | JWT 토큰 | ALL|
| Content-Type | String | 필수 | application/json |  

<br>

# 요청 예시
```
POST /api/coupons/{couponId}

{
”coupon_type”: ENUM
”discount_type”: ENUM
”coupon_status”: ENUM
”discount_value”: Int
”active_from”: LocalDateTime
”active_to”: LocalDateTime
}
```

<br>

# 응답 예시
```
{
"data": {
”coupon_id”: UUID
”user_id”: Long
”coupon_type”: ENUM
”discount_type”: ENUM
”coupon_status”: ENUM
”discount_value”: Int
”is_used”: Boolean
},
"pagination": null,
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