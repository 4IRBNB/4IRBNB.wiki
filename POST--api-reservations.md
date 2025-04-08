# Request Header


| 파라미터 | 타입 | 필수여부 | 설명 | 특이사항
| -- | -- | -- | -- | -- |
| Authorization | String | 필수 | JWT 토큰 | ALL |
| Content-Type | String | 필수 | application/json |  

<br>

# 요청 예시
```
{
  "reservationId" : UUID,
  "price" : Long,
  "couponUsage" : Boolean
 }
```

<br>

# 응답 예시
```
{
"data":{
  "paymentId" : UUID,
  "reservationId" : UUID,
  "price" : Long,
  "createAt" : LoalDateTime,
  "paymentStatus" : String
 },
"pagination" : null,
"description" : "SUCCESS",
"status": "200 OK"
}
```

<br>

# Execption
| 상황 | 맞는 ID가 없을 때 |
| -- | -- |
| HTTP Status | O |
| Exception | NullPointEception |