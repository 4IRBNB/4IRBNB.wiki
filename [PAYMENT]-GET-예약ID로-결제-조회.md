<html>
<body>
<!--StartFragment--><h3><strong>Request Header</strong></h3>

파라미터 | 타입 | 필수여부 | 설명 | 특이사항
-- | -- | -- | -- | --
Authorization | String | O | JWT 토큰 | ALL
Content-Type | String | O | application/json |  
reservationId | UUID | O | 예약 ID |  


<!-- notionvc: 005bd2b6-b7fd-446e-a429-d7dfbc1a3e7b --><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h3><strong>요청 예시</strong></h3>
<pre><code class="language-json">GET /api/payments/reservation?resevationId=UUID
</code></pre>
<h3><strong>응답 예시</strong></h3>
<pre><code class="language-json">{
&quot;data&quot;:{
  &quot;paymentId&quot; : UUID,
  &quot;reservationId&quot; : UUID,
  &quot;price&quot; : Long,
  &quot;createAt&quot; : LoalDateTime,
  &quot;paymentStatus&quot; : String
 },
&quot;pagination&quot; : null,
&quot;description&quot; : &quot;SUCCESS&quot;,
&quot;status&quot;: &quot;200 OK&quot;
}
</code></pre>
<h3>Exception</h3>

상황 | 맞는 Id가 없을 때 | 권한이 없을때
-- | -- | --
HTTP Status | O | O
Exception | NullPointEception | AccessDeniedException


<!-- notionvc: 05a2eed9-8509-49f3-b3ed-d96dda72d411 --><!--EndFragment-->
</body>
</html>