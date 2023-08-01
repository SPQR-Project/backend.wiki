
|Method|url|view|
|------|---|---|
|POST|`/menu_w/:restaurant_id/:branch_id/category`|`Web Menu Display Order Edit Screen`|

Order
- Trigger: Restaurant(only HQ has permission) clicks on submit new menu_category button
- Description: Post new menu_category in the database. In this case, the default display_order will be the current max + 1(calulated in front end)

Route: `/menu_w/:restaurant_id/:branch_id/category`

## Request Body

```JSON
{
  "create_menu_category": {
    "category_name": "name",
    "display_order": 2
  }
}
```


## ↘️ Response

Route: `/menu_w/:restaurant_id/:branch_id/category`

### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "Menu category successfully created: menu category id {menu_category_id}"
}
```