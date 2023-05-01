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

```json
{
  "username": "user1",
  "password": "password123"
}
```

- **응답 코드 및 응답 본문**
**성공 (HTTP 200 OK)**

속성 | 타입 | 설명
-- | -- | --
message | string | 성공 메시지
```json
{
  "ok": "로그인을 환영합니다!"
}
```
**실패 (HTTP 400 BAD REQUEST)**


속성 | 타입 | 설명
-- | -- | --
error | string | 패스워드가 틀린 경우 해당 에러 메시지를 전달합니다.

<pre><code class="language-json">{
  &quot;error&quot;: &quot;패스워드가 틀립니다.&quot;
}
</code></pre>
<p>username이나 password를 입력하지 않을 경우, 따로 response가 반환되지는 않음.</p>
</li>
</ul>
