# Me API EndPoint 목록

**Authenticated 유저인 경우만 API 응답 요청 가능.**

- **EndPoint**
    
    ```
    **GET /api/v1/users/me**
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
        "username": "dohyeonan",
        "email": "",
        "date_joined": "2023-03-16T11:47:16Z",
        "name": "안도현",
        "is_admin": true,
        "avatar": "https://avatars.githubusercontent.com/u/119149274?v=4",
        "gender": "male"
    }
    ```
    
- **EndPoint**
    
    ```
    **PUT /api/v1/users/me**
    ```
    
    **유저의 프로필 정보를 수정합니다.**
    
    | 속성 | 타입 | 설명 | 수정 가능 여부 |
    | --- | --- | --- | --- |
    | last_login | string | 마지막 로그인 시각 | False, Read_Only |
    | username | string | 유저의 이름, 로그인 시 입력하는 아이디 역할. | False, Read_Only |
    | email | string | 유저의 이메일 | True |
    | data_joined | string | 유저가 가입한 시각 | False, Read_Only |
    | name | string | 유저의 본명 | True |
    | is_admin | boolean | 웹사이트 관리자 여부 | False, Read_Only |
    | avatar | string | 유저의 사진을 담은 주소 | True |
    | gender | string | 유저의 성별, “male”과 “female” 중 하나. | True |
    - **응답 코드 및 응답 본문:**
    
    **유저의 프로필 정보를 보여줍니다. 속성은 다음과 같습니다.**
    
    **성공 (HTTP 200 OK)**
    
    ```json
    {
        "last_login": "2023-04-19T14:37:08.957649Z",
        "username": "dohyeonan",
        "email": "dohyeon_an@kmail.com",
        "date_joined": "2023-03-16T11:47:16Z",
        "name": "안도현",
        "is_admin": true,
        "avatar": "https://avatars.githubusercontent.com/u/119149274?v=4",
        "gender": "male"
    }
    ```