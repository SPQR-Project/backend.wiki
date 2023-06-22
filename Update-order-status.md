
|Method|url|view|
|------|---|---|
|PUT|`/order_w/:restaurant_id/:branch_id/`|`Web Default/Order Screen`|

- Trigger: Restaruant clicks on complete payment button in table details modal, and order status is updated in the database.
- Description: Puts the order status to 0 in the database. 

## Request Body

```JSON
{
    "close_order": [
      {
        "order_id": 1
      }
    ]
}
```


## ↘️ Response

Route: `/order_w/:restaurant_id/:branch_id/`

### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "Order successfully closed for Order ID {id}"
}
```