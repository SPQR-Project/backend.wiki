
|Method|url|view|
|------|---|---|
|POST|`/menu_w/:restaurant_id/:branch_id/edit`|`Web Menu Edit Screen`|

Order
- Trigger: Restaurant(only HQ has permission) clicks on order edit complete button
- Description: Puts updated display orders in the database for both menu and menu category

Route: `/menu_w/:restaurant_id/:branch_id/edit`

## Request Body

```JSON
{
  "category_edit": [
    {
      "id": 1, 
      "display_order": 3
    },
    {
      "id": 2,
      "display_order": 4
    }
  ],
  "menu_edit": [
    {
      "id": 1, 
      "display_order": 3
    },
    {
      "id": 2, 
      "display_order": 6
    }
  ]
}
```


## ↘️ Response

Route: `/menu_w/:restaurant_id/:branch_id/edit`

### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "Display order successfully updated for menu category id: {menu_category_id 1, menu_category_id 2, menu_category_id 3...} and menu id: {menu_id 1, menu_id 2, menu_id 3}"
}
```