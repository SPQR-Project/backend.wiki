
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
Route: `/cart_m/1/1/1/`
* Returns ALL suborders
```JSON
{
  "status": 200,
  "success": true,
  "message": "Get web Orders Success",
  "Accepted": [
    {
      "table_number": 1,
      "sub_orders": [
        {
          "sub_order_id": 1,
          "main_menus": [
            {
              "id": 1,
              "name": "Main Menu 1",
              "price": 20000,
              "option_menus": [
                {
                  "name": "Option Menu 1",
                  "price": 1000
                },
                {
                  "name": "Option Menu 1",
                  "price": 1000
                }
              ]
            },
            {
              "id": 2,
              "name": "Main Menu 2",
              "price": 15000,
              "option_menus": [
                {
                  "name": "Option Menu 2",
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
    },
    {
      "table_number": 2,
      "sub_orders": [
        {
          "sub_order_id": 1,
          "main_menus": [
            {
              "id": 1,
              "name": "Main Menu 1",
              "price": 20000,
              "option_menus": [
                {
                  "name": "Option Menu 1",
                  "price": 1000
                },
                {
                  "name": "Option Menu 1",
                  "price": 1000
                }
              ]
            }
          ]
        }
      ]
    }
  ],
  "Pending": [
    {
      "table_number": 3,
      "sub_orders": [
        {
          "sub_order_id": 1,
          "main_menus": [
            {
              "id": 1,
              "name": "Main Menu 1",
              "price": 20000,
              "option_menus": [
                {
                  "name": "Option Menu 1",
                  "price": 1000
                },
                {
                  "name": "Option Menu 1",
                  "price": 1000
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
          "sub_order_id": 1,
          "main_menus": [
            {
              "id": 1,
              "name": "Main Menu 1",
              "price": 20000,
              "option_menus": [
                {
                  "name": "Option Menu 1",
                  "price": 1000
                },
                {
                  "name": "Option Menu 1",
                  "price": 1000
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```
