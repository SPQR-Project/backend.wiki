
|Method|url|view|
|------|---|---|
|PUT|`/menu_w/:restaurant_id/:branch_id/`|`Web Menu Screen`|

Order
- Trigger: Restaurant(only branch has permission) clicks on menu resume or stop button
- Description: Puts the active to 1 when resuming and 0 when stopping in the database.

## Request Body

Route: `/menu_w/:restaurant_id/:branch_id/`

Resuming:
```JSON
{
  "menu_status_change": {
    "menu_id": 1,
    "status": 1
  }
}
```

Stopping:
```JSON
{
  "menu_status_change": {
    "menu_id": 1,
    "status": 0
  }
}
```


## ↘️ Response

Route: `/order_w/:restaurant_id/:branch_id/`

### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": ""Status successfully closed for menu id {menu_id} and branch id {branch_id}"
}
```