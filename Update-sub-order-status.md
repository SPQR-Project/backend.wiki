
|Method|url|view|
|------|---|---|
|PUT|`/order_w/:restaurant_id/:branch_id/`|`Web Default/Order Screen`|

- Trigger: Restaruant clicks on accept/reject order button in order confirmation modal, and sub_order status is sent to the database.
- Description: Puts restaurant's action to update the sub_order status in the database. 

## Request Body

Accepted:
```JSON
{
    "update_sub_order": [
      {
        "sub_order_id": 1,
        "order_status": "Accepted"
      }
    ]
}
```
Rejected:
```JSON
{
    "update_sub_order": [
      {
        "sub_order_id": 1,
        "order_status": "Rejected"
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
    "message": "Sub-order successfully updated for sub-order id {id}"
}
```