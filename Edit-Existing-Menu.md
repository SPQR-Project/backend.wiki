
|Method|url|view|
|------|---|---|
|PUT|`/menu_w/:restaurant_id/:branch_id/:menu_id/menu`|`Web Menu Edit Screen`|

Order
- Trigger: Restaurant(only HQ has permission) clicks on submit updated menu button
- Description: Post an update to an existing menu in the database. In this case, the default display_order for will be the current max + 1 (calculated in the front end)
- Impacted tables: main category -> main menu -> option category -> option menu, branch_menu_status
* All request is sent under the assumption that the branch_id exists already.

Input data will be the same as the POST API:
- If no image is sent, have the image file empty.
- If **no update** to the original data, send the **same string value**
- If **deleting an entry** of the original data, send an **empty string value**

## Request Body

Form data
|key|Format|example|
|------|---|------|
|category|string|"인기 메뉴"|
|image|file|이미지 파일|
|name|string|"파인애플 피자"|
|price|int|19000|
|description|string|"맛있는 피자"|
|display_order|int|7|
|option_categories|array|하단 참조|

Option categories:
```JSON
[
      {
          "option_category_name": "사이드 ",
          "display_order": 1,
          "option_menus": [
              {
                  "name": "감자튀김",
                  "price": 7000,
                  "display_order": 1
              }
          ]
      },
      {
          "option_category_name": "음료",
          "display_order": 2,
          "option_menus": [
              {
                  "name": "사이다",
                  "price": 2000,
                  "display_order": 1
              },
              {
                  "name": "콜라",
                  "price": 2000,
                  "display_order": 2
              }
          ]
      },
      {
          "option_category_name": "",
          "display_order": 0,
          "option_menus": [
              {
                  "name": "",
                  "price": 0
              }
          ]
      }
    ]
  }
]
```

총 데이터 포맷 (참고용)
```JSON
{
  "category": "인기 메뉴",
  "image": imagefile
  "name": "파인애플 피자",
  "price": 19000,
  "description": "맛있는 피자",
  "display_order": 7
  "option_categories": [
      {
          "option_category_name": "사이드 ",
          "display_order": 1,
          "option_menus": [
              {
                  "name": "감자튀김",
                  "price": 7000,
                  "display_order": 1
              }
          ]
      },
      {
          "option_category_name": "음료",
          "display_order": 2,
          "option_menus": [
              {
                  "name": "사이다",
                  "price": 2000,
                  "display_order": 1
              },
              {
                  "name": "콜라",
                  "price": 2000,
                  "display_order": 2
              }
          ]
      },
      {
          "option_category_name": "",
          "display_order": 1,
          "option_menus": [
              {
                  "name": "",
                  "price": 0,
                  "display_order": 1
              }
          ]
      }
  ]
}
```


## ↘️ Response


### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "Menu successfully updated: menu id {menu_id}"
}
```