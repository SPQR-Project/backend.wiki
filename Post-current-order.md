
|Method|url|view|
|------|---|---|
|GET|`/cart_m/:restaurant_id/:branch_id/:table_number/`|`Mobile Cart Screen`|

- Trigger: Customer clicks on submit order button in cart, and current cart/order is sent to the db
- Description: Posts customer's current cart/order to db. If past_orders doesn't exists/order is not active, create new order entirely. Else if past_order exists/order is active, get active order id, create new sub_orders, and update order's total price.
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
          "id"]: 1,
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