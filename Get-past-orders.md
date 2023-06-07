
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

```JSON
{
    "status": 200,
    "success": true,
    "message": "Get mobile Past Orders Success",
    "data": {
        "past_orders": [
            {
                "sub_order_id": 1,
                "main_menus": [
                    {
                        "name": "램 오버 라이스 (Lamb Over Rice",
                        "price": 11900,
                        "option_menus": [
                            {
                                "option_category_name": "라이스 사이즈 선택",
                                "option_menus": [
                                    {
                                        "id": 37,
                                        "name": "레귤러 (Regular)",
                                        "price": 0,
                                        "description": ""
                                    },
                                    {
                                        "id": 38,
                                        "name": "점보 (Jumbo) 사이즈 업",
                                        "price": 2500,
                                        "description": ""
                                    }
                                ]
                            },
                            {
                                "option_category_name": "추가 선택",
                                "option_menus": [
                                    {
                                        "id": 39,
                                        "name": "화이트소스(White Sauce)",
                                        "price": 1000,
                                        "description": ""
                                    },
                                    {
                                        "id": 40,
                                        "name": "레드소스 (Red Sauce)",
                                        "price": 500,
                                        "description": ""
                                    },
                                    {
                                        "id": 41,
                                        "name": "플랫브레드 1장 6조각 (Flat Bread)",
                                        "price": 1000,
                                        "description": ""
                                    },
                                    {
                                        "id": 42,
                                        "name": "할라피뇨 (Jalapeno)",
                                        "price": 800,
                                        "description": ""
                                    },
                                    {
                                        "id": 43,
                                        "name": "살사소스 (Salsa Sauce)",
                                        "price": 800,
                                        "description": ""
                                    }
                                ]
                            },
                            {
                                "option_category_name": "사이드 추가",
                                "option_menus": [
                                    {
                                        "id": 44,
                                        "name": "베이컨 치즈 프라이즈 (Bacon Cheese Fries)",
                                        "price": 8400,
                                        "description": ""
                                    },
                                    {
                                        "id": 45,
                                        "name": "케이준 핫 프라이즈 (Cajun Hot Fries)",
                                        "price": 8400,
                                        "description": ""
                                    }
                                ]
                            },
                            {
                                "option_category_name": "음료 추가 선택",
                                "option_menus": [
                                    {
                                        "id": 46,
                                        "name": "콜라 (Coke) 355ml",
                                        "price": 3000,
                                        "description": ""
                                    },
                                    {
                                        "id": 47,
                                        "name": "제로콜라 (Zero Coke) 355ml",
                                        "price": 3000,
                                        "description": ""
                                    },
                                    {
                                        "id": 48,
                                        "name": "닥터페퍼 (Dr.Pepper) 355ml",
                                        "price": 3000,
                                        "description": ""
                                    },
                                    {
                                        "id": 49,
                                        "name": "스프라이트 (Sprite) 355ml",
                                        "price": 3000,
                                        "description": ""
                                    },
                                    {
                                        "id": 50,
                                        "name": "환타 (Fanta Orange) 355ml",
                                        "price": 3000,
                                        "description": ""
                                    },
                                    {
                                        "id": 51,
                                        "name": "시그램 레몬 (Sparkling Water Lemon) 355ml",
                                        "price": 3000,
                                        "description": ""
                                    },
                                    {
                                        "id": 52,
                                        "name": "시그램 라임 (Sparkling Water Lime) 355ml",
                                        "price": 3000,
                                        "description": ""
                                    },
                                    {
                                        "id": 53,
                                        "name": "시그램 플레인 (Sparkling Water Plain) 355ml",
                                        "price": 3000,
                                        "description": ""
                                    },
                                    {
                                        "id": 54,
                                        "name": "물 (Water) 500ml",
                                        "price": 1000,
                                        "description": ""
                                    }
                                ]
                            }
                        ]
                    }
                ]
            }
        ]
    }
}
```