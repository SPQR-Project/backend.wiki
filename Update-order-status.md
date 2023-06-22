
|Method|url|view|
|------|---|---|
|PUT|`/order_w/:restaurant_id/:branch_id/`|`Web Default/Order Screen`|

Order
- Trigger: Restaruant clicks on complete payment button in table details modal, and order status is updated in the database.
- Description: Puts the order status to 0 in the database.Puts the order status to 0 in the database. 


Sub_Order
- Trigger: Restaruant clicks on accept/reject order button in order confirmation modal, and sub_order status is sent to the database 
- Description: Puts restaurant's action to update the order/sub_order status in the database. 

## Request Body(Order)

```JSON
{
    "close_order": [
      {
        "order_id": 1
      }
    ]
}
```


## ↘️ Response(Order)

Route: `/order_w/:restaurant_id/:branch_id/`

### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "Order successfully closed for Order ID {id}"
}
```

## Request Body(Sub_Order)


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


## ↘️ Response(Sub_Order)

Route: `/order_w/:restaurant_id/:branch_id/`

### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "Sub-order successfully updated for sub-order id {id}"
}
```