
|Method|url|view|
|------|---|---|
|POST|`/cart_m/:restaurant_id/:branch_id/:table_number/`|`Mobile Cart Screen`|

- Trigger: Customer clicks on submit order button in cart, and current cart/order is sent to the db
- Description: Posts customer's current cart/order to db. 
- Table Hierachy: orders < sub_orders < order_items < order_item_options

***
- Every post request is a sub_order. n sub_orders make up 1 order.
- Every POST request of a sub_order will be created/updated in the `order` table with the newly calculated partial price.



Current order is classified into three types:
- Case 1: **Has No Past Order**: Indicates if the current `table_number` entry _does not_ exist in the `order` table. 
- Case 2: **Has Past Order & Inactive order**: Assumes that the current `table_number` entry _does_ exist in the `order` table, and `order_status` of `order` table is `0`.
- Case 3: **Has Past Order & Active order**: Assumes that the current `table_number` entry _does_ exist in the `order` table, and `order_status` of `order` table is `1`.


**Case 1**: When the current `table_number` entry _does not_ exist in the `order` table
1. Create a whole new entry in the `order` table with the input current_order values. 
- The `order_status` of `order` table will be 1. 
- `total_price` will be the sum of the current order
2. Create a new entry in the `suborder` table and the associated tables' (`order_items`, `order_item_options`) values with the input current_order values.

**Case 2**: When the current `table_number` entry _does_ exist in the `order` table, and `order_status` of `order` table is `0`:
1. Create a new entry in the `order` and `suborder` table and the associated tables' (`order_items`, `order_item_options`) values with the input current_order values.
2. Get the `order_id` with the latest `updated_at` value.
3. Calculate the sum of the current order and the `total_price` of the `order_id`.
4. Create a new entry in the `order` table with the input current_order values, total_price.

**Case 3**: When the current `table_number` entry _does_ exist in the `order` table, and `order_status` of `order` table is `1`.
1. Create a new entry in the `suborder` table and the associated tables' (`order_items`, `order_item_options`) values with the input current_order values.
2. Retrieve the `total_price` from the `order` table and add the current order's sum.
3. Update the `order` table with the updated `total_price` and `updated_at` value.

> The end of sub_order (meaning the order_status in `order` table to be updated back to `0`) will be marked by the POST API from the web client when the server clicks on the 'order complete' button.


## Request Body
When there is a discrepancy between the input data and the actual data, the actual data takes precedence.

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
          "price": 11900,
          "option_menus": [
            {
              "id": 1,
              "price": 0
            },
            {
              "id": 2,
              "price": 2500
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