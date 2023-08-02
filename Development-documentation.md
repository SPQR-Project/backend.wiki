## Data Schema for SQPR
<img width="800" alt="Screenshot 2023-08-02 at 4 26 19 PM" src="https://github.com/SPQR-Project/backend/assets/46921003/03d611a5-1666-4d1d-bcef-0a2408f7b272">

```javascript
/** Relations */

// Restaurant Model
db.Restaurant.hasMany(db.Branch, { foreignKey: 'restaurant_id' });
db.Branch.belongsTo(db.Restaurant, { foreignKey: 'restaurant_id' });

db.Restaurant.hasMany(db.MainCategory, { foreignKey: 'restaurant_id' });
db.MainCategory.belongsTo(db.Restaurant, { foreignKey: 'restaurant_id' });

db.Restaurant.hasMany(db.Order, { foreignKey: 'restaurant_id' });
db.Order.belongsTo(db.Restaurant, { foreignKey: 'restaurant_id' });

// Branch Model
db.Branch.hasMany(db.BranchMenuStatus, { foreignKey: 'branch_id' });
db.BranchMenuStatus.belongsTo(db.Branch, { foreignKey: 'branch_id' });

db.Branch.hasMany(db.Order, { foreignKey: 'branch_id' });
db.Order.belongsTo(db.Branch, { foreignKey: 'branch_id' });

// MainCategory Model
db.MainCategory.hasMany(db.MainMenu, { foreignKey: 'main_category_id' });
db.MainMenu.belongsTo(db.MainCategory, { foreignKey: 'main_category_id' });

// MainMenu Model
db.MainMenu.hasMany(db.BranchMenuStatus, { foreignKey: 'main_menu_id' });
db.BranchMenuStatus.belongsTo(db.MainMenu, { foreignKey: 'main_menu_id' });

db.MainMenu.hasMany(db.OptionCategory, { foreignKey: 'main_menu_id' });
db.OptionCategory.belongsTo(db.MainMenu, { foreignKey: 'main_menu_id' });

db.MainMenu.hasMany(db.OrderItem, { foreignKey: 'main_menu_id' });
db.OrderItem.belongsTo(db.MainMenu, { foreignKey: 'main_menu_id' });

// OptionCategory Model
db.OptionCategory.hasMany(db.OptionMenu, { foreignKey: 'option_category_id' });
db.OptionMenu.belongsTo(db.OptionCategory, { foreignKey: 'option_category_id' });

// Order Model
db.Order.hasMany(db.SubOrder, { foreignKey: 'order_id' });
db.SubOrder.belongsTo(db.Order, { foreignKey: 'order_id' });

// SubOrder Model
db.SubOrder.hasMany(db.OrderItem, { foreignKey: 'sub_order_id' });
db.OrderItem.belongsTo(db.SubOrder, { foreignKey: 'sub_order_id' });

// OrderItem Model
db.OrderItem.hasMany(db.OrderItemOption, { foreignKey: 'sub_order_item_id' });
db.OrderItemOption.belongsTo(db.OrderItem, { foreignKey: 'sub_order_item_id' });

// Option categories Model
db.OptionCategory.hasMany(db.OptionMenu, { foreignKey: 'option_category_id' });
db.OptionMenu.belongsTo(db.OptionCategory, { foreignKey: 'option_category_id' });

// OptionMenu Model
db.OptionMenu.hasMany(db.OrderItemOption, { foreignKey: 'option_menu_id' });
db.OrderItemOption.belongsTo(db.OptionMenu, { foreignKey: 'option_menu_id' });

```

## Setting Up a Development Environment with Node.js
Node.js is a popular runtime environment for building server-side applications using JavaScript. It comes with a package manager called npm (Node Package Manager) that allows you to install and manage various Node.js packages and modules.

**Repository structure**
```markdown
spqr/
├── node_modules/
├── package.json
├── package-lock.json
├── app.js
├── .gitignore
├── config/
│   ├── config.json
│   ├── s3.json
├── models/
│   ├── index.js
│   ├── main_menus.js
│   ├── branches.js
│   └── ...
├── routes/
│   ├── index.js
│   ├── cart_m
│   ├── order_w
│   └── ...
├── modules/
│   ├── multer.js
│   ├── s3-delete.js
│   └── ...
├── controller/
│   ├── mobileCartController.js
│   ├── mobileMenuController.js
│   └── ...
└── service/
    ├── mobileCartService.js
    ├── webMenuService.js
    └── ...
```

- models/: contains the models (database tables). Each model file defines the schema and interactions with a specific data entity.

- routes/: stores the route handlers for the application. Each file in this directory defines the routes and their corresponding controller functions.

- controllers/: contains the controller functions that handle the business logic for specific routes. Each file in this directory exports functions that are used as route handlers in the routes files. Handles the success/fail status that gets sent from the services file.

- services/:  holds service modules responsible for interacting with the models and encapsulating the business logic. These services are used by the controllers to handle complex operations, data validation, or any other business logic that doesn't directly belong in the controllers. The actual logics are implemented in this file.

- config/: holds all the credentials for resource access. Does not get uploaded to git repository and kept locally. This file also needs to get manually added to the repository in the Linux environment for the app to properly run.

## Connecting to Linux instance with SSH
* [Documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)
1. Download the key pair generated from AWS EC2, save it locally.
2. In the same directory, run the following command

```terminal
chmod 400 spqr-keypair.pem
sudo ssh -i 'spqr-keypair.pem' ubuntu@52.78.33.141
```

3. Access the git repository. If any change has been made in the repository, run `git pull origin` to apply the changes. 

### Managing server in a production setting

**PM2 (Process Manager 2)** is a process manager for Node.js applications. It allows you to manage and run Node.js applications in a production environment, ensuring that they run continuously, efficiently, and with high availability. 
- provides features like **process monitoring, automatic restarts, load balancing, and log management**.

Install PM2:

```
npm install pm2 -g
```

To start a Node.js application with PM2, navigate to the directory containing your application's main script and run the following command:
```
pm2 start [application_name]
```

To view a list of all running applications managed by PM2:
```
pm2 list
```

Monitor Application Logs:

To view the logs of a specific application, use:
```
pm2 logs app_name
```

To stop an application, use the following command:
```
pm2 stop app_name
```
To restart an application, use:
```
pm2 restart app_name
```