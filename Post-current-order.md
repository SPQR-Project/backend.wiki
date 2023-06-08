
|Method|url|view|
|------|---|---|
|GET|`/cart_m/:restaurant_id/:branch_id/:table_number/`|`Mobile Cart Screen`|

- Trigger: Customer clicks on submit order button in cart, and current cart/order is sent to the db
- Description: Posts customer's current cart/order to db. 

*Every post request is a sub_order. n sub_orders make up 1 order

Scenario 1: If order is not active/"order status" is 0 in "orders" table for the table number. Physically, this means that this is a new customer sitting at the table, making the first order.
    1. Calculate the sum for the current order at the backend(In this case, only 1 sub_order exists, so the price for sub_order == order). 
    We'll call this sum "Current Sum". 
    1. Insert data into "orders" table with 1 as "order status"(indicate that now order is active) and "Current Sum" as "total_price"
    2. Then, get the same id from "orders" table from the past insertion and insert data into "sub_orders" table with the "order status" as 
    pending(indicate that the restaurant has received an order) and "Current Sum" as "partial_price". 
    3. Then, get the same id from "sub_orders" table from the past insertion and insert data into "order_items" table.
    4. Lastly, get the same id from "order_items" table from the past insertion and insert data into "order_items_options" table 

- Table Hierachy: orders < sub_orders < order_items < order_item_options

## Request
```JSON
{
  "current_order": [
    {
      "restaurant_id": 1,
      "branch_id": 1,
      "table_number": 1,
     "main_menus": [
        {
          "id": 1,
          "price": 10000,
          "option_menus": [
            {
              "id": 1,
              "price": 1000
            },
            {
              "id": 2,
              "price": 1000
            }
          ]
        }
      ]
    }
  ]
}
```


## ↘️ Response

Route: `/cart_m/1/1/1/`

### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "Order successfully created/updated."
}
```