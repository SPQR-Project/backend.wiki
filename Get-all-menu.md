
|Method|url|view|
|------|---|---|
|GET|`/menu/:restaurant_id/:branch_id/:table_number/`|`Mobile Default/Menu Screen`,`Web Menu Screen`|

- Trigger: Customer scans QR code, and the menu website opens up, Restaurant opens the menu screen
- Description: Gets current menu for a specific branch of a restaurant
- Order: Sorts main_menu_categories, main_menus by their display order

## ↘️ Response

Route: `/menu/1/1/1/`

### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "Get mobile Menu Success",
    "data": {
        "menu": [
            {
                "category_name": "인기 메뉴",
                "display_order": 1,
                "main_menus": [
                    {
                        "id": 1,
                        "name": "콤보라이스 (Combo Rice)",
                        "price": 11900,
                        "description": "바스마티라이스, 양상추, 토마토, 그릴에서 볶은 닭고기와 양고기, 화이트소스, 레드소스, 할라피뇨, 플랫브레드",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/1.PNG",
                        "display_order": 1,
                        "menu_status": true
                    },
                    {
                        "id": 3,
                        "name": "램 오버 라이스 (Lamb Over Rice",
                        "price": 11900,
                        "description": "바스마티라이스, 양상추, 토마토, 그릴에서 볶은 양고기, 화이트소스, 레드소스, 할라피뇨, 플랫브레드",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/3.PNG",
                        "display_order": 2,
                        "menu_status": true
                    },
                    {
                        "id": 2,
                        "name": "치킨 오버 라이스 (Chicken Over Rice)",
                        "price": 11700,
                        "description": "바스마티라이스, 양상추, 토마토, 그릴에서 볶은 닭고기, 화이트소스, 레드소스, 할라피뇨, 플랫브레드",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/2.PNG",
                        "display_order": 3,
                        "menu_status": true
                    },
                    {
                        "id": 4,
                        "name": "램 라이스 랩 (Lamb Rice Wrap)",
                        "price": 9900,
                        "description": "",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/4.PNG",
                        "display_order": 4,
                        "menu_status": true
                    },
                    {
                        "id": 5,
                        "name": "치킨 라이스 랩 (Chicken Rice Wrap)",
                        "price": 9700,
                        "description": "",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/5.PNG",
                        "display_order": 5,
                        "menu_status": true
                    }
                ]
            },
            {
                "category_name": "메뉴",
                "display_order": 2,
                "main_menus": [
                    {
                        "id": 6,
                        "name": "치킨 오버 라이스 (Chicken Over Rice)",
                        "price": 11700,
                        "description": "바스마티라이스, 양상추, 토마토, 그릴에서 볶은 닭고기, 화이트소스, 레드소스, 할라피뇨, 플랫브레드",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/6.PNG",
                        "display_order": 1,
                        "menu_status": true
                    },
                    {
                        "id": 7,
                        "name": "램 오버 라이스 (Lamb Over Rice",
                        "price": 11900,
                        "description": "바스마티라이스, 양상추, 토마토, 그릴에서 볶은 양고기, 화이트소스, 레드소스, 할라피뇨, 플랫브레드",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/7.PNG",
                        "display_order": 2,
                        "menu_status": true
                    },
                    {
                        "id": 8,
                        "name": "콤보라이스 (Combo Rice)",
                        "price": 11900,
                        "description": "바스마티라이스, 양상추, 토마토, 그릴에서 볶은 닭고기와 양고기, 화이트소스, 레드소스, 할라피뇨, 플랫브레드",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/8.PNG",
                        "display_order": 3,
                        "menu_status": true
                    },
                    {
                        "id": 9,
                        "name": "치킨 라이스 랩 (Chicken Rice Wrap)",
                        "price": 9700,
                        "description": "",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/9.PNG",
                        "display_order": 4,
                        "menu_status": true
                    },
                    {
                        "id": 10,
                        "name": "램 라이스 랩 (Lamb Rice Wrap)",
                        "price": 9900,
                        "description": "",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/10.PNG",
                        "display_order": 5,
                        "menu_status": true
                    },
                    {
                        "id": 11,
                        "name": "치킨 랩 샌드위치 (Chicken Wrap Sandwich)",
                        "price": 6200,
                        "description": "",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/11.PNG",
                        "display_order": 6,
                        "menu_status": true
                    },
                    {
                        "id": 12,
                        "name": "램 랩 샌드위치 (Lamb Wrap Sandwich)",
                        "price": 6500,
                        "description": "",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/12.PNG",
                        "display_order": 7,
                        "menu_status": true
                    }
                ]
            },
            {
                "category_name": "사이드 메뉴",
                "display_order": 3,
                "main_menus": [
                    {
                        "id": 20,
                        "name": "베이컨 치즈 프라이즈 (Bacon Cheese Fries)",
                        "price": 8400,
                        "description": "",
                        "image_url": "",
                        "display_order": 1,
                        "menu_status": true
                    },
                    {
                        "id": 21,
                        "name": "케이준 핫 프라이즈 (Cajun Hot Fries)",
                        "price": 8400,
                        "description": "",
                        "image_url": "",
                        "display_order": 2,
                        "menu_status": true
                    }
                ]
            },
            {
                "category_name": "세트",
                "display_order": 4,
                "main_menus": [
                    {
                        "id": 13,
                        "name": "치킨 오버 라이스 세트 (Chicken Over Rice Set)",
                        "price": 16700,
                        "description": "치킨 오버 라이스 + 감자튀김 or 나쵸, 음료 선택",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/13.PNG",
                        "display_order": 1,
                        "menu_status": true
                    },
                    {
                        "id": 14,
                        "name": "램 오버 라이스 세트 (Lamb Over Rice Set",
                        "price": 16900,
                        "description": "램 오버 라이스 + 감자튀김 or 나쵸, 음료 선택",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/14.PNG",
                        "display_order": 2,
                        "menu_status": true
                    },
                    {
                        "id": 15,
                        "name": "콤보라이스 세트 (Combo Rice Set)",
                        "price": 16900,
                        "description": "콤보라이스 + 감자튀김 or 나쵸, 음료 선택",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/15.PNG",
                        "display_order": 3,
                        "menu_status": true
                    },
                    {
                        "id": 16,
                        "name": "치킨 라이스 랩 세트 (Chicken Rice Wrap Set)",
                        "price": 13900,
                        "description": "치킨 라이스 랩 + 감자튀김 or 나쵸, 음료 선택",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/16.PNG",
                        "display_order": 4,
                        "menu_status": true
                    },
                    {
                        "id": 17,
                        "name": "램 라이스 랩 세트 (Lamb Rice Wrap Set)",
                        "price": 14300,
                        "description": "랩 라이스 랩 + 감자튀김 or 나쵸, 음료 선택",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/17.PNG",
                        "display_order": 5,
                        "menu_status": true
                    },
                    {
                        "id": 18,
                        "name": "치킨 랩 샌드위치 세트 (Chicken Wrap Sandwich Set)",
                        "price": 11700,
                        "description": "치킨 랩 샌드위치 + 감자튀김 or 나쵸, 음료 선택",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/18.PNG",
                        "display_order": 6,
                        "menu_status": true
                    },
                    {
                        "id": 19,
                        "name": "램 랩 샌드위치 세트 (Lamb Wrap Sandwich Set)",
                        "price": 12000,
                        "description": "램 랩 샌드위치 + 감자튀김 or 나쵸, 음료 선택",
                        "image_url": "",
                        "display_order": 7,
                        "menu_status": true
                    }
                ]
            },
            {
                "category_name": "소스 종류",
                "display_order": 5,
                "main_menus": [
                    {
                        "id": 22,
                        "name": "화이트소스(White Sauce)",
                        "price": 1000,
                        "description": "",
                        "image_url": "",
                        "display_order": 1,
                        "menu_status": true
                    },
                    {
                        "id": 23,
                        "name": "레드소스 (Red Sauce)",
                        "price": 500,
                        "description": "",
                        "image_url": "",
                        "display_order": 2,
                        "menu_status": true
                    },
                    {
                        "id": 24,
                        "name": "플랫브레드 1장 6조각 (Flat Bread)",
                        "price": 1000,
                        "description": "",
                        "image_url": "",
                        "display_order": 3,
                        "menu_status": true
                    },
                    {
                        "id": 25,
                        "name": "할라피뇨 (Jalapeno)",
                        "price": 800,
                        "description": "",
                        "image_url": "",
                        "display_order": 4,
                        "menu_status": true
                    },
                    {
                        "id": 26,
                        "name": "살사소스 (Salsa Sauce)",
                        "price": 800,
                        "description": "",
                        "image_url": "",
                        "display_order": 5,
                        "menu_status": true
                    }
                ]
            },
            {
                "category_name": "음료",
                "display_order": 6,
                "main_menus": [
                    {
                        "id": 27,
                        "name": "콜라 (Coke) 355ml",
                        "price": 3000,
                        "description": "",
                        "image_url": "",
                        "display_order": 1,
                        "menu_status": true
                    },
                    {
                        "id": 28,
                        "name": "제로콜라 (Zero Coke) 355ml",
                        "price": 3000,
                        "description": "",
                        "image_url": "",
                        "display_order": 2,
                        "menu_status": true
                    },
                    {
                        "id": 29,
                        "name": "닥터페퍼 (Dr.Pepper) 355ml",
                        "price": 3000,
                        "description": "",
                        "image_url": "",
                        "display_order": 3,
                        "menu_status": true
                    },
                    {
                        "id": 30,
                        "name": "스프라이트 (Sprite) 355ml",
                        "price": 3000,
                        "description": "",
                        "image_url": "",
                        "display_order": 4,
                        "menu_status": true
                    },
                    {
                        "id": 31,
                        "name": "환타 (Fanta Orange) 355ml",
                        "price": 3000,
                        "description": "",
                        "image_url": "",
                        "display_order": 5,
                        "menu_status": true
                    },
                    {
                        "id": 32,
                        "name": "시그램 레몬 (Sparkling Water Lemon) 355ml",
                        "price": 3000,
                        "description": "",
                        "image_url": "",
                        "display_order": 6,
                        "menu_status": true
                    },
                    {
                        "id": 33,
                        "name": "시그램 라임 (Sparkling Water Lime) 355ml",
                        "price": 3000,
                        "description": "",
                        "image_url": "",
                        "display_order": 7,
                        "menu_status": true
                    },
                    {
                        "id": 34,
                        "name": "시그램 플레인 (Sparkling Water Plain) 355ml",
                        "price": 3000,
                        "description": "",
                        "image_url": "",
                        "display_order": 8,
                        "menu_status": true
                    },
                    {
                        "id": 35,
                        "name": "물 (Water) 500ml",
                        "price": 1000,
                        "description": "",
                        "image_url": "",
                        "display_order": 9,
                        "menu_status": true
                    }
                ]
            }
        ]
    }
}
```


