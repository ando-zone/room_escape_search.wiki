### 회원 가입 API
<ul>
<li>
<p><strong>EndPoint</strong></p>
<pre><code>POST /api/v1/users
</code></pre>


속성 | 타입 | 설명
-- | -- | --
email | string | 사용자 이메일
username | string | 사용자 닉네임
password | string | 사용자 비밀번호


<pre><code class="language-json">{
  &quot;email&quot;: &quot;suhyoung@example.com&quot;,
  &quot;username&quot;: &quot;suhyoungryu&quot;,
  &quot;password&quot;: &quot;1234&quot;
}
</code></pre>
</li>
</ul>

<ul>
<li>
<p><strong>응답 코드 및 응답 본문</strong></p>
<p><strong>성공 (HTTP 201 CREATED)</strong></p>


속성 | 타입 | 설명
-- | -- | --
message | string | 성공 메시지


<pre><code class="language-json">{
    &quot;username&quot;: [
        &quot;user with this username already exists.&quot;
    ],
    &quot;email&quot;: [
        &quot;user with this email already exists.&quot;
    ]
}
</code></pre>
<pre><code class="language-json">{
    &quot;email&quot;: [
        &quot;Enter a valid email address.&quot;
    ]
}
</code></pre>
<p>중복 이메일 및 닉네임 그리고 이메일 validation 기능은 제공하지만 패스워드의 안정성에 관한 검사는 따로 백엔드 API를 통해 제공하지 않습니다.</p>
</li>
</ul>
