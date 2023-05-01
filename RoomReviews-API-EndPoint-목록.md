# RoomReviews API EndPoint 목록

- **EndPoint**
    
    ```json
    GET /api/v1/rooms/<int:pk>/reviews
    ```
    
    - **쿼리 매개 변수(Query Parameters)**
    
    | 이름 | 타입 | 설명 | 필수여부 |
    | --- | --- | --- | --- |
    | page | int | 페이지 넘버로 한 페이지 당 최대 3개의 리뷰를 보여줌. | optional, default is 1 |
    - **응답 코드 및 응답 본문:**
    
    **특정 방탈출 게임에 달린 리뷰들을 나타내는 객체들의 배열입니다. 하나의 객체는 아래와 같은 속성을 가집니다.**
    
    **성공 (HTTP 200 OK)**
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | user | array | 유저의 정보를 담은 배열로 name, avatar, username 정보가 들어있다. |
    | rating | number | 유저가 해당 방탈출 게임에 매긴 종합 평가 점수, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. |
    | interior_score | number | 유저가 해당 방탈출 게임의 인테리어에 매긴 평점, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. |
    | story_score | number | 유저가 해당 방탈출 게임의 스토리에 매긴 평점, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. |
    | creativity_score | number | 유저가 해당 방탈출 게임의 창의성에 매긴 평점, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. |
    | problem_score | number | 유저가 해당 방탈출 게임의 문제에 매긴 평점, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. |
    | equipment_score | number | 유저가 해당 방탈출 게임의 장치에 매긴 평점, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. |
    
    ```json
    [
        {
            "user": {
                "name": "안도현",
                "avatar": "https://avatars.githubusercontent.com/u/119149274?v=4",
                "username": "dohyeonan"
            },
            "rating": 4,
            "interior_score": 5,
            "story_score": 4,
            "creativity_score": 4,
            "problem_score": 4,
            "equipment_score": 5
        }
    ]
    ```
    
- **EndPoint**
    
    ```json
    POST /api/v1/rooms/<int:pk>/reviews
    ```
    
    **방탈출 게임에 리뷰를 달기위한 요청으로 속성들은 다음과 같고, authenticated 유저만 요청 가능합니다.**
    
    | 속성 | 타입 | 설명 | 필수 정보 유무 |
    | --- | --- | --- | --- |
    | payload | string | 유저가 입력한 리뷰 내용 | True |
    | rating | number | 유저가 입력한 방탈출 게임의 평점, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. | True |
    | interior_score | number | 유저가 해당 방탈출 게임의 인테리어에 매긴 평점, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. | True |
    | story_score | number | 유저가 해당 방탈출 게임의 스토리에 매긴 평점, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. | True |
    | creativity_score | number | 유저가 해당 방탈출 게임의 창의성에 매긴 평점, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. | True |
    | problem_score | number | 유저가 해당 방탈출 게임의 문제에 매긴 평점, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. | True |
    | equipment_score | number | 유저가 해당 방탈출 게임의 장치에 매긴 평점, [1,2,3,4,5] 중 하나의 값만 가질 수 있음. | True |
    
    ```json
    {
        "rating": 4,
    		"interior_score": 5,
        "story_score": 4,
        "creativity_score": 4,
        "problem_score": 4,
        "equipment_score": 5
    }
    ```
    
    - **응답 코드 및 응답 본문:**
    
    **성공 (HTTP 201 CREATED)**
    
    ```json
    {
        "user": {
            "name": "안도현",
            "avatar": "https://avatars.githubusercontent.com/u/11111111v=1",
            "username": "dohyeonan"
        },
        "rating": 4,
    		"interior_score": 5,
        "story_score": 4,
        "creativity_score": 4,
        "problem_score": 4,
        "equipment_score": 5
    }
    ```
    
    **실패 (HTTP 406 NOT ACCEPTABLE)**
    
     - “rating” key는 [1,2,3,4,5] 중 하나의 값만 가질 수 있으나 “hard”라는 값을 입력하여 요청한 경우.
    
    ```json
    {
        "rating": [
            "\"asdasdasd\" is not a valid choice."
        ]
    }
    ```