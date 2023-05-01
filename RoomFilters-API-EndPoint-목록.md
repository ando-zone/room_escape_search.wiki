# RoomFilters API EndPoint 목록

- **EndPoint**
    
    ```
    GET /api/v1/rooms/filters
    ```
    
    - **쿼리 매개 변수(Query Parameters)**
    
    | 이름 | 타입 | 설명 |
    | --- | --- | --- |
    | city | str | 시, 복수 선택 가능하며 “,” 구분자로 구분됨. |
    | district | str | 구, 복수 선택 가능하며 “,” 구분자로 구분됨. |
    | brand_name | str | 브랜드 이름 |
    | branch_name | str | 지점 이름 |
    | min_avg_rating | float | 최소 평점 |
    | max_avg_rating | float | 최대 평점 |
    | min_avg_interior_score | float | 최소 인테리어 점수 |
    | max_avg_interior_score | float | 최대 인테리어 점수 |
    | min_avg_story_score | float | 최소 스토리 점수 |
    | max_avg_story_score | float | 최대 스토리 점수 |
    | min_avg_problem_score | float | 최소 문제 점수 |
    | max_avg_problem_score | float | 최대 문제 점수 |
    | min_avg_equipment_score | float | 최소 장치 점수 |
    | max_avg_equipment_score | float | 최대 장치 점수 |
    | min_avg_creativity_score | float | 최소 창의성 점수 |
    | max_avg_creativity_score | float | 최대 창의성 점수 |
    | name | str | 방탈출 이름 |
    | min_price | int | 최소 가격 |
    | max_price | int | 최대 가격 |
    | genre | str | 장르 |
    | difficulty | int | 난이도, (1,2,3,4,5) 중 하나, 복수 선택 가능하며 “,” 구분자로 구분됨. |
    | fear_degree | int | 공포도, (1,2,3,4,5) 중 하나, 복수 선택 가능하며 “,” 구분자로 구분됨. |
    | activity | str | 활동성, (높음, 중간, 낮음, 정보없음) 중 하나, 복수 선택 가능하며 “,” 구분자로 구분됨. |
    | min_duration_of_time | int | 최소 소요시간 |
    | max_duration_of_time | int | 최대 소요시간 |
    - **응답 코드 및 응답 본문:**
    
    사용자가 요청한 조건에 맞는 방탈출 게임 객체에 대한 데이터를 가져옵니다. 
    객체는 아래와 같은 속성을 가집니다.
    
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