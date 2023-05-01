# Rooms API EndPoint 목록

Authenticated 유저인 경우, POST 요청 가능. 일반 유저인 경우 GET 요청만 가능.

- **EndPoint**
    
    ```
    GET /api/v1/rooms
    ```
    
    - **응답 코드 및 응답 본문:**
    
    **방탈출 룸 목록을 나타내는 객체들의 배열입니다. 하나의 객체는 아래와 같은 속성을 가집니다.**
    
    **성공 (HTTP 200 OK)**
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | pk | number | 방탈출 게임의 고유 식별 번호 |
    | name | string | 방탈출 게임의 이름 |
    | image | string | 방탈출 게임 대표 이미지 주소 |
    | genre | string | 방탈출 게임의 장르 |
    | difficulty | number | 방탈출 게임 난이도, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. |
    | duration_of_time | number | 방탈출 게임을 푸는데 주어지는 시간 |
    | branch | array | 방탈출 게임의 지점 정보로 pk, name, address, brand, average_rating 네 가지 정보가 들어간 array임. |
    | average_rating | number | 유저들이 해당 방탈출 게임에 매긴 평점의 평균 점수 |
    
    ```json
    [
    	{
            "pk": 1,
            "name": "엔제리오",
            "image": "https://keyescape.co.kr/file/theme_info/27_a.jpg",
            "genre": "탐험",
            "difficulty": 4,
            "duration_of_time": 70,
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
            "average_rating": 4.0
        },
        {
            "pk": 2,
            "name": "네드",
            "image": "https://keyescape.co.kr/file/theme_info/22_a.jpg",
            "genre": null,
            "difficulty": 4,
            "duration_of_time": 75,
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
            "average_rating": 3.0
        }
    ]
    ```
    
- **EndPoint**
    
    ```json
    POST /api/v1/rooms
    ```
    
    **방탈출 게임 목록에 새로운 게임 추가**
    
    | 속성 | 타입 | 설명 | 필수 정보 유무 |
    | --- | --- | --- | --- |
    | name | string | 방탈출 게임의 이름 | True |
    | price | number | 방탈출 게임의 가격 | True |
    | image | string | 방탈출 게임 대표 이미지 주소 | True |
    | genre | string | 방탈출 게임의 장르 | False |
    | difficulty | number | 방탈출 게임 난이도, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. | True |
    | fear_degree | number | 방탈출 게임 공포도, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. | False |
    | activity | number | 방탈출 게임 활동성 정도, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. | False |
    | duration_of_time | number | 방탈출 게임을 푸는데 주어지는 시간 | False |
    | branch | number | 방탈출 게임 지점 고유 식별 번호  | True |
    
    ```json
    
    {
      "name": "엔제리오",
      "price": 26000,
      "image": "https://keyescape.co.kr/file/theme_info/27_a.jpg",
      "genre": "탐험",
      "difficulty": 3,
    	"feat_degree": 5,
    	"activity": 4,
      "duration_of_time": 70,
      "branch": 3
    }
    ```
    
    - **응답 코드 및 응답 본문:**
    
    **응답: 방탈출 룸 목록을 나타내는 객체의 배열입니다. 하나의 객체는 아래와 같은 속성을 가집니다.**
    
    **성공 (HTTP 201 CREATED)**
    
    ```json
    {
        "id": 14,
        "branch": {
            "pk": 1,
            "name": "제로월드 강남점",
            "address": "서울특별시 서초구 서초대로 73길 40 지하 1층",
            "brand": {
                "pk": 4,
                "name": "제로월드",
                "description": ".",
                "average_rating": 0.54
            },
            "average_rating": 0.54
        },
        "average_rating": 0,
        "average_interior_score": 0,
        "average_story_score": 0,
        "average_creativity_score": 0,
        "average_problem_score": 0,
        "average_equipment_score": 0,
        "is_liked": false,
        "created_at": "2023-04-25T14:11:52.573353Z",
        "updated_at": "2023-04-25T14:11:52.573398Z",
        "name": "엔제리오",
        "price": 26000,
        "image": "https://keyescape.co.kr/file/theme_info/27_a.jpg",
        "genre": "탐험",
        "difficulty": 3,
        "fear_degree": null,
        "activity": 4,
        "duration_of_time": 70
    }
    ```
    
    **실패 (HTTP 406 NOT ACCEPTABLE)**
    
    ```json
    {
        "price": [
            "This field is required."
        ],
        "difficulty": [
            "This field is required."
        ]
    }
    ```