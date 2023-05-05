# RoomDetail API EndPoint 목록

- **EndPoint**
    
    ```
    GET /api/v1/rooms/<int:pk>
    ```
    
    - **응답 코드 및 응답 본문:**
    
    **방탈출 게임 객체에 대한 데이터를 가져옵니다. 객체는 아래와 같은 속성을 가집니다.**
    
    **성공 (HTTP 200 OK)**
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | id | number | 방탈출 게임의 고유 식별 번호 |
    | branch | array | 방탈출 게임의 지점 정보로 pk, name, address, brand, average_rating 네 가지 정보가 들어간 array임. |
    | average_rating | number | 유저들이 해당 방탈출 게임에 매긴 평점의 평균 점수 |
    | average_interior_score | number | 유저들이 해당 방탈출 게임에 매긴 인테리어 점수 평균 |
    | average_story_score | number | 유저들이 해당 방탈출 게임에 매긴 스토리 점수 평균 |
    | average_creativity_score | number | 유저들이 해당 방탈출 게임에 매긴 창의성 점수 평균 |
    | average_problem_score | number | 유저들이 해당 방탈출 게임에 매긴 문제 점수 평균 |
    | average_equipment_score | number | 유저들이 해당 방탈출 게임에 매긴 장치 점수 평균 |
    | is_liked | boolean | 사용자가 해당 방탈출 게임을 위시리스트에 넣었는지 여부를 알려주는 boolean 값. |
    | created_at | string | 해당 방탈출 게임의 정보가 생성된 시각 |
    | updated_at | string | 가장 최근에 해당 방탈출 게임의 정보가 업데이트된 시각 |
    | name | string | 방탈출 게임의 이름 |
    | price | number | 방탈출 게임의 가격 |
    | image | string | 방탈출 게임 대표 이미지 주소 |
    | genre | string | 방탈출 게임의 장르 |
    | difficulty | number | 방탈출 게임 난이도, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. |
    | fear_degree | number | 방탈출 게임의 공포도, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. |
    | activity | number | 방탈출 게임의 활동성, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. |
    | duration_of_time | number | 방탈출 게임을 푸는데 주어지는 시간 |
    
    ```json
    {
        "id": 1,
        "branch": {
            "pk": 1,
            "name": "제로월드 강남점",
            "address": "서울특별시 서초구 서초대로 73길 40 지하 1층",
            "brand": {
                "pk": 4,
                "name": "제로월드",
                "description": ".",
                "average_rating": 0.58
            },
            "average_rating": 0.58
        },
        "average_rating": 4.0,
        "average_interior_score": 5.0,
        "average_story_score": 4.0,
        "average_creativity_score": 4.0,
        "average_problem_score": 4.0,
        "average_equipment_score": 5.0,
        "is_liked": true,
        "created_at": "2023-03-17T11:03:20.796008Z",
        "updated_at": "2023-04-20T15:21:01.701762Z",
        "name": "엔제리오",
        "price": 26000,
        "image": "https://keyescape.co.kr/file/theme_info/27_a.jpg",
        "genre": "탐험",
        "difficulty": 3,
        "fear_degree": null,
        "activity": null,
        "duration_of_time": 70
    }
    ```
    
- **EndPoint**
    
    ```
    PUT /api/v1/rooms/<int:pk>
    ```
    
    **방탈출 게임 정보를 수정하기 위한 요청으로 수정 가능한 속성들은 다음과 같음.**
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | name | string | 방탈출 게임의 이름 |
    | price | number | 방탈출 게임의 가격 |
    | image | string | 방탈출 게임 대표 이미지 주소 |
    | genre | string | 방탈출 게임의 장르 |
    | difficulty | number | 방탈출 게임 난이도, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. |
    | fear_degree | number | 방탈출 게임 공포도, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. |
    | activity | number | 방탈출 게임 활동성 정도, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. |
    | duration_of_time | number | 방탈출 게임을 푸는데 주어지는 시간 |
    | location | string | 방탈출 게임의 장소 |
    | branch | number | 방탈출 게임 지점 고유 식별 번호  |
    
    ```json
    
    {
      "difficulty": 4,
    	"feat_degree": 4,
    	"activity": 3
    }
    ```
    
    - **응답 코드 및 응답 본문:**
    
    **응답: 방탈출 룸 목록을 나타내는 객체의 배열입니다. 하나의 객체는 아래와 같은 속성을 가집니다.**
    
    **성공 (HTTP 200 OK)**
    
    ```json
    {
        "id": 1,
        "branch": {
            "pk": 1,
            "name": "제로월드 강남점",
            "address": "서울특별시 서초구 서초대로 73길 40 지하 1층",
            "brand": {
                "pk": 4,
                "name": "제로월드",
                "description": ".",
                "average_rating": 0.58
            },
            "average_rating": 0.58
        },
        "average_rating": 4.0,
        "average_interior_score": 5.0,
        "average_story_score": 4.0,
        "average_creativity_score": 4.0,
        "average_problem_score": 4.0,
        "average_equipment_score": 5.0,
        "is_liked": true,
        "created_at": "2023-03-17T11:03:20.796008Z",
        "updated_at": "2023-04-20T15:21:01.701762Z",
        "name": "엔제리오",
        "price": 26000,
        "image": "https://keyescape.co.kr/file/theme_info/27_a.jpg",
        "genre": "탐험",
        "difficulty": 4,
        "fear_degree": 4,
        "activity": 3,
        "duration_of_time": 70
    }
    ```
    
    **실패 (HTTP 406 NOT ACCEPTABLE)**
    
     - “difficulty” key는 [1,2,3,4,5] 중 하나의 값만 가질 수 있으나 “hard”라는 값을 입력하여 요청한 경우.
    
    ```json
    {
        "difficulty": [
            "\"hard\" is not a valid choice."
        ]
    }
    ```
    
- **EndPoint**
    
    ```
    DELETE /api/v1/rooms/<int:pk>
    ```
    
    - **응답 코드 및 응답 본문:**
    
    **응답: 방탈출 룸 목록을 나타내는 객체의 배열입니다. 하나의 객체는 아래와 같은 속성을 가집니다.**
    
    **성공 (HTTP_204_NO_CONTENT)**
    
    ```json
    {
      "ok": "Room has been successfully deleted!"
    }
    ```