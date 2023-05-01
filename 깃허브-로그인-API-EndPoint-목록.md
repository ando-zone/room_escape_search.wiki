# 깃허브 로그인 API EndPoint 목록

### 깃허브 로그인 API

- **EndPoint**
    
    ```
    POST /api/v1/users/github
    ```
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | code | string | Github가 사용자의 동의 하에 제공한 사용자 정보를 얻을 수 있는 token |
    
    ```json
    {
      "code": "12313411414lkjhlkj1h423@"
    }
    ```
    
    - **응답 코드 및 응답 본문**
    
    **성공 (HTTP 200 OK)**
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | message | string | 성공 메시지 |
    
    ```json
    {
      "ok": "로그인을 환영합니다!"
    }
    ```
    
    **실패 (HTTP 400 BAD REQUEST)**
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | error | string | 인증 코드가 유효하지 않거나, GitHub API 호출 과정에서 문제가 발생한 경우. |
    
    ```json
    {
      "error": "인증 코드가 유효하지 않거나, GitHub API 호출 과정에서 문제가 발생했습니다."
    }
    ```