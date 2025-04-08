<html>
<body>
<!--StartFragment--><h3><strong>Request Header</strong></h3>

파라미터 | 타입 | 필수여부 | 설명 | 특이사항
-- | -- | -- | -- | --
Authorization | String | O | JWT 토큰 | MASTER, MANAGER, HOST
Content-Type | String | 필수 | application/json |  
lodgeId | UUID | O | 객실 ID |  
page | Integer | X | 페이지 |  
size | Integer | X | 페이지 당 사이즈 |  
sort | String | X | 정렬방식 |  


<!-- notionvc: ce96a1db-335f-470d-8d4e-5977ff891389 --><!--EndFragment-->
</body>
</html>

### **요청 예시**

```
GET /api/reservation/lodge?lodgeId=UUID&page=int&size=int&sort=column,desc
```

### **응답 예시**

```
{
"data":{
  {
    "userId" : UUID,
    "lodgeId" : UUID,
    "price" : Long,
    "checkInDate" : LocalDateTime,
    "checkOutDate" : LocalDateTime
  },
  {
    "userId" : UUID,
    "lodgeId" : UUID,
    "price" : Long,
    "checkInDate" : LocalDateTime,
    "checkOutDate" : LocalDateTime
  }, …
 },
"pagination" : {
 "totalPages": Long,
 "totalElements": Long,
 "currentPage": Integer,
 "currentElements": Integer
},
"description" : "SUCCESS",
"status": "200 OK"
}
```

<html>
<body>
<!--StartFragment--><h3>Exception</h3>

상황 | 맞는 Id가 없을 때 | 권한이 없을때
-- | -- | --
HTTP Status | O | O
Exception | NullPointException | AccessDeniedException


<!-- notionvc: a0327eca-0085-4f72-b66f-eb8ad6e79043 --><!--EndFragment-->
</body>
</html>