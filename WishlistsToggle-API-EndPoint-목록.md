# WishlistsToggle API EndPoint 목록

**Authenticated 유저인 경우만 API 응답 요청 가능.**

- **EndPoint**
    
    ```
    PUT /api/v1/wishlists/<int:pk>/rooms/<int:room_pk>
    ```
    
    유저의 특정 위시리스트 객체(pk)에 특정 방탈출 게임(room_pk)을 추가하거나 제거합니다.
    
    - **응답 코드 및 응답 본문:**
    
    **성공 (HTTP 200 OK)**
    
    Ex) /api/v1/wishlists/4/rooms/1
    
    ```json
    {
        "pk": 4,
        "name": "안도현의 최애 위시리스트",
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
            }
        ]
    }
    ```