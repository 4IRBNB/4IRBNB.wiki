
<html>
<body>
<!--StartFragment--><h3><strong>Request Header</strong></h3>

파라미터 | 타입 | 필수여부 | 설명 | 특이사항
-- | -- | -- | -- | --
Authorization | String | 필수 | JWT 토큰 | MASTER, MANAGER, HOST
Content-Type | String | 필수 | application/json |  


<!-- notionvc: 0589450d-6bdb-424a-958e-e538b224861d --><!--EndFragment-->

<!--StartFragment--><h3><strong>요청 예시</strong></h3>
<pre><code class="language-json">PATCH /api/reservations/{reservationId}

{
 &quot;reservationStatus&quot; : String 
}
</code></pre>
<h3><strong>응답 예시</strong></h3>
<pre><code class="language-json">{
&quot;data&quot;:{
  &quot;userId&quot; : UUID,
  &quot;lodgeId&quot; : UUID,
  &quot;price&quot; : Long,
  &quot;checkInDate&quot; : LocalDateTime,
  &quot;checkOutDate&quot; : LocalDateTime,
  &quot;reservationStatus&quot; : String
 },
&quot;pagination&quot; : null,
&quot;description&quot; : &quot;SUCCESS&quot;,
&quot;status&quot;: &quot;200 OK&quot;
}
</code></pre>
<h3>Exception</h3>

상황 | 맞는 ID가 없을 때 | 권한이 없을때
-- | -- | --
HTTP Status | O | O
Exception | NullPointEception | AccessDeniedException


<!-- notionvc: 3885143b-9cf4-4f1e-ac6d-3d6978b83826 --><!--EndFragment-->
</body>
</html>