
|Method|url|view|request|
|------|---|---|---|
|GET|`/menu_m/:restaurant_id/:branch_id/:table_number/`|Default/Menu View||

**- 의문점 1: 테이블 별로 내려주는 메뉴가 다른건지? 그렇지 않다면 GET Method에서는 :table_number가 필요할까?**
- 어차피 테이블 넘버는 프론트 쪽에서 들고 있으니까 POST Method로 손님 -> 가게한테 주문서를 보낼때만 필요할 듯

## ↗️ Request Header


## ↘️ Response


### 🔵 success 

```JSON
{
  "menu": [
    {
      "category_name": "Main Category 1",
      "main_menus": [
        {
          "id": 1,
          "name": "Main Menu 1",
          "price": 20000,
          "description": "Main Menu 1 Description",
          "image_url": "Main Menu 1 Image URL",
          "option_categories": [
            {
              "option_category_name": "Option Category 1",
              "option_menus": [
                {
                  "id": 1,
                  "name": "Option Menu 1",
                  "price": 1000,
                  "description": "Option menu 1 Description"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}

```

> 한 pageIdx 당 보드게임 데이터 10개씩 내려줍니다.

### ❌ Fail

* 서버 에러

```
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```


