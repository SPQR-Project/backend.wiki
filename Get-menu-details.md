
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
        "menu details": {
            "id": 1,
            "name": "콤보라이스",
            "price": 11900,
            "description": "Description 1",
            "image_url": "image1.jpg",
            "option_categories": [
                {
                    "option_category_name": "사이드",
		     "display_order": 1,
                    "option_menus": [
                        {
                            "id": 1,
                            "name": "감자튀김",
                            "price": 1000,
                            "description": "Option Description A",
			     "display_order": 1,
                        },
                        {
                            "id": 2,
                            "name": "나초",
                            "price": 1000,
                            "description": "Option Description B",
		 	     "display_order": 2,
                        }
                    ]
                },
                {
                    "option_category_name": "음료수",
	            "display_order": 2,
                    "option_menus": [
                        {
                            "id": 3,
                            "name": "콜라",
                            "price": 1000,
                            "description": "Option Description C",
			     "display_order": 1,
                        },
                        {
                            "id": 4,
                            "name": "스프라이트",
                            "price": 1000,
                            "description": "Option Description C",
		            "display_order": 2,
                        }
                    ]
                }
            ]
        }
    }
}
```
