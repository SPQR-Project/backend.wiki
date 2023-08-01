
- **Endpoint: http://52.78.33.141:8080**
- [API Specifications](https://docs.google.com/spreadsheets/u/1/d/1K0lhYTUBM3vKsy73GGHFhhwM4FKYeNbyPBb-KztJ-VU/edit)

## APIs
### Universal

**Web/Mobile Menu View** 
| Method | Feature | URL  | Complete
| ----- |  ---- | ---- | ---- |
| GET | [Get all menu](https://github.com/SPQR-Project/backend/wiki/Get-all-menu) | `/menu/:restaurant_id/:branch_id/:table_number/`|✅|

**Web/Mobile Menu Details View**
| Method | Feature | URL  | Complete
| ----- |  ---- | ---- | ---- |
| GET | [Get menu details](https://github.com/SPQR-Project/backend/wiki/Get-menu-details) | `/menu/:restaurant_id/:branch_id/:table_number/:menu_id/`|✅|


### Mobile

**Cart View**
| Method | Feature | URL  | Complete
| ----- |  ---- | ---- | ---- |
| GET | [Get past orders](https://github.com/SPQR-Project/backend/wiki/Get-past-orders) | `/cart_m/:restaurant_id/:branch_id/:table_number/`| ✅|
| POST | [Post current order](https://github.com/SPQR-Project/backend/wiki/Post-current-order) | `/cart_m/:restaurant_id/:branch_id/:table_number/`|✅|


### Web

**Default/Order View** 
| Method | Feature | URL  | Complete
| ----- |  ---- | ---- | ---- |
| GET | [Get all orders](https://github.com/SPQR-Project/backend/wiki/Get-all-orders) | `/order_w/:restaurant_id/:branch_id/`|✅|
| PUT | [Update order status](https://github.com/SPQR-Project/backend/wiki/Update-order-status) | `/order_w/:restaurant_id/:branch_id/`|✅|

**Menu View** 
| Method | Feature | URL  | Complete
| ----- |  ---- | ---- | ---- |
| PUT | [Update menu status](https://github.com/SPQR-Project/backend/wiki/Update-menu-status) | `/menu_w/:restaurant_id/:branch_id/status`|✅|
| DELETE | [Delete menu or category](https://github.com/SPQR-Project/backend/wiki/Delete-menu-or-category) | `/menu_w/:restaurant_id/:branch_id/request_type/:request_id`|✅|

**Menu Display Order Edit View** 
| Method | Feature | URL  | Complete
| ----- |  ---- | ---- | ---- |
| POST | [Create new category](https://github.com/SPQR-Project/backend/wiki/Create-new-category) | `/menu_w/:restaurant_id/:branch_id/category`|✅|
| PUT | [Edit display order](https://github.com/SPQR-Project/backend/wiki/Edit-display-order) |  `/menu_w/:restaurant_id/:branch_id/display_order`|✅|

**Menu Create View** 
| Method | Feature | URL  | Complete
| ----- |  ---- | ---- | ---- |
| POST | [Create new menu](https://github.com/SPQR-Project/backend/wiki/Create-new-menu) | `/menu_w/:restaurant_id/:branch_id/menu`|✅|

**Menu Edit View** 
| Method | Feature | URL  | Complete
| ----- |  ---- | ---- | ---- |
| PUT | [Edit menu](https://github.com/SPQR-Project/backend/wiki/Edit-Existing-Menu) |  `/menu_w/:restaurant_id/:branch_id/:menu_id/menu`|✅|