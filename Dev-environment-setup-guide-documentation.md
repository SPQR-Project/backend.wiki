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