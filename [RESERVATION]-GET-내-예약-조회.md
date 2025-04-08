### Request Header

파라미터 | 타입 | 필수여부 | 설명 | 특이사항
-- | -- | -- | -- | --
Authorization | String | O | JWT 토큰 |  
Content-Type | String | 필수 | application/json |  

<!--EndFragment-->
</body>
</html>
page | Integer | X | 페이지 |  
size | Integer | X | 페이지 당 사이즈 |  
sort | String | X | 정렬방식 |  

### 요청 예시

```
GET /api/reservation/me?page=int&size=int&sort=column,desc
```

### 응답 예시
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

### Exception

상황 | 맞는 Id가 없을 때 | 권한이 없을때
-- | -- | --
HTTP Status | O | O
Exception | NullPointException | AccessDeniedException
