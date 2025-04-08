<html>
<body>
<!--StartFragment--><h3><strong>Request Header</strong></h3>

파라미터 | 타입 | 필수여부 | 설명 | 특이사항
-- | -- | -- | -- | --
Authorization | String | 필수 | JWT 토큰 | ALL
Content-Type | String | 필수 | application/json |  


<!-- notionvc: 6a5bb23b-a140-4028-b58c-4d4ae6a6547b --><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h3><strong>요청 예시</strong></h3>
<pre><code class="language-json">{
  &quot;reservationId&quot; : UUID,
  &quot;price&quot; : Long,
  &quot;couponUsage&quot; : Boolean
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

상황 | 맞는 Id가 없을 때 |  
-- | -- | --
HTTP Status | O |  
Exception | NullPointEception |  


<!-- notionvc: 5a042ac1-9ade-4c64-8a51-055076c5e218 --><!--EndFragment-->
</body>
</html>