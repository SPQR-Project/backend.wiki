
|Method|url|view|
|------|---|---|
|GET|`/cart_m/:restaurant_id/:branch_id/:table_number/`|`Mobile Cart Screen`|

- Trigger: Customer clicks on cart, and cart open up
- Description: Gets customer's past sub_orders, if order is active/past sub_orders exist. If they don't, return empty array. Current cart is stored in a local storage. 

## ↘️ Response

Route: `/cart_m/1/1/1/`

### 🔵 success 

```JSON
IF PAST SUB_ORDERS EXIST: 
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

{
    "status": 200,
    "success": true,
    "message": "No past orders found for the provided restaurant_id, branch_id, and table_number.",
    "data": []
}
```