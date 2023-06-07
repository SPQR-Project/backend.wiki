
|Method|url|view|
|------|---|---|
|GET|`/menu_m/:restaurant_id/:branch_id/:table_number/`|`Mobile Default/Menu Screen`|

- Trigger: Customer scans QR code, and the menu website opens up
- Description: Gets current menu for a specific branch of a restaurant

## ↘️ Response

Route: `/menu_m/1/1/1/`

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
                "main_menus": [
                    {
                        "id": 1,
                        "name": "콤보라이스 (Combo Rice)",
                        "price": 11900,
                        "description": "바스마티라이스, 양상추, 토마토, 그릴에서 볶은 닭고기와 양고기, 화이트소스, 레드소스, 할라피뇨, 플랫브레드",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/1.PNG"
                    },
                    {
                        "id": 2,
                        "name": "치킨 오버 라이스 (Chicken Over Rice)",
                        "price": 11700,
                        "description": "바스마티라이스, 양상추, 토마토, 그릴에서 볶은 닭고기, 화이트소스, 레드소스, 할라피뇨, 플랫브레드",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/2.PNG"
                    },
                    {
                        "id": 3,
                        "name": "램 오버 라이스 (Lamb Over Rice",
                        "price": 11900,
                        "description": "바스마티라이스, 양상추, 토마토, 그릴에서 볶은 양고기, 화이트소스, 레드소스, 할라피뇨, 플랫브레드",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/3.PNG"
                    },
                    {
                        "id": 4,
                        "name": "램 라이스 랩 (Lamb Rice Wrap)",
                        "price": 9900,
                        "description": "",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/4.PNG"
                    },
                    {
                        "id": 5,
                        "name": "치킨 라이스 랩 (Chicken Rice Wrap)",
                        "price": 9700,
                        "description": "",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/5.PNG"
                    }
                ]
            },
            {
                "category_name": "메뉴",
                "main_menus": []
            },
            {
                "category_name": "세트",
                "main_menus": []
            },
            {
                "category_name": "사이드 메뉴",
                "main_menus": []
            },
            {
                "category_name": "소스 종류",
                "main_menus": []
            },
            {
                "category_name": "음료",
                "main_menus": []
            }
        ]
    }
}
```


