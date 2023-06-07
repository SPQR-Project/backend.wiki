
|Method|url|view|
|------|---|---|
|GET|`/cart_m/:restaurant_id/:branch_id/:table_number/`|`Mobile Cart Screen`|

- Trigger: Customer clicks on cart, and cart opens up
- Description: Gets customer's past sub_orders, if order is active/past sub_orders exist. If it doesn't, return empty array. Current cart is stored in a local storage. 

## ↘️ Response


### 🔵 success 

IF PAST SUB_ORDERS DO NOT EXIST/ORDER IS NOT ACTIVE:
Route: `/cart_m/1/1/3/`

```JSON
{
    "status": 200,
    "success": true,
    "message": "No past orders found for the provided restaurant_id, branch_id, and table_number.",
    "data": []
}
```

IF PAST SUB_ORDERS EXIST/ORDER IS ACTIVE : 
Route: `/cart_m/1/1/1/`
* Returns ALL suborders
```JSON
{
    "status": 200,
    "success": true,
    "message": "Get mobile Past Orders Success",
    "data": {
        "past_orders": [
            [
                {
                    "sub_order_id": 1,
                    "order_status": "Accepted",
                    "main_menus": [
                        {
                            "name": "램 오버 라이스 (Lamb Over Rice",
                            "price": 11900,
                            "option_menus": [
                                {
                                    "name": "케이준 핫 프라이즈 (Cajun Hot Fries)",
                                    "price": 8400
                                },
                                {
                                    "name": "콜라 (Coke) 355ml",
                                    "price": 3000
                                }
                            ]
                        }
                    ]
                },
                {
                    "sub_order_id": 2,
                    "order_status": "Pending",
                    "main_menus": [
                        {
                            "name": "치킨 오버 라이스 (Chicken Over Rice)",
                            "price": 11700,
                            "option_menus": [
                                {
                                    "name": "플랫브레드 1장 6조각 (Flat Bread)",
                                    "price": 1000
                                },
                                {
                                    "name": "살사소스 (Salsa Sauce)",
                                    "price": 800
                                }
                            ]
                        }
                    ]
                },
                {
                    "sub_order_id": 3,
                    "order_status": "Pending",
                    "main_menus": [
                        {
                            "name": "콤보라이스 (Combo Rice)",
                            "price": 11900,
                            "option_menus": [
                                {
                                    "name": "레귤러 (Regular)",
                                    "price": 0
                                },
                                {
                                    "name": "점보 (Jumbo) 사이즈 업",
                                    "price": 2500
                                }
                            ]
                        }
                    ]
                },
                {
                    "sub_order_id": 5,
                    "order_status": "Pending",
                    "main_menus": [
                        {
                            "name": "콤보라이스 (Combo Rice)",
                            "price": 11900,
                            "option_menus": [
                                {
                                    "name": "레귤러 (Regular)",
                                    "price": 0
                                },
                                {
                                    "name": "점보 (Jumbo) 사이즈 업",
                                    "price": 2500
                                }
                            ]
                        }
                    ]
                }
            ]
        ]
    }
}
```