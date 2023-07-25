
|Method|url|view|
|------|---|---|
|PUT|`/menu_w/:restaurant_id/:branch_id/status`|`Web Menu Screen`|

- Trigger: Restaurant(only branch has permission) clicks on menu resume or stop button
- Description: Puts the active to 1 when resuming and 0 when stopping in the database.

## Request Body

Route: `/menu_w/:restaurant_id/:branch_id/status`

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

Route: `/menu_w/:restaurant_id/:branch_id/status`

### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "Menu active status successfully updated for res_id: 1, branch_id: 1, and menu_id: 3"

}
```