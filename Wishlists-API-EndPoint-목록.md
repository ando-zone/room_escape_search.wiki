# Wishlists API EndPoint 목록

**Authenticated 유저인 경우만 API 응답 요청 가능.**

- **EndPoint**
    
    ```
    **GET /api/v1/wishlists**
    ```
    
    - **응답 코드 및 응답 본문:**
    
    **유저의 모든 위시리스트 목록을 나타내는 배열입니다. 하나의 객체는 아래와 같은 속성을 가집니다.**
    
    **성공 (HTTP 200 OK)**
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | pk | number | 방탈출 게임의 고유 식별 번호 |
    | name | string | 방탈출 게임의 이름 |
    
    ```json
    [
        {
            "pk": 1,
            "name": "안도의 위시리스트"
        },
        {
            "pk": 2,
            "name": "안도의 두 번째 위시리스트"
        }
    ]
    ```
    
- **EndPoint**
    
    ```
    **POST /api/v1/wishlists**
    ```
    
    **유저의 위시리스트 객체를 새로 생성합니다. 요청 시 필요한 속성은 다음과 같습니다.**
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | name | string | 방탈출 게임의 이름 |
    - **응답 코드 및 응답 본문:**
    
    **성공 (HTTP 200 OK)**
    
    ```json
    {
        "pk": 5,
        "name": "안도의 다섯 번째 위시리스트"
    }
    ```
    
    **실패 (HTTP 406 NOT ACCEPTABLE)**
    
    ```json
    {
        "name": [
            "Not a valid string."
        ]
    }
    ```