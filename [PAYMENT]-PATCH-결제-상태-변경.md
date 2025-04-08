<html>
<body>
<!--StartFragment--><h3><strong>Request Header</strong></h3>

파라미터 | 타입 | 필수여부 | 설명 | 특이사항
-- | -- | -- | -- | --
Authorization | String | O | JWT 토큰 | ALL
Content-Type | String | O | application/json |  


<!-- notionvc: ca9d57ab-3a0d-4546-aa23-f0557ddf0fb1 --><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h3><strong>요청 예시</strong></h3>
<pre><code class="language-json">PATCH /api/payments/{paymentId}

{
  &quot;paymentStatus&quot; : String
}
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


<!-- notionvc: 4a539f2f-cfaf-4c0a-a3b2-ba9a982c6f32 --><!--EndFragment-->
</body>
</html>