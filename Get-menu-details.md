
|Method|url|view|
|------|---|---|
|GET|`/menu_m/:restaurant_id/:branch_id/:table_number/:menu_id/`|`Mobile Menu Details Screen`|

- Trigger: Customer clicks on a specific menu, and the menu details open up
- Description: Gets details of the selected menu

## ↘️ Response

Route: `/menu_m/1/1/1/1/`

### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "Get mobile Menu Details Success",
    "data": {
        "menu details": {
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
    }
}
```
