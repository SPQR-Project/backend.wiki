
|Method|url|view|
|------|---|---|
|GET|`/cart_m/:restaurant_id/:branch_id/:table_number/`|`Mobile Cart Screen`|

- Trigger: Customer clicks on cart, and cart opens up
- Description: Gets customer's past sub_orders, if order is active/past sub_orders exist. If it doesn't, return empty array. Current cart is stored in a local storage. 

## ↘️ Response

Route: `/cart_m/1/1/1/`

### 🔵 success 

IF PAST SUB_ORDERS DO NOT EXIST/ORDER IS NOT ACTIVE:
```JSON
{
    "status": 200,
    "success": true,
    "message": "No past orders found for the provided restaurant_id, branch_id, and table_number.",
    "data": []
}
```

IF PAST SUB_ORDERS EXIST/ORDER IS ACTIVE : 
```JSON
{
    "status": 200,
    "success": true,
    "message": "Get mobile Past Orders Success",
    "data": {
        "past_orders": [
            {
                "sub_order_id": "1",
                "main_menus": [
                    {
                        "name": "Main Menu 1",
                        "price": 20000,
                        "option_menus": [
                            {
                                "name": "Option Menu 1",
                                "price": 1000
                            },
                            {
                                "name": "Option Menu 2",
                                "price": 1000
                            }
                        ]
                    }
                ]
            }
        ]
    }
}
```