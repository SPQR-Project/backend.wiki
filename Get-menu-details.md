
|Method|url|view|
|------|---|---|
|GET|`/menu/:restaurant_id/:branch_id/:table_number/:menu_id/`|`Mobile Menu Details Screen`|

- Trigger: Customer clicks on a specific menu, and the menu details open up, Restaruant clicks on a specific menu, and the menu details open up
- Description: Gets details of the selected menu
- Order: Sorts option_menu_categories, option_menus by their display order

## ↘️ Response

Route: `/menu/1/1/1/1/`

### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "Get detail mobile Menu Success",
    "data": {
        "menu_details": {
            "id": 1,
            "name": "콤보라이스 (Combo Rice)",
            "price": 11900,
            "description": "바스마티라이스, 양상추, 토마토, 그릴에서 볶은 닭고기와 양고기, 화이트소스, 레드소스, 할라피뇨, 플랫브레드",
            "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/1.PNG",
            "option_categories": [
                {
                    "option_category_name": "라이스 사이즈 선택",
                    "display_order": 1,
                    "option_menus": [
                        {
                            "id": 2,
                            "name": "점보 (Jumbo) 사이즈 업",
                            "price": 2500,
                            "description": "",
                            "display_order": 1
                        },
                        {
                            "id": 1,
                            "name": "레귤러 (Regular)",
                            "price": 0,
                            "description": "",
                            "display_order": 2
                        }
                    ]
                },
                {
                    "option_category_name": "사이드 추가",
                    "display_order": 2,
                    "option_menus": [
                        {
                            "id": 9,
                            "name": "케이준 핫 프라이즈 (Cajun Hot Fries)",
                            "price": 8400,
                            "description": "",
                            "display_order": 1
                        },
                        {
                            "id": 8,
                            "name": "베이컨 치즈 프라이즈 (Bacon Cheese Fries)",
                            "price": 8400,
                            "description": "",
                            "display_order": 2
                        }
                    ]
                },
                {
                    "option_category_name": "추가 선택",
                    "display_order": 3,
                    "option_menus": [
                        {
                            "id": 3,
                            "name": "화이트소스(White Sauce)",
                            "price": 1000,
                            "description": "",
                            "display_order": 1
                        },
                        {
                            "id": 4,
                            "name": "레드소스 (Red Sauce)",
                            "price": 500,
                            "description": "",
                            "display_order": 2
                        },
                        {
                            "id": 5,
                            "name": "플랫브레드 1장 6조각 (Flat Bread)",
                            "price": 1000,
                            "description": "",
                            "display_order": 3
                        },
                        {
                            "id": 6,
                            "name": "할라피뇨 (Jalapeno)",
                            "price": 800,
                            "description": "",
                            "display_order": 4
                        },
                        {
                            "id": 7,
                            "name": "살사소스 (Salsa Sauce)",
                            "price": 800,
                            "description": "",
                            "display_order": 5
                        }
                    ]
                },
                {
                    "option_category_name": "음료 추가 선택",
                    "display_order": 4,
                    "option_menus": [
                        {
                            "id": 10,
                            "name": "콜라 (Coke) 355ml",
                            "price": 3000,
                            "description": "",
                            "display_order": 1
                        },
                        {
                            "id": 11,
                            "name": "제로콜라 (Zero Coke) 355ml",
                            "price": 3000,
                            "description": "",
                            "display_order": 2
                        },
                        {
                            "id": 12,
                            "name": "닥터페퍼 (Dr.Pepper) 355ml",
                            "price": 3000,
                            "description": "",
                            "display_order": 3
                        },
                        {
                            "id": 13,
                            "name": "스프라이트 (Sprite) 355ml",
                            "price": 3000,
                            "description": "",
                            "display_order": 4
                        },
                        {
                            "id": 14,
                            "name": "환타 (Fanta Orange) 355ml",
                            "price": 3000,
                            "description": "",
                            "display_order": 5
                        },
                        {
                            "id": 15,
                            "name": "시그램 레몬 (Sparkling Water Lemon) 355ml",
                            "price": 3000,
                            "description": "",
                            "display_order": 6
                        },
                        {
                            "id": 16,
                            "name": "시그램 라임 (Sparkling Water Lime) 355ml",
                            "price": 3000,
                            "description": "",
                            "display_order": 7
                        },
                        {
                            "id": 17,
                            "name": "시그램 플레인 (Sparkling Water Plain) 355ml",
                            "price": 3000,
                            "description": "",
                            "display_order": 8
                        },
                        {
                            "id": 18,
                            "name": "물 (Water) 500ml",
                            "price": 1000,
                            "description": "",
                            "display_order": 9
                        }
                    ]
                }
            ]
        }
    }
}
```
