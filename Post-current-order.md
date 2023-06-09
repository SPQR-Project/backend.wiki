
|Method|url|view|
|------|---|---|
|GET|`/cart_m/:restaurant_id/:branch_id/:table_number/`|`Mobile Cart Screen`|

- Trigger: Customer clicks on submit order button in cart, and current cart/order is sent to the db
- Description: Posts customer's current cart/order to db. 

*Every post request is a sub_order. n sub_orders make up 1 order

1. Get the latest order by "update_time" for the "table_number" and check if "order status" is "0" or "1".

Scenario 1: If order is not active/"order status" is 0 in "orders" table for the table number. Physically, this means that this is a new customer sitting at the table, making the first order.
- Scenario 1-1: When the table number itself does not exist in the db, create a whole new entry
- Scenario 1-2: When the table number exists in the db, meaning that there has been a user before, update the according order with order_status = 1 and updated_at new datetime value.

2. Calculate the sum for the current order at the backend(In this case, only 1 sub_order exists, so the partial_price for sub_order == total_price of the order). We'll call this sum "Current Sum". 
3. Insert data into "orders" table with 1 as "order status"(indicate that now order is active) and "Current Sum" as "total_price"
4. Then, get the same id from "orders" table from the past insertion and insert data into "sub_orders" table with the "order status" as pending(indicate that the restaurant has received an order) and "Current Sum" as "partial_price". 
5. Then, get the same id from "sub_orders" table from the past insertion and insert data into "order_items" table.
6. Lastly, get the same id from "order_items" table from the past insertion and insert data into "order_items_options" table 

Scenario 2: If order is active/"order status" is 1 in "orders" table for the table number. Physically, this means that this is a existing customer sitting at the table, making the nth order.

2. Calculate the sum for the current order at the backend(In this case, n sub_order already exist, so the sum of the partial_price for sub_orders == total_price of the order). We'll call this sum "Current Sum". 
3. Get the lastest "id" from the "orders" table for the "table_number"
3. With the latest "id", add the "Current Sum" to the previous "total_price".
4. Then, get the same id from "orders" table from the past insertion and insert data into "sub_orders" table with the "order status" as pending(indicate that the restaurant has received an order) and "Current Sum" as "partial_price". 
5. Then, get the same id from "sub_orders" table from the past insertion and insert data into "order_items" table.
6. Lastly, get the same id from "order_items" table from the past insertion and insert data into "order_items_options" table 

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