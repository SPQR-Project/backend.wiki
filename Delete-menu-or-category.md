
|Method|url|view|
|------|---|---|
|DELETE|`/menu_w/:restaurant_id/:branch_id/`|`Web Menu Screen`|

- Trigger: Restaurant(only HQ has permission) clicks on menu/menu_category delete button
- Description: Deletes menu/menu_category item according to the id in the database
- Conditional Statement: First key value is used to determin whether its a category delete or menu delete

## Request Body

Route: `/menu_w/:restaurant_id/:branch_id/`

Menu Category:
```JSON
{
  "menu_category_delete": {
    "category_id": 1
  }
}
```

Menu:
```JSON
{
  "menu_delete": {
    "menu_id": 1
  }
}
```


## ↘️ Response

Route: `/menu_w/:restaurant_id/:branch_id/`

### 🔵 success 

Menu Category:
```JSON
{
    "status": 200,
    "success": true,
    "message": "Menu category successfully deleted for menu category id {menu_category_id}"
}
```

Menu:
```JSON
{
    "status": 200,
    "success": true,
    "message": "Menu successfully deleted for menu id {menu_id}"
}
```