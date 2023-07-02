
|Method|url|view|
|------|---|---|
|GET|`/menu/:restaurant_id/:branch_id/:table_number/`|`Mobile Default/Menu Screen`,`Web Menu Screen`|

- Trigger: Customer scans QR code, and the menu website opens up, Restaurant opens the menu screen
- Description: Gets current menu for a specific branch of a restaurant
- Order: Sort main_menu_categories, main_menus by their display order.

## ↘️ Response

Route: `/menu/1/1/1/`

### 🔵 success 

```JSON

|Method|url|view|
|------|---|---|
|GET|`/menu/:restaurant_id/:branch_id/:table_number/`|`Mobile Default/Menu Screen`,`Web Menu Screen`|

- Trigger: Customer scans QR code, and the menu website opens up, Restaurant opens the menu screen
- Description: Gets current menu for a specific branch of a restaurant
- Order: Sort main_menu_categories, main_menus by their display order.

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
		“display_order”: 1
                "main_menus": [
                    {
                        "id": 1,
                        "name": "콤보라이스 (Combo Rice)",
                        "price": 11900,
                        "description": "바스마티라이스, 양상추, 토마토, 그릴에서 볶은 닭고기와 양고기, 화이트소스, 레드소스, 할라피뇨, 플랫브레드",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/1.PNG"
         		“display_order”: 1,
			“order_status”: 1 
                    },
                    {
                        "id": 2,
                        "name": "치킨 오버 라이스 (Chicken Over Rice)",
                        "price": 11700,
                        "description": "바스마티라이스, 양상추, 토마토, 그릴에서 볶은 닭고기, 화이트소스, 레드소스, 할라피뇨, 플랫브레드",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/2.PNG”,
			“display_order”: 2,
			“order_status”: 1
                    },
                    {
                        "id": 3,
                        "name": "램 오버 라이스 (Lamb Over Rice",
                        "price": 11900,
                        "description": "바스마티라이스, 양상추, 토마토, 그릴에서 볶은 양고기, 화이트소스, 레드소스, 할라피뇨, 플랫브레드",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/3.PNG"
			“display_order”: 3,
			“order_status”: 1
                    },
                    {
                        "id": 4,
                        "name": "램 라이스 랩 (Lamb Rice Wrap)",
                        "price": 9900,
                        "description": "",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/4.PNG"
			“display_order”: 4,
			“order_status”: 1
                    },
                    {
                        "id": 5,
                        "name": "치킨 라이스 랩 (Chicken Rice Wrap)",
                        "price": 9700,
                        "description": "",
                        "image_url": "https://spqr-menu.s3.ap-northeast-2.amazonaws.com/1/5.PNG"
			“display_order”: 5,
			“order_status”: 1
                    }
                ]
            },
            {
                "category_name": "메뉴",
		“display_order”: 2,
                "main_menus": […]
            }
        ]
    }
}
```


