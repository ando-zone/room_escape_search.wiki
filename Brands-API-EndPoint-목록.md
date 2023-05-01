# Brands API EndPoint 목록

- **EndPoint**
    
    ```
    GET /api/v1/brands
    ```
    
    - **응답 코드 및 응답 본문:**
    
    **모든 방탈출 브랜드 목록을 나타내는 배열입니다. 하나의 객체는 아래와 같은 속성을 가집니다.**
    
    **성공 (HTTP 200 OK)**
    
    | 속성 | 타입 | 설명 |
    | --- | --- | --- |
    | pk | number | 방탈출 게임의 고유 식별 번호 |
    | name | string | 방탈출 브랜드 이름 |
    | description | string | 해당 브랜드에 대한 설명 |
    | average_rating | number | 해당 브랜드에 속한 지점들의 평점 평균 |
    
    ```json
    [
        {
            "pk": 1,
            "name": "키이스케이프",
            "description": "대한민국 1등 방탈출 카페",
            "average_rating": 0
        },
        {
            "pk": 2,
            "name": "방탈출, 단편선",
            "description": "We are, as a species, addicted to stories.",
            "average_rating": 0
        },
        {
            "pk": 3,
            "name": "넥스트에디션",
            "description": "한 편의 영화 같은 방탈출 카페",
            "average_rating": 0
        },
        {
            "pk": 4,
            "name": "제로월드",
            "description": ".",
            "average_rating": 3.5
        },
        {
            "pk": 5,
            "name": "솔버",
            "description": ".",
            "average_rating": 0
        }
    ]
    ```