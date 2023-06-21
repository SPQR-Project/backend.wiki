
|Method|url|view|
|------|---|---|
|GET|`/order_w/:restaurant_id/:branch_id/`|`Web Default/Order Screen`|

- Trigger: Restaurant logs-in or clicks the order tab, the order screen open up
- Description: Gets "Accepted" and "Pending" sub_orders for opened orders by table, by branch, and by restaurant 

## ↘️ Response


### 🔵 success 

IF NO ORDER IS OPEN/NO ORDER IS ACTIVE/NO ORDER HAS ORDER_STATUS OF 1:
Route: `/order_w/1/1/`

```JSON
{
    "status": 200,
    "success": true,
    "message": "No orders currently open for the provided restaurant_id, branch_id.",
    "data": []
}
```

IF OPENED ORDERS EXIST/AT LEAST 1 ORDER IS ACTIVE/AT LEAST 1 HAS ORDER_STATUS OF 1: 
Route: `/order_w/1/1/`
* Returns ALL suborders
```JSON
{
    "status": 200,
    "success": true,
    "message": "Get all orders for web Success",
    "data": {
        "Accepted": [
            {
                "table_number": 1,
                "sub_orders": [
                    {
                        "sub_order_id": 75,
                        "main_menus": [
                            {
                                "id": 18,
                                "name": "치킨 랩 샌드위치 세트 (Chicken Wrap Sandwich Set)",
                                "price": 11700,
                                "option_menus": []
                            }
                        ]
                    }
                ]
            }
        ],
        "Pending": [
            {
                "table_number": 1,
                "sub_orders": [
                    {
                        "sub_order_id": 71,
                        "main_menus": [
                            {
                                "id": 1,
                                "name": "콤보라이스 (Combo Rice)",
                                "price": 11900,
                                "option_menus": [
                                    {
                                        "name": "점보 (Jumbo) 사이즈 업",
                                        "price": 2500
                                    },
                                    {
                                        "name": "레드소스 (Red Sauce)",
                                        "price": 500
                                    }
                                ]
                            },
                            {
                                "id": 1,
                                "name": "콤보라이스 (Combo Rice)",
                                "price": 11900,
                                "option_menus": [
                                    {
                                        "name": "점보 (Jumbo) 사이즈 업",
                                        "price": 2500
                                    },
                                    {
                                        "name": "레드소스 (Red Sauce)",
                                        "price": 500
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "sub_order_id": 72,
                        "main_menus": [
                            {
                                "id": 14,
                                "name": "램 오버 라이스 세트 (Lamb Over Rice Set",
                                "price": 16900,
                                "option_menus": [
                                    {
                                        "name": "점보 (Jumbo) 사이즈 업",
                                        "price": 2500
                                    },
                                    {
                                        "name": "제로콜라 (Zero Coke) 355ml",
                                        "price": 3000
                                    },
                                    {
                                        "name": "케이준 핫 프라이즈 (Cajun Hot Fries)",
                                        "price": 8400
                                    },
                                    {
                                        "name": "화이트소스(White Sauce)",
                                        "price": 1000
                                    },
                                    {
                                        "name": "플랫브레드 1장 6조각 (Flat Bread)",
                                        "price": 1000
                                    }
                                ]
                            },
                            {
                                "id": 14,
                                "name": "램 오버 라이스 세트 (Lamb Over Rice Set",
                                "price": 16900,
                                "option_menus": [
                                    {
                                        "name": "점보 (Jumbo) 사이즈 업",
                                        "price": 2500
                                    },
                                    {
                                        "name": "제로콜라 (Zero Coke) 355ml",
                                        "price": 3000
                                    },
                                    {
                                        "name": "케이준 핫 프라이즈 (Cajun Hot Fries)",
                                        "price": 8400
                                    },
                                    {
                                        "name": "화이트소스(White Sauce)",
                                        "price": 1000
                                    },
                                    {
                                        "name": "플랫브레드 1장 6조각 (Flat Bread)",
                                        "price": 1000
                                    }
                                ]
                            },
                            {
                                "id": 14,
                                "name": "램 오버 라이스 세트 (Lamb Over Rice Set",
                                "price": 16900,
                                "option_menus": [
                                    {
                                        "name": "점보 (Jumbo) 사이즈 업",
                                        "price": 2500
                                    },
                                    {
                                        "name": "제로콜라 (Zero Coke) 355ml",
                                        "price": 3000
                                    },
                                    {
                                        "name": "케이준 핫 프라이즈 (Cajun Hot Fries)",
                                        "price": 8400
                                    },
                                    {
                                        "name": "화이트소스(White Sauce)",
                                        "price": 1000
                                    },
                                    {
                                        "name": "플랫브레드 1장 6조각 (Flat Bread)",
                                        "price": 1000
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "sub_order_id": 73,
                        "main_menus": [
                            {
                                "id": 18,
                                "name": "치킨 랩 샌드위치 세트 (Chicken Wrap Sandwich Set)",
                                "price": 11700,
                                "option_menus": [
                                    {
                                        "name": "베이컨 치즈 프라이즈 (Bacon Cheese Fries)",
                                        "price": 8400
                                    },
                                    {
                                        "name": "화이트소스(White Sauce)",
                                        "price": 1000
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "sub_order_id": 74,
                        "main_menus": [
                            {
                                "id": 11,
                                "name": "치킨 랩 샌드위치 (Chicken Wrap Sandwich)",
                                "price": 6200,
                                "option_menus": []
                            }
                        ]
                    },
                    {
                        "sub_order_id": 77,
                        "main_menus": [
                            {
                                "id": 19,
                                "name": "램 랩 샌드위치 세트 (Lamb Wrap Sandwich Set)",
                                "price": 12000,
                                "option_menus": [
                                    {
                                        "name": "감자튀김 1/2",
                                        "price": 0
                                    },
                                    {
                                        "name": "할라피뇨 (Jalapeno)",
                                        "price": 800
                                    }
                                ]
                            },
                            {
                                "id": 19,
                                "name": "램 랩 샌드위치 세트 (Lamb Wrap Sandwich Set)",
                                "price": 12000,
                                "option_menus": [
                                    {
                                        "name": "감자튀김 1/2",
                                        "price": 0
                                    },
                                    {
                                        "name": "할라피뇨 (Jalapeno)",
                                        "price": 800
                                    }
                                ]
                            }
                        ]
                    }
                ]
            },
            {
                "table_number": 4,
                "sub_orders": [
                    {
                        "sub_order_id": 78,
                        "main_menus": [
                            {
                                "id": 1,
                                "name": "콤보라이스 (Combo Rice)",
                                "price": 11900,
                                "option_menus": [
                                    {
                                        "name": "레귤러 (Regular)",
                                        "price": 0
                                    },
                                    {
                                        "name": "베이컨 치즈 프라이즈 (Bacon Cheese Fries)",
                                        "price": 8400
                                    },
                                    {
                                        "name": "닥터페퍼 (Dr.Pepper) 355ml",
                                        "price": 3000
                                    }
                                ]
                            },
                            {
                                "id": 1,
                                "name": "콤보라이스 (Combo Rice)",
                                "price": 11900,
                                "option_menus": [
                                    {
                                        "name": "레귤러 (Regular)",
                                        "price": 0
                                    },
                                    {
                                        "name": "베이컨 치즈 프라이즈 (Bacon Cheese Fries)",
                                        "price": 8400
                                    },
                                    {
                                        "name": "닥터페퍼 (Dr.Pepper) 355ml",
                                        "price": 3000
                                    }
                                ]
                            },
                            {
                                "id": 2,
                                "name": "치킨 오버 라이스 (Chicken Over Rice)",
                                "price": 11700,
                                "option_menus": [
                                    {
                                        "name": "환타 (Fanta Orange) 355ml",
                                        "price": 3000
                                    }
                                ]
                            },
                            {
                                "id": 2,
                                "name": "치킨 오버 라이스 (Chicken Over Rice)",
                                "price": 11700,
                                "option_menus": [
                                    {
                                        "name": "환타 (Fanta Orange) 355ml",
                                        "price": 3000
                                    }
                                ]
                            }
                        ]
                    }
                ]
            },
            {
                "table_number": 10,
                "sub_orders": [
                    {
                        "sub_order_id": 79,
                        "main_menus": [
                            {
                                "id": 19,
                                "name": "램 랩 샌드위치 세트 (Lamb Wrap Sandwich Set)",
                                "price": 12000,
                                "option_menus": [
                                    {
                                        "name": "감자튀김 1/2",
                                        "price": 0
                                    },
                                    {
                                        "name": "나쵸",
                                        "price": 0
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
