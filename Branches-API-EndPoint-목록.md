# Branches API EndPoint 목록

- **EndPoint**
    
    ```
    **GET /api/v1/branches**
    ```
    
    - **쿼리 매개 변수(Query Parameters)**
    
    | 이름 | 타입 | 설명 | 필수여부 |
    | --- | --- | --- | --- |
    | page | int | 페이지 넘버로 한 페이지 당 최대 3개의 리뷰를 보여줌. | optional, default is 1 |
    - **응답 코드 및 응답 본문:**
    
    **모든 방탈출 지점의 목록을 나타내는 배열입니다. 하나의 객체는 아래와 같은 속성을 가집니다.**
    
    **성공 (HTTP 200 OK)**
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | pk | number | 방탈출 지점의 고유 식별 번호 |
    | name | string | 방탈출 지점의 이름 |
    | address | string | 방탈출 지점의 주소 |
    | booking_link | string | 해당 방탈출 지점에 대한 예약 링크 |
    | brand | string | 해당 방탈출 지점이 속한 브랜드의 정보 |
    | average_rating | number | 방탈출 지점에 속한 게임들의 평점 평균 |
    
    ```json
    [
        {
            "pk": 1,
            "name": "제로월드 강남점",
            "address": "서울특별시 서초구 서초대로 73길 40 지하 1층",
            "booking_link": "https://www.dpsnnn.com/reserve",
            "brand": {
                "pk": 4,
                "name": "제로월드",
                "description": "."
            },
    	"average_rating": 3.5
        },
        {
            "pk": 2,
            "name": "제로월드 성북점",
            "address": "서울특별시 성북구 오패산로 40 지상 3층",
            "booking_link": "https://www.dpsnnn.com/reserve",
            "brand": {
                "pk": 4,
                "name": "제로월드",
                "description": "."
            },
    	"average_rating": 0
        }
    ]
    ```