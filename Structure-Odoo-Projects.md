How do you structure your Odoo projects in PyCharm? After years of programming Odoo using PyCharm, I want to share with you how I do it. I find it working great so far, not only for me but also for my colleagues.

For example, I have the following Odoo related folders:

* `odoo15`, `odoo16`: corresponding to the 15.0, 16.0 branches of the Odoo community repository (https://github.com/odoo/odoo).
* `account-invoicing15`, `account-invoicing16`: corresponding to the 15.0, 16.0 branches of the OCA invoicing addons repository (https://github.com/OCA/account-invoicing).
* `stock-logistics-warehouse15`, `stock-logistics-warehouse16`: corresponding to the 15.0, 16.0 branches of the OCA warehouse addons repository (https://github.com/OCA/stock-logistics-warehouse).

Basically, there are two ways to structure these folders in PyCharm: (1) using content roots or (2) using project dependencies.
Both need to meet the following requirements:

* Works with multiple Odoo versions and multiple custom addons repositories at the same time without switching between projects and windows.
* Works well with the [Odoo plugin](https://plugins.jetbrains.com/plugin/13499-odoo).

# Use content roots
This is my preferred structure. The above folders are grouped by Odoo version. One project per Odoo version. In one project, I will add all related folders as the content roots of the project. Here is the step by step:

* Open the `odoo15` folder as the main project. 
* In the same PyCharm window, open the `odoo16` folder and choose Attach.
* Open `Settings > Project > Python Interpreter` to setup Python interpreters for `odoo15` and `odoo16` projects.
* Open `Settings > Project > Project Structure`. Select the `odoo15` project, click Add Content Root to add the following folders: `account-invoicing15`, `stock-logistics-warehouse15`. Do the same for the `odoo16` project.
The result will look like the following screenshot:
![image](https://github.com/odoo-ide/pycharm-odoo/assets/11208291/c9359ff3-73ef-4be1-a110-a159130e7d10)

# Use project dependencies
This structure is flatter. Each custom addons branch is a separate project. It all depends on another project - the odoo source code. Here is the step by step:

* Open the `odoo15` folder as the main project.
* In the same PyCharm window, open the `account-invoicing15` folder and choose Attach. Do the same for other folders. Once done, we will have the following projects: `odoo15`, `account-invoicing15`, `stock-logistics-warehouse15`, `odoo16`, `account-invoicing16`, `stock-logistics-warehouse16`.
* Open `Settings > Project > Python Interpreter` to setup Python interpreters for these projects.
* Open `Settings > Project > Project Dependencies`. Select the `account-invoicing15` project and set the dependency is the `odoo15` project. Do the same for other custom addons projects.
The result will look like the following screenshot:
![image](https://github.com/odoo-ide/pycharm-odoo/assets/11208291/4785fd93-d519-4aee-9575-23087c1b03f8)

# Custom scopes
To navigate code more efficiently in a multiple Odoo versions workspace like above, you can create [custom scopes](https://www.jetbrains.com/help/pycharm/configuring-scopes-and-file-colors.html#creating-a-new-custom-scope). I always have several custom scopes, one for each Odoo version. This way I can use these scopes to search for files, symbols,... more efficiently. For example:
![image](https://github.com/odoo-ide/pycharm-odoo/assets/11208291/96c24420-2d9e-497f-9cd8-674893a3ba3f)

Searching without scope will yield confusing results:
![image](https://github.com/odoo-ide/pycharm-odoo/assets/11208291/3ab38eaa-7392-4154-bff7-8f5a3ed528e2)


Searching with a specific scope will yield only relevant results:
![image](https://github.com/odoo-ide/pycharm-odoo/assets/11208291/d21559f4-1ec7-4508-aba8-ab8aaba9815c)


