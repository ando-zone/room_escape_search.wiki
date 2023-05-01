# PublicUser API EndPoint 목록

- **EndPoint**
    
    ```
    **GET /api/v1/users/@<str:username>**
    ```
    
    - **응답 코드 및 응답 본문:**
    
    **유저의 프로필 정보를 보여줍니다. 속성은 다음과 같습니다.**
    
    **성공 (HTTP 200 OK)**
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | last_login | string | 마지막 로그인 시각 |
    | username | string | 유저의 이름 |
    | email | string | 유저의 이메일 |
    | data_joined | string | 유저가 가입한 시각 |
    | name | string | 유저의 본명 |
    | is_admin | boolean | 웹사이트 관리자 여부 |
    | avatar | string | 유저의 사진을 담은 주소 |
    | gender | string | 유저의 성별, “male”과 “female” 중 하나. |
    
    ```json
    {
        "last_login": "2023-04-19T14:37:08.957649Z",
        "username": "suhyoungryu",
        "email": "",
        "date_joined": "2023-03-16T11:47:16Z",
        "name": "류수형",
        "is_admin": true,
        "avatar": "https://avatars.githubusercontent.com/u/119149274?v=4",
        "gender": "male"
    }
    ```