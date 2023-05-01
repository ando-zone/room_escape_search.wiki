# 회원 가입 API EndPoint 목록

### 회원 가입 API

- **EndPoint**
    
    ```
    POST /api/v1/users
    ```
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | email | string | 사용자 이메일 |
    | username | string | 사용자 닉네임 |
    | password | string | 사용자 비밀번호 |
    
    ```json
    {
      "email": "suhyoung@example.com",
      "username": "suhyoungryu",
      "password": "1234"
    }
    ```
    
- **응답 코드 및 응답 본문**
    
    **성공 (HTTP 201 CREATED)**
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | message | string | 성공 메시지 |
    
    ```json
    {
        "last_login": null,
        "date_joined": "2023-04-22T05:37:37.098184Z",
        "username": "suhyoungryu",
        "email": "suhyoung@example.com",
        "name": "",
        "is_admin": false,
        "avatar": "",
        "gender": null
    }
    ```
    
    **실패 (HTTP 400 BAD REQUEST)**
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | error | string | 다른 사용자가 이미 사용 중인 이메일 혹은 nickname을 사용하는 경우 발생하는 에러메시디 |
    
    ```json
    {
        "username": [
            "user with this username already exists."
        ],
        "email": [
            "user with this email already exists."
        ]
    }
    ```
    
    ```json
    {
        "email": [
            "Enter a valid email address."
        ]
    }
    ```
    
    중복 이메일 및 닉네임 그리고 이메일 validation 기능은 제공하지만 패스워드의 안정성에 관한 검사는 따로 백엔드 API를 통해 제공하지 않습니다.