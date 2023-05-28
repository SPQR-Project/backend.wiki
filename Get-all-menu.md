
|Method|url|view|
|------|---|---|
|GET|`/menu_m/:restaurant_id/:branch_id/:table_number/`|`Mobile Default/Menu Screen`|

- Trigger: Customer scans QR code, and the menu website opens up
- Description: Gets current menu for a specific branch of a restaurant(gets table number from 

## ↘️ Response

Route: `/menu_m/:1/:1/:1/`

### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "Get mobile Menu Success",
    "data": {
        "menu": [
            {
                "category_name": "메뉴",
                "main_menus": [
                    {
                        "id": 1,
                        "name": "콤보라이스",
                        "price": 11900,
                        "description": "Description 1",
                        "image_url": "image1.jpg",
                        "option_categories": [
                            {
                                "option_category_name": "사이드",
                                "option_menus": [
                                    {
                                        "id": 1,
                                        "name": "감자튀김",
                                        "price": 1000,
                                        "description": "Option Description A"
                                    },
                                    {
                                        "id": 2,
                                        "name": "나초",
                                        "price": 1000,
                                        "description": "Option Description B"
                                    }
                                ]
                            },
                            {
                                "option_category_name": "음료수",
                                "option_menus": [
                                    {
                                        "id": 3,
                                        "name": "콜라",
                                        "price": 1000,
                                        "description": "Option Description C"
                                    },
                                    {
                                        "id": 4,
                                        "name": "스프라이트",
                                        "price": 1000,
                                        "description": "Option Description C"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "id": 2,
                        "name": "치킨 오버 라이스",
                        "price": 11700,
                        "description": "Description 2",
                        "image_url": "image2.jpg",
                        "option_categories": [
                            {
                                "option_category_name": "사이드",
                                "option_menus": [
                                    {
                                        "id": 5,
                                        "name": "감자튀김",
                                        "price": 1000,
                                        "description": "Option Description A"
                                    },
                                    {
                                        "id": 6,
                                        "name": "나초",
                                        "price": 1000,
                                        "description": "Option Description B"
                                    }
                                ]
                            },
                            {
                                "option_category_name": "음료수",
                                "option_menus": [
                                    {
                                        "id": 7,
                                        "name": "콜라",
                                        "price": 1000,
                                        "description": "Option Description C"
                                    },
                                    {
                                        "id": 8,
                                        "name": "스프라이트",
                                        "price": 1000,
                                        "description": "Option Description C"
                                    }
                                ]
                            }
                        ]
                    }
                ]
            },
            {
                "category_name": "세트",
                "main_menus": [
                    {
                        "id": 3,
                        "name": "치킨 오버 라이스 세트",
                        "price": 16700,
                        "description": "Description 3",
                        "image_url": "image3.jpg",
                        "option_categories": [
                            {
                                "option_category_name": "사이드",
                                "option_menus": [
                                    {
                                        "id": 9,
                                        "name": "감자튀김",
                                        "price": 1000,
                                        "description": "Option Description A"
                                    },
                                    {
                                        "id": 10,
                                        "name": "나초",
                                        "price": 1000,
                                        "description": "Option Description B"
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


