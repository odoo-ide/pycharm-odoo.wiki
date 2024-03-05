# Type hints for recordsets

## Use imported model class definition
![image](https://github.com/odoo-ide/pycharm-odoo/assets/11208291/93689ecc-72b0-46dd-9fea-aa0f8a9778b7)
This is the recommended way to do it. When you use a model class definition (origin or inheritances) to specify type for a object, the Odoo plugin will infer it as the corresponding Odoo model instead of just the class definition. This means all inheritance features will be taken into account for the type. You can also use this to specify type in [docstrings](https://www.jetbrains.com/help/pycharm/using-docstrings-to-specify-types.html) and [comments](https://www.jetbrains.com/help/pycharm/type-hinting-in-product.html).

## Use the magic alias odoo.model.*
![image](https://github.com/odoo-ide/pycharm-odoo/assets/11208291/6ba990c3-89c0-46a7-b23d-90967c63eacd)
If you feel too lazy to import a class and use it for type hint, you can use the magic alias `odoo.model.*`. For example, `odoo.model.res_partner` would be understood as the model `res.partner`. Because the `odoo.model.*` doesn't exist at runtime, you must put it in a string if using the annotation syntax as the above screenshot. For docstrings and comments, you can use it without enclosing it in quotes.

## Use model name directly
![image](https://github.com/odoo-ide/pycharm-odoo/assets/11208291/f5037ddb-8afd-44e7-a795-4dba8bc4e604)
If your type hint is just a simple model name, you can use the model name directly. This only applies for type hints in docstrings and comments.

# Type hints for recordset values