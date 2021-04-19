# API 설계
## 1. 밥찬들(카테고리)별 목록조회 API


## 2. 메인요리 목록조회 API
| 요청 메서드 |  URL  |
| :---------: | :---: |
|     GET     | /main |
### 응답 포맷
```json
{
  "mainList" : [
     {
        "id" : 0,
        "name" : "맛있는 치킨",
        "description" : "편식하는 아이도 좋아하는 무언가",
        "normalPrice" : 5000,
        "salePrice" : 5000,
        "eventBadgeList" : [
           { "name" : "이벤트 특가", "colorHex" : "A86455" }, 
           { "name" : "런칭 특가", "colorHex" : "B82455" }
        ]
     }
  ],
}
```

## 2. 국물요리 목록조회 API
| 요청 메서드 |  URL  |
| :---------: | :---: |
|     GET     | /soup |
### 응답 포맷
```json
{
  "soupList" : [
     {
        "id" : 0,
        "name" : "맛있는 국물",
        "description" : "편식하는 아이도 좋아하는 무언가",
        "normalPrice" : 5000,
        "salePrice" : 5000,
        "eventBadgeList" : [
           { "name" : "이벤트 특가", "colorHex" : "A86455" }, 
           { "name" : "런칭 특가", "colorHex" : "B82455" }
        ]
     }
  ]
}
```

## 3. 반찬요리 목록조회 API
| 요청 메서드 |  URL  |
| :---------: | :---: |
|     GET     | /side |
### 응답 포맷
```json
{
  "sideList" : [
     {
        "id" : 0,
        "name" : "맛있는 반찬",
        "description" : "편식하는 아이도 좋아하는 무언가",
        "normalPrice" : 5000,
        "salePrice" : 5000,
        "eventBadgeList" : [
           { "name" : "이벤트 특가", "colorHex" : "A86455" }, 
           { "name" : "런칭 특가", "colorHex" : "B82455" }
        ]
     }
  ]
}
```