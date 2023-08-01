
|Method|url|view|
|------|---|---|
|PUT|`/menu_w/:restaurant_id/:branch_id/display_order`|`Web Menu Display Order Edit Screen`|

Order
- Trigger: Restaurant(only HQ has permission) clicks on order edit complete button
- Description: Puts updated display orders in the database for both menu and menu category

Route: `/menu_w/:restaurant_id/:branch_id/display_order`

## Request Body

```JSON
{
  "category_edit": [
    {
      "id": 23, 
      "display_order": 8
    },
    {
      "id": 24,
      "display_order": 7
    }
  ],
  "menu_edit": [
    {
      "id": 36, 
      "display_order": 11
    },
    {
      "id": 37, 
      "display_order": 10
    }
  ]
}
```


## ↘️ Response

Route: `/menu_w/:restaurant_id/:branch_id/display_order`

### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "Display order successfully updated for category id: 23,24 and menu id: 36,37"
}
```