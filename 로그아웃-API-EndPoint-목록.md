# 로그아웃 API EndPoint 목록

### 로그아웃 API

Authenticated된 유저만 해당 요청 가능.

- **EndPoint**
    
    ```
    POST /api/v1/users/log-out
    ```
    
    - **응답 코드 및 응답 본문**
    
    **성공 (HTTP 200 OK)**
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | message | string | 성공 메시지 |
    
    ```json
    {
      "ok": "다음에 또 만나요!"
    }
    ```