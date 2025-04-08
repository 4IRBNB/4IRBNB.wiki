<html>
<body>
<!--StartFragment--><h3><strong>Request Header</strong></h3>

파라미터 | 타입 | 필수여부 | 설명 | 특이사항
-- | -- | -- | -- | --
<html>
<body>
<!--StartFragment--><h3><strong>Request Header</strong></h3>

파라미터 | 타입 | 필수여부 | 설명 | 특이사항
-- | -- | -- | -- | --
Authorization | String | 필수 | JWT 토큰 | MASTER, MANAGER
Content-Type | String | 필수 | application/json |  


<!-- notionvc: be518fc3-43ac-4fa8-bda6-91ec067029e6 --><!--EndFragment-->
</body>
</html>


<!-- notionvc: 6049e4dd-120b-429d-ac6a-21eb712c3f85 --><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h3><strong>요청 예시</strong></h3>
<pre><code class="language-json">DELETE /api/reservations/{reservationId}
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


<!-- notionvc: 4538692a-b781-4086-bbe9-37f7930f0a24 --><!--EndFragment-->
</body>
</html>