### 로그인 API
<ul>
<li>
<p><strong>EndPoint</strong></p>
<pre><code>POST /api/v1/users/log-in
</code></pre>


속성 | 타입 | 설명
-- | -- | --
username | string | 사용자 닉네임
password | string | 사용자 비밀번호


<pre><code class="language-json">{
  &quot;error&quot;: &quot;패스워드가 틀립니다.&quot;
}
</code></pre>
<p>username이나 password를 입력하지 않을 경우, 따로 response가 반환되지는 않음.</p>
</li>
</ul>
