# WishlistsDetail API EndPoint 목록

**Authenticated 유저인 경우만 API 응답 요청 가능.**

- **EndPoint**
    
    ```
    GET /api/v1/wishlists/<int:pk>
    ```
    
    - **응답 코드 및 응답 본문:**
    
    **위시리스트 객체에 대한 정보를 가져옵니다.**
    
    **성공 (HTTP 200 OK)**
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | pk | number | 방탈출 게임의 고유 식별 번호 |
    | name | string | 방탈출 게임의 이름 |
    | rooms | objects in array | 방탈출 게임에 대한 정보를 담고있는 객체들의 배열. |
    
    rooms 객체에 포함된 속성은 다음과 같습니다.
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | pk | number | 방탈출 게임의 고유 식별 번호 |
    | name | string | 방탈출 게임의 이름 |
    | image | string | 방탈출 게임 대표 이미지 주소 |
    | genre | string | 방탈출 게임의 장르 |
    | difficulty | number | 방탈출 게임 난이도, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. |
    | duration_of_time | number | 방탈출 게임을 푸는데 주어지는 시간 |
    | location | string | 방탈출 게임의 장소 |
    | brand | array | 방탈출 게임의 브랜드 정보로 pk, name, description 세 가지 정보가 들어간 array임. |
    | rating | number | 유저들이 해당 방탈출 게임에 매긴 평점의 평균 점수 |
    
    ```json
    {
        "pk": 1,
        "name": "안도의 위시리스트",
        "rooms": [
            {
                "pk": 1,
                "name": "엔제리오",
                "image": "https://keyescape.co.kr/file/theme_info/27_a.jpg",
                "genre": "탐험",
                "difficulty": 3,
                "duration_of_time": 70,
                "location": "강남 키이스케이프",
                "brand": {
                    "pk": 1,
                    "name": "키이스케이프",
                    "description": "대한민국 1등 방탈출 카페"
                },
                "rating": 4.0
            },
            {
                "pk": 2,
                "name": "네드",
                "image": "https://keyescape.co.kr/file/theme_info/22_a.jpg",
                "genre": null,
                "difficulty": 4,
                "duration_of_time": 75,
                "location": "강남 키이스케이프",
                "brand": {
                    "pk": 1,
                    "name": "키이스케이프",
                    "description": "대한민국 1등 방탈출 카페"
                },
                "rating": 0
            }
        ]
    }
    ```
    
- **EndPoint**
    
    ```
    DELETE /api/v1/wishlists/<int:pk>
    ```
    
    - **응답 코드 및 응답 본문:**
    
    **위시리스트 객체를 제거합니다.**
    
    **성공 (HTTP 204 NO CONTENT)**
    
    ```json
    {
        "ok": "위시리스트가 성공적으로 삭제되었습니다."
    }
    ```
    
- **EndPoint**
    
    ```
    PUT /api/v1/wishlists/<int:pk>
    ```
    
    위시리스트 객체의 “name” 속성을 바꾸고 싶을 때 해당 요청을 이용합니다.
    
    ```json
    {
        "name": "안도현의 최애 위시리스트"
    }
    ```
    
    - **응답 코드 및 응답 본문:**
    
    **성공 (HTTP 200 OK)**
    
    ```json
    {
        "pk": 4,
        "name": "안도현의 최애 위시리스트",
        "rooms": []
    }
    ```
    
    실패 (HTTP 406 NOT ACCEPTABLE)
    
    ```json
    {
        "name": [
            "Not a valid string."
        ]
    }
    ```